# Chapter 56 — Practice 48 — Design a Distributed CI/CD & Artifact Build Platform (GitHub Actions)

*System Design Interview Preparation: From Zero to Offer · Part 10 — Extended Staff & Principal Practice Projects (Level 4)*  
**Bhawani Shanker**

> **Where we are:** Step 56 of 60 · Practice 48 of 50 (Level 4 — Staff & Principal) · Previously: Multi-Region Active-Active Globally Distributed Database (Practice 47) · Now: Distributed CI/CD & Artifact Build Platform · Next: Real-Time Recommendation & Personalization Engine  
> **One-sentence big idea:** Turn git webhooks into a **DAG workflow graph**, run untrusted code inside **ephemeral Firecracker MicroVMs** booted from warm pools in under 2 seconds, deduplicate caches with **content-addressed object storage**, and authenticate deployments with **short-lived OIDC tokens** instead of static keys.

---

## Step 1 (R): Clarifying Requirements

A modern CI/CD platform like GitHub Actions executes arbitrary, untrusted code from millions of repositories on shared cloud hardware. Scope the problem cleanly in the first three minutes.

**Functional requirements:**
- **Webhook triggers & YAML workflows:** Trigger pipelines on `git push`, `pull_request`, or cron schedules; parse YAML into a Directed Acyclic Graph (DAG) of jobs with `needs:` dependencies and `matrix` fan-out (`os × runtime`).
- **Concurrency control:** Support `concurrency` groups with `cancel-in-progress: true` so rapid pushes to a PR immediately cancel older stale runs.
- **Isolated ephemeral execution:** Run each job in a clean, single-use sandboxed VM that is destroyed right after completion.
- **Caching & artifacts:** Support fast dependency/Docker layer caching across runs and downloadable build artifacts (binaries, test reports).
- **Live logs & secure secrets:** Stream build logs to the browser in real time, scrub accidental secret leaks, and mint short-lived OIDC tokens for cloud deploys.

**Non-functional requirements:**
- **Strong multi-tenant isolation:** Untrusted code from a public fork must **never** break out to the host kernel or read another tenant's memory, disk, or secrets.
- **Fast cold-start:** `< 2 seconds` p95 from job dispatch to first build command running (warm runner pools).
- **High scheduling reliability:** Zero lost jobs; if a runner host dies mid-build, detect via heartbeat lease expiry and cleanly fail or retry idempotent steps.
- **Massive fan-out & burst absorption:** Handle weekday morning spikes (`9 AM–11 AM`) when millions of engineers push code at once.

**Out of scope:** Git repository hosting, code review UI, container image registry internals, and billing/invoicing engine.

---

## Step 2 (E): Back-of-the-Envelope Math

Rounded Staff-level numbers immediately show where compute, storage, and I/O bottlenecks live:

- **Scale:** 10 million active repos; **50 million jobs/day** ≈ **600 jobs/sec average**, **3,000 jobs/sec peak** (weekday morning burst).
- **Concurrent runners:** Average job duration = **3 minutes (180 s)**. At peak, `3,000 jobs/sec × 180 s` ≈ **540,000 concurrent runner VMs** globally!
- **Warm VM pool sizing:** Keeping 2% headroom for `< 2 s` instant assignment ≈ **10,000 pre-booted warm MicroVMs** across regions (snapshot-restored in `< 200 ms`).
- **Log ingestion throughput:** Average job emits **2 MB** of text logs over 180 s (≈ 11 KB/s per job). At 540K concurrent jobs → **~6 GB/sec** of raw log streams (`~100 TB/day` uncompressed; ~15 TB/day gzipped in S3).
- **Cache & artifact storage:** Average 50 MB of new cache/artifact blobs per workflow run (after SHA-256 dedup) × 10M runs/day ≈ **500 TB/day** written; with 7-day LRU cache eviction ≈ **3.5 PB** hot object storage.

**Math takeaway:** You **cannot** proxy 6 GB/sec of logs or 500 TB/day of caches through your API servers. Runners must upload artifacts, caches, and log chunks **directly to S3/Object Storage via short-lived pre-signed URLs**, while the control plane stays lightweight and handles only DAG state, leases, and metadata!

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core REST & Runner RPC APIs

| Method & Endpoint | Request / Params | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `POST /v1/webhooks/git` | Signed git event (`X-Hub-Signature-256`) | `202 { workflow_run_id }` | Verify HMAC, enqueue workflow parsing |
| `POST /v1/runs/{run_id}/cancel` | `{ reason }` | `200 { status: "CANCELLING" }` | Cancel active run & signal runners |
| `POST /internal/runners/claim` | `{ runner_id, labels[], arch }` | `200 { job_id, lease_token, steps, oidc_url }` | Long-poll claim next ready job |
| `POST /internal/jobs/{jid}/heartbeat` | `{ lease_token, step_idx, status }` | `200 { cancel_requested: bool }` | Renew 30s lease & receive cancel flag |
| `POST /internal/cache/presign` | `{ repo_id, branch, cache_key, sha256 }` | `200 { hit: bool, upload_or_download_url }` | Content-addressed direct S3 cache URL |
| `GET /v1/jobs/{jid}/logs/stream` | `Accept: text/event-stream` | `200 SSE stream` | Live browser tail of scrubbed logs |

### High-Level Architecture

```mermaid
flowchart LR
    GIT["Git Provider Webhook"] --> WH["Webhook Ingest + HMAC Verify"]
    WH --> K1["Kafka (git.events)"]
    K1 --> DAG["DAG Workflow Engine"]
    DAG --> DB[("Control Plane DB (Postgres Sharded by repo_id)")]
    DAG --> Q["Priority Job Queue (Redis / SQS by runner label)"]
    Q --> DISP["Runner Dispatcher & Warm Pool Manager"]
    DISP --> FC["Bare-Metal Host Fleet (Firecracker MicroVMs)"]
    FC -->|"Pre-signed URLs"| S3[("Content-Addressed Object Store (Caches / Artifacts)")]
    FC -->|"Chunked Logs"| LOG["Log Ingest + Secret Scrubber"]
    LOG --> RD[("Redis Streams (Live SSE Tail)")]
    LOG --> S3
    FC -->|"Per-Job JWT"| OIDC["Short-Lived OIDC Token Issuer"]
    OIDC --> CLOUD["AWS / GCP / Azure STS"]
```

**Execution flow:** `Webhook Ingest` verifies the signature and publishes to Kafka. `DAG Workflow Engine` parses the YAML, expands `matrix` jobs, enforces `concurrency` cancellation, writes rows to Postgres, and pushes root jobs (zero unsatisfied `needs:`) into label-specific queues (`ubuntu-24.04-4vcpu`). `Runner Dispatcher` assigns a job to a pre-warmed **Firecracker MicroVM**. Inside the VM, a lightweight agent streams logs through `Log Ingest + Secret Scrubber`, fetches/uploads SHA-256 caches directly to S3, requests a short-lived OIDC JWT for cloud deploys, and reports completion so the DAG engine unlocks downstream jobs.

### UML Design

#### CI/CD Control Plane & Runner Class Diagram

```mermaid
classDiagram
    class DagWorkflowEngine {
        -WorkflowRepo repo
        -JobQueue queue
        +onGitWebhook(event) WorkflowRun
        +expandMatrix(yamlSpec) List~WorkflowJob~
        +cancelStaleRuns(concurrencyGroup, keepRunId) int
        +onJobCompleted(jobId, outcome) List~WorkflowJob~
    }
    class RunnerPoolManager {
        -WarmVmPool pool
        -LeaseStore leases
        +assignJob(jobId, labels) MicroVmInstance
        +renewHeartbeat(jobId, leaseToken) bool
        +reapExpiredLeases() List~long~
    }
    class FirecrackerHostAgent {
        -SnapshotStore snapshots
        +bootFromSnapshot(imageId) MicroVmInstance
        +destroyVm(vmId) void
    }
    class ArtifactCacheService {
        -BlobMetadataRepo blobs
        -S3Signer signer
        +resolveCache(repoId, branch, key) PresignedUrl
        +commitBlob(sha256, sizeBytes) void
    }
    class OidcTokenIssuer {
        -HsmSigningKey key
        +mintJobJwt(repoId, ref, env, audience) string
    }
    DagWorkflowEngine --> RunnerPoolManager : dispatches ready jobs
    RunnerPoolManager --> FirecrackerHostAgent : leases & tears down VM
    FirecrackerHostAgent --> ArtifactCacheService : direct S3 presigned I/O
    FirecrackerHostAgent --> OidcTokenIssuer : fetches deploy JWT
```

#### Workflow Job Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> WAITING_DEPS : Parsed into DAG
    WAITING_DEPS --> QUEUED : All needs[] succeeded
    WAITING_DEPS --> SKIPPED : Upstream dependency failed
    QUEUED --> ASSIGNED : Warm MicroVM leased
    ASSIGNED --> RUNNING : Snapshot resumed + code checked out
    RUNNING --> SUCCEEDED : Exit code 0 + artifacts committed
    RUNNING --> FAILED : Non-zero exit or timeout
    RUNNING --> CANCELLED : Concurrency group superseded or user cancel
    QUEUED --> CANCELLED : Cancelled before runner pickup
    SUCCEEDED --> [*] : MicroVM destroyed immediately
    FAILED --> [*] : MicroVM destroyed immediately
    CANCELLED --> [*] : MicroVM destroyed immediately
```

### Detailed Database & Storage Schema Design

Shard control-plane metadata in PostgreSQL by **`repo_id`** so all workflow runs, jobs, dependency edges, and concurrency locks for a repository live on one shard—enabling single-shard ACID transitions when a job finishes and unlocks downstream jobs.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    WORKFLOW_RUNS ||--o{ WORKFLOW_JOBS : "contains"
    WORKFLOW_JOBS ||--o{ JOB_DEPENDENCIES : "depends on"
    WORKFLOW_RUNS ||--o{ ARTIFACT_REFS : "produces"
    ARTIFACT_BLOBS ||--o{ ARTIFACT_REFS : "deduplicates"

    WORKFLOW_RUNS {
        bigint run_id PK
        bigint repo_id
        varchar git_ref
        char commit_sha
        varchar concurrency_group
        varchar status
        timestamp created_at
    }
    WORKFLOW_JOBS {
        bigint job_id PK
        bigint run_id FK
        bigint repo_id
        varchar job_key
        varchar runner_label
        varchar status
        bigint lease_owner_vm
        int fencing_token
        timestamp lease_expires_at
    }
    JOB_DEPENDENCIES {
        bigint job_id PK
        bigint depends_on_job_id PK
        bigint repo_id
    }
    ARTIFACT_BLOBS {
        char sha256 PK
        bigint size_bytes
        varchar s3_uri
        int ref_count
        timestamp created_at
    }
    ARTIFACT_REFS {
        bigint ref_id PK
        bigint repo_id
        bigint run_id FK
        varchar scope_branch
        varchar cache_key
        char sha256 FK
        timestamp last_accessed_at
    }
```

#### Relational SQL DDL (PostgreSQL — Sharded by `repo_id`)

```sql
CREATE TABLE workflow_runs (
    run_id            BIGINT       PRIMARY KEY,
    repo_id           BIGINT       NOT NULL,
    git_ref           VARCHAR(256) NOT NULL,
    commit_sha        CHAR(40)     NOT NULL,
    concurrency_group VARCHAR(256) NULL,
    status            VARCHAR(20)  NOT NULL DEFAULT 'QUEUED',
    created_at        TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Fast O(1) lookup to cancel older active runs in the same PR concurrency group
CREATE INDEX idx_runs_concurrency_active
    ON workflow_runs (repo_id, concurrency_group, run_id DESC)
    WHERE status IN ('QUEUED', 'RUNNING');

CREATE TABLE workflow_jobs (
    job_id           BIGINT       PRIMARY KEY,
    run_id           BIGINT       NOT NULL REFERENCES workflow_runs(run_id),
    repo_id          BIGINT       NOT NULL,
    job_key          VARCHAR(128) NOT NULL,
    runner_label     VARCHAR(64)  NOT NULL,
    status           VARCHAR(20)  NOT NULL DEFAULT 'WAITING_DEPS',
    lease_owner_vm   BIGINT       NULL,
    fencing_token    INTEGER      NOT NULL DEFAULT 0,
    lease_expires_at TIMESTAMPTZ  NULL,
    CONSTRAINT uq_run_job_key UNIQUE (run_id, job_key)
);

-- Powers lease reaper to detect crashed MicroVMs in O(log N)
CREATE INDEX idx_jobs_expired_leases
    ON workflow_jobs (lease_expires_at)
    WHERE status = 'RUNNING';

CREATE TABLE job_dependencies (
    job_id            BIGINT NOT NULL REFERENCES workflow_jobs(job_id),
    depends_on_job_id BIGINT NOT NULL REFERENCES workflow_jobs(job_id),
    repo_id           BIGINT NOT NULL,
    PRIMARY KEY (job_id, depends_on_job_id)
);

CREATE TABLE artifact_blobs (
    sha256     CHAR(64)    PRIMARY KEY,
    size_bytes BIGINT      NOT NULL CHECK (size_bytes >= 0),
    s3_uri     TEXT        NOT NULL,
    ref_count  INTEGER     NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE artifact_refs (
    ref_id           BIGINT       PRIMARY KEY,
    repo_id          BIGINT       NOT NULL,
    run_id           BIGINT       NOT NULL REFERENCES workflow_runs(run_id),
    scope_branch     VARCHAR(256) NOT NULL,
    cache_key        VARCHAR(512) NOT NULL,
    sha256           CHAR(64)     NOT NULL REFERENCES artifact_blobs(sha256),
    last_accessed_at TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Prefix-match cache lookups scoped strictly to (repo_id, scope_branch)
CREATE INDEX idx_artifact_cache_lookup
    ON artifact_refs (repo_id, scope_branch, cache_key, last_accessed_at DESC);
```

#### Non-Relational Storage & Streaming Schema (Redis + S3)

| Store | Key / Path Pattern | Structure & TTL | Why It Works |
| :--- | :--- | :--- | :--- |
| **Redis Queue** | `jobs:ready:{runner_label}` | `ZSET` (score = priority + enqueued_ts) | Fair scheduling per tenant & instant dispatch by runner label |
| **Redis Warm Pool** | `pool:warm:{region}:{image}` | `LIST` of pre-booted VM IDs (TTL `10m`) | Pops a ready Firecracker VM in `< 5 ms` for `< 2 s` cold start |
| **Redis Streams** | `logs:live:{job_id}` | `XADD` scrubbed chunks (TTL `30m`) | Powers live browser SSE tail with resume via stream ID |
| **S3 Blobs** | `s3://ci-blobs/{sha256[:2]}/{sha256}` | Immutable gzipped content-addressed object | Deduplicates identical `node_modules` / Docker layers globally |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Webhook → DAG Workflow Engine (Matrix & Concurrency Cancellation)

When a developer pushes a commit, the YAML workflow is compiled into a **DAG** inside a single Postgres transaction on the `repo_id` shard:
- **Matrix expansion:** A job with `matrix: { os: [ubuntu, macos], py: [3.11, 3.12] }` expands into 4 distinct `workflow_jobs` rows (`test-ubuntu-3.11`, etc.), each inheriting the parent's `needs:` edges.
- **Unlocking downstream jobs:** When job `build` finishes `SUCCEEDED`, the engine queries `job_dependencies` for children waiting on `build`. Any child whose remaining unfinished dependencies drop to `0` flips atomically from `WAITING_DEPS` to `QUEUED` and enters Redis.
- **`cancel-in-progress` concurrency groups:** If a developer pushes 3 commits to `PR #42` in 30 seconds, the new run checks `idx_runs_concurrency_active` for `concurrency_group = "pr-42"`, marks older runs `CANCELLED`, increments their jobs' `fencing_token`, and sets `cancel_requested = true` on the next runner heartbeat (while ignoring any stale results from old fencing tokens).

### 2. Ephemeral Sandboxed Runners: Firecracker MicroVMs + Warm Pools

Why not run CI jobs inside plain Docker containers on shared Linux nodes? Because containers **share the host Linux kernel**. A single kernel zero-day inside an untrusted pull request lets an attacker escape the container and steal secrets from every other build on that machine!

Instead, run every job inside a **Firecracker MicroVM** (the same KVM-based virtualization behind AWS Lambda):
- **Hardware-level isolation:** Each job gets its own tiny Linux kernel, virtual memory, and virtual block device—zero shared kernel surface.
- **Warm snapshot pools (`< 2 s` boot):** Booting a full VM from scratch takes 15–30 seconds. Instead, bare-metal host agents pre-boot a base OS snapshot (with Docker, Git, and common toolchains), freeze its memory to disk, and **restore a MicroVM snapshot in ~150 ms** on demand!
- **Zero-trust teardown:** The instant the job finishes or cancels, the host agent **kills the MicroVM process and wipes its ephemeral block volume**—guaranteeing zero leftover files or credentials for the next tenant.

### 3. Content-Addressed Artifact & Layer Caching (Zero Cache Poisoning)

Re-downloading `node_modules` or rebuilding Docker layers on every commit wastes 70% of CI compute. Store every cache archive in S3 keyed by its **SHA-256 content hash** (`artifact_blobs`) and map logical cache keys (`npm-linux-<lockfile-hash>`) via `artifact_refs`.
- **Direct-to-S3 I/O:** The runner computes the SHA-256 locally, asks `ArtifactCacheService` if that hash already exists (instant dedup!), and otherwise uploads directly to S3 with a 5-minute pre-signed URL.
- **Strict scope isolation (preventing cache poisoning):** A PR from an untrusted feature branch can **read** caches from its own branch or `main`, and **write** only to its own branch scope—it can **never** overwrite `main`'s cache! Otherwise, a malicious PR could poison `main`'s dependency cache and inject a backdoor into the next production release.

### 4. Live Streaming Build Logs & Short-Lived OIDC Secrets

- **Live logs + secret scrubbing:** Runners batch stdout/stderr every 250 ms and push chunks to `Log Ingest`. Before writing to Redis Streams (for live browser SSE) or S3 (for archive), an in-memory **Aho-Corasick multi-pattern scrubber** replaces every registered secret value (and its Base64/URL-encoded forms) with `***`.
- **Short-lived OIDC tokens (death of static deploy keys):** Historically, teams pasted long-lived `AWS_SECRET_ACCESS_KEY` strings into CI secrets—if leaked, attackers owned production for months. With **OIDC**, the runner requests a signed **5-minute JWT** from `OidcTokenIssuer` containing cryptographic claims (`repo: acme/payments`, `ref: refs/heads/main`, `environment: prod`). AWS STS verifies the JWT signature against the CI platform's public JWKS endpoint and issues temporary IAM credentials **only** if the branch and environment match the IAM trust policy!

---

## Easy way to remember this

Think of an **airport security kitchen with disposable cooking pods**. Orders arrive as a recipe dependency chart (**DAG**). Each chef steps into a brand-new, pre-heated sealed pod (**warm Firecracker MicroVM**), grabs pre-chopped ingredients from a tamper-proof pantry (**content-addressed scoped cache**), uses a 5-minute wrist pass to enter the vault (**short-lived OIDC JWT**), and the entire pod is incinerated the second the dish leaves.

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: DAG Workflow Engine with Matrix Expansion & `cancel-in-progress` Concurrency

```python
from collections import defaultdict


class DagWorkflowEngine:
    def __init__(self):
        self.runs = {}  # run_id -> {"group": str, "status": str, "jobs": dict}

    def submit_run(self, run_id, concurrency_group, job_specs):
        # Cancel older active runs in the same concurrency group
        cancelled = []
        for old_id, run in self.runs.items():
            if run["group"] == concurrency_group and run["status"] == "ACTIVE":
                run["status"] = "CANCELLED"
                for j in run["jobs"].values():
                    if j["status"] in ("WAITING_DEPS", "QUEUED", "RUNNING"):
                        j["status"] = "CANCELLED"
                cancelled.append(old_id)

        jobs = {}
        for spec in job_specs:
            variants = spec.get("matrix") or [""]
            for v in variants:
                key = f"{spec['name']}-{v}" if v else spec["name"]
                deps = set(spec.get("needs", []))
                jobs[key] = {"deps": deps, "status": "QUEUED" if not deps else "WAITING_DEPS"}
        self.runs[run_id] = {"group": concurrency_group, "status": "ACTIVE", "jobs": jobs}
        return cancelled

    def ready_jobs(self, run_id):
        return sorted(k for k, j in self.runs[run_id]["jobs"].items() if j["status"] == "QUEUED")

    def complete_job(self, run_id, job_key, outcome="SUCCEEDED"):
        run = self.runs[run_id]
        if run["status"] != "ACTIVE":
            return []  # Fencing guard: ignore completions from cancelled runs
        run["jobs"][job_key]["status"] = outcome
        unlocked = []
        for k, j in run["jobs"].items():
            if j["status"] == "WAITING_DEPS" and job_key in j["deps"]:
                if outcome != "SUCCEEDED":
                    j["status"] = "SKIPPED"
                else:
                    j["deps"].remove(job_key)
                    if not j["deps"]:
                        j["status"] = "QUEUED"
                        unlocked.append(k)
        return sorted(unlocked)


eng = DagWorkflowEngine()
specs = [
    {"name": "build", "needs": []},
    {"name": "test", "needs": ["build"], "matrix": ["py311", "py312"]},
    {"name": "deploy", "needs": ["test-py311", "test-py312"]},
]
assert eng.submit_run("run_1", "pr-42", specs) == []
assert eng.submit_run("run_2", "pr-42", specs) == ["run_1"]  # Cancels stale PR run!
assert eng.runs["run_1"]["status"] == "CANCELLED"
assert eng.ready_jobs("run_2") == ["build"]
assert eng.complete_job("run_2", "build") == ["test-py311", "test-py312"]
assert eng.complete_job("run_2", "test-py311") == []
assert eng.complete_job("run_2", "test-py312") == ["deploy"]
print("Lab A PASS: Cancelled stale run_1 | Matrix fan-out & DAG deploy unlocked cleanly")
```

### Lab B: Scoped Content-Addressed Cache, Log Secret Scrubber & Short-Lived OIDC Verifier

```python
import base64, hashlib, hmac, json, time


class ScopedArtifactCache:
    def __init__(self):
        self.blobs = {}  # sha256 -> bytes (content-addressed dedup)
        self.refs = {}   # (repo, branch, key) -> sha256

    def put(self, repo, branch, key, payload: bytes):
        digest = hashlib.sha256(payload).hexdigest()
        deduped = digest in self.blobs
        self.blobs[digest] = payload
        self.refs[(repo, branch, key)] = digest
        return digest, deduped

    def get(self, repo, branch, key, default_branch="main"):
        # Read own branch first, then safe read-only fallback to main (never other PRs!)
        digest = self.refs.get((repo, branch, key)) or self.refs.get((repo, default_branch, key))
        return self.blobs.get(digest) if digest else None


def scrub_log(line: str, secrets: list) -> str:
    for s in secrets:
        b64 = base64.b64encode(s.encode()).decode()
        line = line.replace(s, "***").replace(b64, "***")
    return line


def mint_and_verify_oidc(signing_key: bytes, claims: dict, required_ref: str, now: int):
    body = json.dumps(claims, sort_keys=True).encode()
    sig = hmac.new(signing_key, body, hashlib.sha256).hexdigest()
    # Cloud STS verification: check signature, expiry, and exact git ref claim
    expected_sig = hmac.new(signing_key, body, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(sig, expected_sig):
        return False, "BAD_SIG"
    if claims["exp"] < now:
        return False, "EXPIRED"
    if claims["ref"] != required_ref:
        return False, "BRANCH_NOT_ALLOWED"
    return True, "AWS_STS_ASSUMED"


cache = ScopedArtifactCache()
d1, dedup1 = cache.put("acme/app", "main", "npm-v1", b"pkg-tarball-bytes")
d2, dedup2 = cache.put("acme/app", "pr-99", "npm-v1", b"pkg-tarball-bytes")
assert d1 == d2 and (dedup1 is False) and (dedup2 is True)  # Deduplicated!
assert cache.get("acme/app", "pr-100", "npm-v1") == b"pkg-tarball-bytes"  # Fallback to main
assert cache.put("acme/app", "pr-99", "poison", b"evil") and cache.get("acme/app", "main", "poison") is None

clean = scrub_log("Deploying with tok_super_secret_99 and b64 dG9rX3N1cGVyX3NlY3JldF85OQ==", ["tok_super_secret_99"])
assert "super_secret" not in clean and clean.count("***") == 2

key = b"hsm-oidc-key"
ok_prod, r1 = mint_and_verify_oidc(key, {"repo": "acme/app", "ref": "refs/heads/main", "exp": 2000}, "refs/heads/main", 1500)
ok_fork, r2 = mint_and_verify_oidc(key, {"repo": "acme/app", "ref": "refs/pull/99", "exp": 2000}, "refs/heads/main", 1500)
assert ok_prod and r1 == "AWS_STS_ASSUMED" and (not ok_fork) and r2 == "BRANCH_NOT_ALLOWED"
print("Lab B PASS: Content-addressed cache isolated | Secrets scrubbed | OIDC branch policy enforced")
```

### 3 quick variations to try

1. **Diamond DAG failure propagation:** Fail `test-py311` in Lab A and verify `deploy` transitions immediately to `SKIPPED` while `test-py312` finishes cleanly.
2. **Prefix restore keys:** Extend `ScopedArtifactCache.get` to support ordered `restore_keys` prefixes (`npm-linux-` fallback when the exact lockfile hash misses).
3. **Self-hosted runner routing:** Add a `tenant_id` check in `RunnerPoolManager` so private enterprise jobs route exclusively to customer-owned runner pools.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **Why use Firecracker MicroVMs instead of Kubernetes pods with gVisor or hardened Docker containers?**  
   Docker shares the host Linux kernel, making container breakouts catastrophic in multi-tenant CI. Firecracker gives full KVM hardware virtualization with a separate kernel per job while booting from warm snapshots in `< 200 ms`—giving near-container startup speed with true VM security boundaries.

2. **How do you prevent a noisy neighbor tenant from starving the global runner pool during a 10,000-job matrix storm?**  
   Enforce **per-org concurrency quotas** (e.g., 500 concurrent jobs on Pro tier) at the `DAG Workflow Engine` before pushing to the ready queue, and use **Weighted Fair Queuing (WFQ)** across tenant queues so one huge burst never blocks small teams' single-job PR checks.

3. **A runner loses network connectivity for 45 seconds mid-build and its 30-second lease expires. What stops two runners from running the same deploy job concurrently?**  
   Every job lease carries a monotonically increasing **`fencing_token`**. When the reaper reassigns the job (or marks it failed—note that non-idempotent `deploy` jobs default to **fail-fast**, not blind auto-retry!), downstream artifact commits, status updates, and OIDC token exchanges reject any request carrying the stale `fencing_token`.

4. **How do you handle a 500 MB runaway log loop (`while true; do echo spam; done`) inside a buggy test?**  
   Enforce a **per-step line rate cap** and **hard max log size** (e.g., 50 MB per job) right inside the runner agent and `Log Ingest`. Once breached, truncate further output with a clear warning banner instead of crashing the browser SSE stream or blowing up Redis memory.

5. **How do you protect production secrets when an external contributor opens a Pull Request from a public fork?**  
   Never inject repository secrets or mint privileged OIDC tokens for `pull_request` events originating from untrusted forks. Require a maintainer approval gate before running workflows from first-time contributors, and restrict fork PRs to read-only `GITHUB_TOKEN` scopes.

---

## 30-second chapter cheat sheet

- **DAG + concurrency:** Parse YAML into a Postgres DAG sharded by `repo_id`; use partial indexes and **fencing tokens** to cleanly `cancel-in-progress` stale PR runs.
- **Zero-trust speed:** Execute untrusted builds inside **ephemeral Firecracker MicroVMs** restored from warm snapshots in `< 2 s` and destroyed right after exit.
- **No control-plane bottleneck:** Stream caches, artifacts, and archived logs **directly from runners to S3** via pre-signed URLs with **SHA-256 deduplication** and strict branch-scoped read/write rules.
- **Modern security:** Scrub live SSE logs before persistence, and replace static cloud keys with **short-lived OIDC JWTs** bound to exact `(repo, branch, environment)` claims.

**Next chapter — Practice 49 — Design a Real-Time Recommendation & Personalization Engine (TikTok / Netflix).**

---

## Technical References

- [Firecracker: Lightweight Virtualization for Serverless Applications (NSDI '20 Paper)](https://www.usenix.org/conference/nsdi20/presentation/agache)
- [GitHub Docs: Security Hardening with OpenID Connect (OIDC)](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect)
- [GitHub Docs: Dependency Caching & Branch Scope Isolation](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/caching-dependencies-to-speed-up-workflows)
- [Bazel Remote Execution & Content-Addressable Storage API](https://bazel.build/remote/caching)
- [Buildkite / AWS: Scaling Ephemeral CI Runners with Warm Pools](https://aws.amazon.com/blogs/compute/scaling-ci-cd-runners-with-aws/)
