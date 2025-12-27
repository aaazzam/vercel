# Vercel Deploy Architecture

A comprehensive design document explaining how `vercel deploy` works end-to-end, from CLI to S3 storage.

---

## Table of Contents

1. [Overview](#overview)
2. [Core Concepts](#core-concepts)
3. [Client-Side Flow](#client-side-flow)
4. [REST API Specification](#rest-api-specification)
5. [Server-Side Architecture](#server-side-architecture)
6. [Database Schema](#database-schema)
7. [Build Service](#build-service)
8. [Edge Serving](#edge-serving)
9. [Design Decisions](#design-decisions)

---

## Overview

The Vercel deployment system is built on **content-addressable storage**. Files are identified by their SHA1 hash, not their path. This enables:

- **Deduplication**: Same file content across any project = stored once
- **Immutability**: A SHA always maps to the same bytes
- **Instant rollbacks**: Old deployments reference the same blobs
- **Efficient caching**: Cache by SHA, never invalidate

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   CLI        │────▶│   API        │────▶│   Metadata   │────▶│   S3         │
│              │     │              │     │   Database   │     │              │
│ - Hash files │     │ - Validate   │     │              │     │ - Store by   │
│ - Upload     │     │ - Check exist│     │ - Track SHAs │     │   SHA key    │
│ - Poll status│     │ - Stream to  │     │ - Deployment │     │ - Immutable  │
│              │     │   S3         │     │   records    │     │   blobs      │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
```

---

## Core Concepts

### Content-Addressable Storage

Every file is stored with its SHA1 hash as the key:

```
S3 Key   = SHA1(file_content)
S3 Value = raw file bytes
```

Example:
```
File: index.html (content: "<html>...</html>")
SHA1: a94a8fe5ccb19ba61c4c0873d391e987982fbbd3
S3:   s3://vercel-source-files/a94a8fe5ccb19ba61c4c0873d391e987982fbbd3
```

### Deployment as a Manifest

A deployment is not a copy of files—it's a **manifest** pointing to content-addressed blobs:

```json
{
  "deployment_id": "dpl_abc123",
  "files": [
    {"path": "index.html", "sha": "a94a8fe5...", "size": 1234, "mode": 33188},
    {"path": "styles/main.css", "sha": "b5c0b187...", "size": 5678, "mode": 33188}
  ]
}
```

### Two-Phase Upload

1. **Declare**: Client sends file manifest (paths + SHAs)
2. **Upload**: Server returns which SHAs are missing; client uploads only those

This means re-deploying unchanged files requires zero uploads.

---

## Client-Side Flow

### Entry Point

**File:** `packages/cli/src/commands/deploy/index.ts`

```
vercel deploy
    │
    ├─▶ Parse arguments and load vercel.json
    │
    ├─▶ Ensure project is linked (ensureLink)
    │
    ├─▶ Build file tree (collect files, apply .vercelignore)
    │
    ├─▶ Hash all files (SHA1, deduplicate by content)
    │
    ├─▶ POST /v13/deployments (declare files)
    │       │
    │       └─▶ Server returns missing SHAs
    │
    ├─▶ POST /v2/files for each missing SHA (parallel upload)
    │
    ├─▶ POST /v13/deployments again (create deployment)
    │
    ├─▶ Poll GET /v13/deployments/{id} until READY
    │
    └─▶ Return deployment URL
```

### File Discovery

**File:** `packages/client/src/utils/index.ts:83-188`

```typescript
async function buildFileTree(path, options): Promise<{fileList, ignoreList}> {
  // 1. Load .vercelignore rules
  const { ig } = await getVercelIgnore(path);

  // 2. Recursively read directory
  const fileList = await readdir(path, [
    (absPath) => ig.ignores(relative(path, absPath))
  ]);

  return { fileList, ignoreList };
}
```

**Default ignore patterns:**
```
.git, .gitmodules, .svn, .hg, .cache, .next, .now, .vercel,
node_modules, __pycache__, venv, .venv, .env.local, .env.*.local,
.npmignore, .dockerignore, .gitignore, .DS_Store, .yarn/cache, .pnp*
```

### File Hashing

**File:** `packages/client/src/utils/hashes.ts`

```typescript
import { createHash } from 'crypto';

function hash(buf: Buffer): string {
  return createHash('sha1').update(buf).digest('hex');
}

async function hashes(files: string[]): Promise<FilesMap> {
  const map = new Map();
  const semaphore = new Sema(100);  // 100 concurrent reads

  await Promise.all(files.map(async (name) => {
    await semaphore.acquire();

    const stat = await fs.lstat(name);
    let data: Buffer;

    if (stat.isSymbolicLink()) {
      data = Buffer.from(await fs.readlink(name), 'utf8');
    } else {
      data = await fs.readFile(name);
    }

    const h = hash(data);

    // Deduplication: same hash = same entry, multiple names
    const entry = map.get(h);
    if (entry) {
      entry.names.push(name);
    } else {
      map.set(h, { names: [name], data, mode: stat.mode });
    }

    semaphore.release();
  }));

  return map;
}
```

### Upload Engine

**File:** `packages/client/src/upload.ts`

```typescript
async function* upload(files, clientOptions, deploymentOptions) {
  // 1. Attempt deployment (will fail with missing_files if uploads needed)
  for await (const event of deploy(files, clientOptions, deploymentOptions)) {
    if (event.type === 'error' && event.payload.code === 'missing_files') {
      shas = event.payload.missing;
    } else {
      yield event;
    }
  }

  // 2. Upload missing files in parallel
  const semaphore = new Sema(50);  // 50 concurrent uploads

  for (const sha of shas) {
    await semaphore.acquire();

    const file = files.get(sha);
    const response = await fetch('/v2/files', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/octet-stream',
        'x-now-digest': sha,
        'x-now-size': file.data.length,
      },
      body: file.data,  // Streamed in 16KB chunks
    });

    semaphore.release();
    yield { type: 'file-uploaded', payload: { sha, file } };
  }

  // 3. Create deployment (now all files exist)
  for await (const event of deploy(files, clientOptions, deploymentOptions)) {
    yield event;
  }
}
```

---

## REST API Specification

### Base URL

```
https://api.vercel.com
```

### Authentication

All requests require Bearer token:
```
Authorization: Bearer <token>
```

---

### POST /v13/deployments

Create a new deployment.

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `teamId` | string | Team ID for team deployments |
| `forceNew` | `1` | Force new deployment even if files are identical |
| `withCache` | `1` | Retain build cache when force deploying |
| `skipAutoDetectionConfirmation` | `1` | Skip framework auto-detection prompt |
| `prebuilt` | `1` | Deploy prebuilt `.vercel/output` directory |

**Request Body:**

```json
{
  "name": "my-project",
  "version": 2,
  "files": [
    {
      "file": "index.html",
      "sha": "a94a8fe5ccb19ba61c4c0873d391e987982fbbd3",
      "size": 1234,
      "mode": 33188
    }
  ],
  "target": "production",
  "env": {
    "NODE_ENV": "production"
  },
  "build": {
    "env": {}
  },
  "regions": ["iad1", "sfo1"],
  "gitMetadata": {
    "commitAuthorName": "John Doe",
    "commitMessage": "Initial commit",
    "commitRef": "main",
    "commitSha": "abc123"
  }
}
```

**Files Array Item:**

| Field | Type | Description |
|-------|------|-------------|
| `file` | string | Relative path (forward slashes) |
| `sha` | string | SHA1 hex digest of content |
| `size` | number | Size in bytes |
| `mode` | number | Unix permissions (e.g., 33188 = 0o100644) |

**Success Response (200):**

```json
{
  "id": "dpl_abc123",
  "url": "my-project-abc123.vercel.app",
  "inspectorUrl": "https://vercel.com/team/project/abc123",
  "name": "my-project",
  "readyState": "QUEUED",
  "aliasAssigned": false,
  "alias": [],
  "createdAt": 1703548800000
}
```

**Missing Files Response (200 with error):**

```json
{
  "error": {
    "code": "missing_files",
    "missing": [
      "a94a8fe5ccb19ba61c4c0873d391e987982fbbd3",
      "b5c0b187fe28937e4b2bac5cd7f9c311a9c5e6f3"
    ]
  }
}
```

**readyState Values:**

| State | Description |
|-------|-------------|
| `INITIALIZING` | Deployment created, preparing |
| `ANALYZING` | Analyzing project structure |
| `BUILDING` | Build in progress |
| `DEPLOYING` | Deploying to edge |
| `READY` | Deployment complete |
| `QUEUED` | Waiting in build queue |
| `CANCELED` | Deployment was canceled |
| `ERROR` | Deployment failed |

---

### POST /v2/files

Upload a file blob.

**Request Headers:**

| Header | Value |
|--------|-------|
| `Content-Type` | `application/octet-stream` |
| `Content-Length` | File size in bytes |
| `x-now-digest` | SHA1 hex digest |
| `x-now-size` | File size in bytes |

**Request Body:** Raw binary file content

**Response:**

| Status | Meaning |
|--------|---------|
| `200` | Success (or file already exists) |
| `4xx` | Client error (don't retry) |
| `5xx` | Server error (retry with backoff) |

---

### GET /v13/deployments/{id}

Poll deployment status.

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `teamId` | string | Team ID |

**Response:**

```json
{
  "id": "dpl_abc123",
  "readyState": "BUILDING",
  "checksState": "running",
  "checksConclusion": null,
  "aliasAssigned": false,
  "url": "my-project-abc123.vercel.app"
}
```

---

## Server-Side Architecture

### System Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                   CLIENT                                        │
└─────────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              API GATEWAY / EDGE                                 │
│  - Authentication (Bearer token)                                                │
│  - Rate limiting                                                                │
│  - Request routing                                                              │
└─────────────────────────────────────────────────────────────────────────────────┘
                                       │
                    ┌──────────────────┼──────────────────┐
                    ▼                  ▼                  ▼
┌──────────────────────────┐ ┌──────────────────────────┐ ┌──────────────────────────┐
│   DEPLOYMENTS SERVICE    │ │     FILES SERVICE        │ │    BUILD SERVICE         │
│                          │ │                          │ │                          │
│ POST /v13/deployments    │ │ POST /v2/files           │ │ - Fetches files from S3  │
│ GET /v13/deployments/:id │ │                          │ │ - Runs build             │
│                          │ │ - Validates SHA          │ │ - Uploads outputs to S3  │
│ - Checks file existence  │ │ - Streams to S3          │ │                          │
│ - Returns missing SHAs   │ │ - Updates metadata DB    │ │                          │
│ - Creates deploy record  │ │                          │ │                          │
└──────────────────────────┘ └──────────────────────────┘ └──────────────────────────┘
          │                            │                            │
          └────────────────────────────┼────────────────────────────┘
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              METADATA DATABASE                                  │
│  (PostgreSQL / DynamoDB)                                                        │
│                                                                                 │
│  files: {sha, size, uploaded_at}                                                │
│  deployments: {id, project_id, status, created_at, output_manifest_sha}         │
│  deployment_files: {deployment_id, file_sha, path, mode}                        │
└─────────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                 AMAZON S3                                       │
│                                                                                 │
│  vercel-source-files/{sha}          vercel-build-outputs/{sha}                  │
│                                                                                 │
│  - Immutable blobs                  - Build artifacts                           │
│  - SSE-S3 encryption                - Also content-addressed                    │
│  - Cross-region replication                                                     │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Why Metadata DB + S3?

Checking file existence directly in S3 is slow:

| Operation | S3 Only | With Metadata DB |
|-----------|---------|------------------|
| Check 1000 files exist | 1000 HEAD requests (~2-5s) | 1 SQL query (~5-20ms) |

The metadata DB provides fast batch lookups for the `missing_files` check.

---

### Deployments Service Implementation

```python
async def create_deployment(request: DeploymentRequest) -> DeploymentResponse:
    # 1. Authenticate
    user = await authenticate(request.token)
    project = await get_project(request.project_id, user)

    # 2. Extract all SHAs from file manifest
    requested_shas = {f.sha for f in request.files if f.sha}

    # 3. Batch query: which SHAs already exist?
    existing_shas = await db.query("""
        SELECT sha FROM files WHERE sha = ANY($1)
    """, list(requested_shas))
    existing_set = {row.sha for row in existing_shas}

    # 4. Calculate missing files
    missing_shas = requested_shas - existing_set

    # 5. If files are missing, return error
    if missing_shas:
        return ErrorResponse(
            code="missing_files",
            missing=list(missing_shas)
        )

    # 6. All files exist - create deployment record
    deployment_id = generate_deployment_id()

    async with db.transaction():
        await db.execute("""
            INSERT INTO deployments (id, project_id, status, created_at)
            VALUES ($1, $2, 'QUEUED', NOW())
        """, deployment_id, project.id)

        await db.execute_many("""
            INSERT INTO deployment_files (deployment_id, file_sha, path, mode)
            VALUES ($1, $2, $3, $4)
        """, [(deployment_id, f.sha, f.file, f.mode) for f in request.files])

    # 7. Trigger build
    await build_queue.publish({"deployment_id": deployment_id})

    return DeploymentResponse(
        id=deployment_id,
        url=f"{project.name}-{deployment_id[:8]}.vercel.app",
        readyState="QUEUED"
    )
```

### Files Service Implementation

```python
async def upload_file(request: Request) -> Response:
    # 1. Extract headers
    claimed_sha = request.headers["x-now-digest"]
    claimed_size = int(request.headers["x-now-size"])

    # 2. Check size limits
    if claimed_size > MAX_FILE_SIZE:
        return ErrorResponse(code="file_too_large")

    # 3. Check if already exists (idempotent)
    if await db.query_one("SELECT 1 FROM files WHERE sha = $1", claimed_sha):
        return Response(status=200)

    # 4. Stream body while computing SHA
    hasher = hashlib.sha1()
    chunks = []
    total_size = 0

    async for chunk in request.stream():
        hasher.update(chunk)
        chunks.append(chunk)
        total_size += len(chunk)

        if total_size > claimed_size:
            return ErrorResponse(code="size_mismatch")

    # 5. Verify SHA
    actual_sha = hasher.hexdigest()
    if actual_sha != claimed_sha:
        return ErrorResponse(code="sha_mismatch")

    # 6. Upload to S3
    body = b"".join(chunks)
    await s3.put_object(
        Bucket="vercel-source-files",
        Key=claimed_sha,
        Body=body
    )

    # 7. Record in metadata DB
    await db.execute("""
        INSERT INTO files (sha, size, uploaded_at)
        VALUES ($1, $2, NOW())
        ON CONFLICT (sha) DO NOTHING
    """, claimed_sha, claimed_size)

    return Response(status=200)
```

---

## Database Schema

```sql
-- Unique file contents (by SHA)
CREATE TABLE files (
    sha CHAR(40) PRIMARY KEY,
    size BIGINT NOT NULL,
    uploaded_at TIMESTAMPTZ NOT NULL,
    upload_region VARCHAR(16),
    last_referenced_at TIMESTAMPTZ
);

CREATE INDEX idx_files_sha ON files (sha);

-- Deployments
CREATE TABLE deployments (
    id VARCHAR(32) PRIMARY KEY,
    project_id VARCHAR(32) NOT NULL,
    team_id VARCHAR(32),

    status VARCHAR(16) NOT NULL,  -- QUEUED, BUILDING, READY, ERROR, CANCELED
    target VARCHAR(16),           -- production, preview

    created_at TIMESTAMPTZ NOT NULL,
    building_at TIMESTAMPTZ,
    ready_at TIMESTAMPTZ,

    alias TEXT[],
    alias_assigned BOOLEAN DEFAULT FALSE,

    -- Git metadata
    git_commit_sha VARCHAR(40),
    git_commit_message TEXT,
    git_branch VARCHAR(256),

    -- Build output
    output_manifest_sha CHAR(40),

    FOREIGN KEY (project_id) REFERENCES projects(id)
);

-- File references per deployment
CREATE TABLE deployment_files (
    deployment_id VARCHAR(32) NOT NULL,
    file_sha CHAR(40) NOT NULL,
    path TEXT NOT NULL,
    mode INTEGER NOT NULL,

    PRIMARY KEY (deployment_id, path),
    FOREIGN KEY (deployment_id) REFERENCES deployments(id),
    FOREIGN KEY (file_sha) REFERENCES files(sha)
);

CREATE INDEX idx_deployment_files_deployment ON deployment_files (deployment_id);
CREATE INDEX idx_deployment_files_sha ON deployment_files (file_sha);
```

---

## Build Service

```python
async def run_build(deployment_id: str):
    # 1. Fetch deployment and files
    deployment = await db.get_deployment(deployment_id)
    files = await db.query("""
        SELECT df.path, df.mode, df.file_sha, f.size
        FROM deployment_files df
        JOIN files f ON df.file_sha = f.sha
        WHERE df.deployment_id = $1
    """, deployment_id)

    # 2. Create build directory
    build_dir = Path(f"/tmp/builds/{deployment_id}")
    build_dir.mkdir(parents=True)

    # 3. Download files from S3 (parallel)
    async def download_file(file_info):
        response = await s3.get_object(
            Bucket="vercel-source-files",
            Key=file_info.file_sha
        )
        file_path = build_dir / file_info.path
        file_path.parent.mkdir(parents=True, exist_ok=True)
        file_path.write_bytes(await response["Body"].read())
        os.chmod(file_path, file_info.mode & 0o777)

    await asyncio.gather(*[download_file(f) for f in files])

    # 4. Run build
    await update_status(deployment_id, "BUILDING")
    await run_build_command(build_dir)

    # 5. Upload outputs (also content-addressed)
    output_dir = build_dir / ".vercel" / "output"
    output_files = []

    for file_path in output_dir.rglob("*"):
        if file_path.is_file():
            content = file_path.read_bytes()
            sha = hashlib.sha1(content).hexdigest()

            if not await file_exists(sha):
                await s3.put_object(
                    Bucket="vercel-build-outputs",
                    Key=sha,
                    Body=content
                )

            output_files.append({
                "path": str(file_path.relative_to(output_dir)),
                "sha": sha,
                "size": len(content)
            })

    # 6. Create manifest
    manifest = {"version": 3, "files": output_files, "routes": [...]}
    manifest_sha = hashlib.sha1(json.dumps(manifest).encode()).hexdigest()

    await s3.put_object(
        Bucket="vercel-build-outputs",
        Key=manifest_sha,
        Body=json.dumps(manifest)
    )

    # 7. Update deployment
    await db.execute("""
        UPDATE deployments
        SET status = 'READY', ready_at = NOW(), output_manifest_sha = $2
        WHERE id = $1
    """, deployment_id, manifest_sha)
```

---

## Edge Serving

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER REQUEST                            │
│  https://my-app.vercel.app/api/users                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       EDGE NETWORK                              │
│                                                                 │
│  1. Resolve domain → deployment                                 │
│  2. Fetch manifest (cached by SHA)                              │
│  3. Match route → handler type                                  │
└─────────────────────────────────────────────────────────────────┘
                              │
            ┌─────────────────┼─────────────────┐
            ▼                 ▼                 ▼
    ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
    │ STATIC FILE  │  │   FUNCTION   │  │   REWRITE    │
    │              │  │              │  │              │
    │ Fetch by SHA │  │ Invoke       │  │ Proxy to     │
    │ from cache   │  │ Lambda/Edge  │  │ origin       │
    │ or S3        │  │ Worker       │  │              │
    └──────────────┘  └──────────────┘  └──────────────┘
            │
            ▼
┌─────────────────────────────────────────────────────────────────┐
│                       EDGE CACHE                                │
│                                                                 │
│  Key: SHA (not URL path!)                                       │
│  - Same content = same cache entry across all deployments       │
│  - Never needs invalidation (immutable content)                 │
└─────────────────────────────────────────────────────────────────┘
```

**Key insight**: Cache key is the SHA, not the URL. This means:
- Same file across deployments = single cache entry
- Rollbacks are instant (just point to old manifest)
- No cache invalidation ever needed

---

## Design Decisions

### Why SHA1?

- Fast to compute
- 40-char hex string is reasonable key size
- Collision resistance sufficient for file deduplication (not cryptographic security)
- Industry standard for content addressing (Git uses it too)

### Why Proxy Uploads Through API (Not Pre-signed S3 URLs)?

**You must verify the SHA.** The system's integrity depends on `SHA1(content) == claimed_sha`.

With pre-signed URLs:
- Client uploads directly to S3
- Server must download to verify SHA (defeats bandwidth savings)
- Or trust the client (security hole)

With API proxy:
- Server sees every byte
- Verifies SHA before storing
- Simple, secure

**Pre-signed URLs make sense for**: Large files (videos, images) where you don't need content verification.

**For source code**: Just proxy it. Files are small (KB-MB), and verification is mandatory.

### Why Metadata DB + S3?

S3 is slow for existence checks:
- 1000 files = 1000 HEAD requests = 2-5 seconds

Metadata DB enables:
- Single batch query for all SHAs
- 5-20ms for any number of files

### Garbage Collection

Files are deduplicated, so can't delete when a deployment is deleted:

```python
async def garbage_collect():
    # Find orphaned files
    orphaned = await db.query("""
        SELECT f.sha FROM files f
        LEFT JOIN deployment_files df ON f.sha = df.file_sha
        WHERE df.deployment_id IS NULL
          AND f.last_referenced_at < NOW() - INTERVAL '30 days'
    """)

    for file in orphaned:
        await s3.delete_object(Bucket="vercel-source-files", Key=file.sha)
        await db.execute("DELETE FROM files WHERE sha = $1", file.sha)
```

---

## Summary

| Aspect | Design | Benefit |
|--------|--------|---------|
| **Storage key** | SHA1 of content | Automatic deduplication |
| **Existence check** | Metadata DB query | Fast batch lookups |
| **Upload** | Stream → verify SHA → S3 | Integrity guaranteed |
| **Deployment** | Record of SHA references | Instant, atomic |
| **Rollback** | Point to old manifest | Instant, no re-upload |
| **Edge caching** | SHA as cache key | Immutable, never invalidate |
| **GC** | Reference counting | Safe deletion |

The elegance: client and server speak in terms of **content (SHAs)**, not **locations (paths)**. This decouples identity from storage and enables deduplication, caching, rollbacks, and efficient syncing.
