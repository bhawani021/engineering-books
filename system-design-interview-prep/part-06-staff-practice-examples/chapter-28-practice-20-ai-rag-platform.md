# Chapter 28 — Practice 20 — Design an AI / RAG Chat & Search Platform at Scale

*System Design Interview Preparation: From Zero to Offer · Part 6 — Staff-Level Practice Examples (Level 4)*  
**Bhawani Shanker**

> **Where we are:** Step 28 of 60 · Practice 20 of 50 (Level 4 — Staff) · Previously: Collaborative Document Editor (Practice 19) · Now: Practice 20 — AI / RAG Chat & Search Platform at Scale · Next: Pastebin / Code Snippet Service (Practice 21)  
> **One-sentence big idea:** Build a fast, safe enterprise AI assistant by separating offline document chunking from online **ACL-filtered hybrid search (BM25 + Vector HNSW + Reranker)**, streaming answers over **SSE**, and slashing cost and latency with **semantic caching**, **tiered model routing**, and strict **safety guardrails**.

---

## Step 1 (R): Clarifying Requirements

"Design an AI chat and search platform like ChatGPT Enterprise, Perplexity, or Glean" is now one of the most popular L5 and L6 interview questions. The trap is spending 40 minutes talking about transformer weights instead of distributed systems. Ground the interview in **Retrieval-Augmented Generation (RAG)**—feeding private, up-to-date documents to an LLM at query time.

**Functional requirements:**
- **Document ingestion & sync:** Upload and keep fresh PDFs, Wikis, Slack messages, and docs (handle creates, edits, and deletes).
- **Grounded Q&A chat:** Users ask natural-language questions and receive streaming answers with clickable inline citations (`[1]`, `[2]`).
- **Strict permission enforcement (ACLs):** A user must *never* see an answer built from a document they do not have permission to open (e.g., payroll or board decks).
- **Multi-turn conversation memory:** Support follow-up questions like *"Summarize point #2 in a table."*

**Non-functional requirements:**
- **Low Time-to-First-Token (TTFT):** Stream the first token in `< 800 ms` (p95), even if full generation takes 4–6 seconds.
- **High accuracy & low hallucination:** Every claim must trace back to retrieved chunks; if no chunk answers it, say *"I don't know."*
- **Cost & throughput control:** Support 10M DAU without burning millions of dollars on unnecessary frontier LLM calls.
- **Enterprise safety:** Block PII leaks, defend against prompt injection hidden in documents, and enforce per-tenant token limits.

**Out of scope:** Pre-training or fine-tuning foundation models from scratch, voice/video generation, and building custom GPU kernels.

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a mid-to-large enterprise AI platform serving **10M DAU** across thousands of companies, indexing **100M documents**.

- **Query traffic:** Each active user asks **5 questions/day** → `50M queries/day`.
  - Average QPS: `50M / 100,000 ≈ 500 QPS`. Peak (`3×`) ≈ **1,500 QPS**.
- **Token throughput (the real bottleneck!):**
  - Average prompt (system instructions + 5 retrieved chunks + history) ≈ **2,500 input tokens**.
  - Average answer ≈ **500 output tokens**.
  - Peak output rate: `1,500 QPS × 500 = 750,000 output tokens/sec`!
  - Even with a **35% semantic cache hit rate** and **60% of misses routed to a fast small model**, frontier LLM spend drops by **~75%**.
- **Vector index memory (HNSW):**
  - `100M documents × 10 chunks/doc = 1 billion chunks`.
  - Standard embedding = `1,536 dimensions × 4 bytes (float32) ≈ 6 KB/vector`.
  - Raw vectors: `1B × 6 KB = 6 TB`! With `int8` / Product Quantization (4×–8× compression) + HNSW graph overhead (~1.5×), RAM needed is **~1.5–2 TB**, sharded across **~30–40 vector nodes** (64 GB RAM each), partitioned by `tenant_id`.

The math makes three bottlenecks jump off the page: **vector RAM cost**, **LLM latency (TTFT)**, and **token bill explosion**.

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core APIs

- `POST /v1/chat/completions` (`Accept: text/event-stream`)  
  - Body: `{ "conversation_id": "c_91", "query": "What is our Q4 PTO policy?" }`  
  - Returns an **SSE token stream**: `data: {"token": "Employees "}`, followed by a final `citations` event (`[{"id": 1, "doc_id": "d_42", "chunk_id": 7}]`).
- `POST /v1/documents/ingest` — Body: `{ "tenant_id": "t_1", "doc_id": "d_42", "acl_groups": ["all-staff"], "s3_uri": "..." }` → returns `202 Accepted`.
- `DELETE /v1/documents/{doc_id}` — Triggers asynchronous tombstoning across both BM25 and Vector indexes.

### Detailed Database & Storage Schema Design

An enterprise RAG platform coordinates five specialized storage engines—keeping raw files cheap, ACL metadata strictly ACID, hybrid search sub-50 ms, and chat turns low-latency:

- **Object Storage (S3):** Raw uploaded PDFs, docs, and extracted text.
- **Metadata & ACL Store (PostgreSQL):** Document versions, chunk text, `tenant_id`, and `acl_groups`.
- **Hybrid Search Engine (BM25 + Vector HNSW):** Sharded by `tenant_id`; supports **pre-filtered** keyword + vector search (e.g., Elasticsearch/OpenSearch, Qdrant, or Milvus).
- **Semantic Cache (Redis + Vector Index):** Maps query embeddings (scoped by `tenant_id` + `acl_hash`) to cached answers.
- **Conversation Store (Cassandra / DynamoDB):** Stores recent turns keyed by `conversation_id` for sliding-window chat history.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    TENANTS {
        varchar tenant_id PK
        varchar shard_tier
        int tpm_limit
        varchar default_model
        timestamptz created_at
    }
    DOCUMENTS {
        uuid doc_id PK
        varchar tenant_id FK
        varchar external_source_id
        varchar title
        text s3_uri
        text_array acl_groups
        int doc_version
        varchar status
        timestamptz updated_at
    }
    DOCUMENT_CHUNKS {
        uuid chunk_id PK
        uuid doc_id FK
        varchar tenant_id FK
        int chunk_index
        char content_sha256
        text chunk_text
        text_array acl_groups
        int token_count
        boolean is_tombstoned
        timestamptz indexed_at
    }
    CONVERSATIONS {
        uuid conversation_id PK
        varchar tenant_id FK
        varchar user_id
        timestamptz created_at
        timestamptz last_active_at
    }
    CHAT_TURNS {
        uuid conversation_id PK
        int turn_seq PK
        varchar role
        text redacted_content
        jsonb cited_chunk_ids
        varchar routed_model
        int total_tokens
        timestamptz created_at
    }

    TENANTS ||--o{ DOCUMENTS : "isolates corpus"
    DOCUMENTS ||--|{ DOCUMENT_CHUNKS : "splits into overlapping chunks"
    TENANTS ||--o{ CONVERSATIONS : "scopes chat history"
    CONVERSATIONS ||--|{ CHAT_TURNS : "stores multi-turn memory"
```

#### Concrete SQL DDL (PostgreSQL — Tenants, Documents & Incremental Chunk Diffing)

```sql
-- 1. Multi-Tenant Isolation & Token-Per-Minute Quotas
CREATE TABLE tenants (
    tenant_id     VARCHAR(64) PRIMARY KEY,
    shard_tier    VARCHAR(16) NOT NULL DEFAULT 'SHARED' CHECK (shard_tier IN ('SHARED','DEDICATED')),
    tpm_limit     INT NOT NULL DEFAULT 200000 CHECK (tpm_limit > 0),
    default_model VARCHAR(64) NOT NULL DEFAULT 'small-fast-llm',
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. Source Document Registry & Live Group ACLs
CREATE TABLE documents (
    doc_id             UUID PRIMARY KEY,
    tenant_id          VARCHAR(64) NOT NULL REFERENCES tenants(tenant_id),
    external_source_id VARCHAR(255) NOT NULL, -- e.g. Google Drive / Confluence ID
    title              VARCHAR(512) NOT NULL,
    s3_uri             TEXT NOT NULL,
    acl_groups         TEXT[] NOT NULL,       -- Never store raw user_ids; store group/role IDs!
    doc_version        INT NOT NULL DEFAULT 1,
    status             VARCHAR(16) NOT NULL CHECK (status IN ('INGESTING','INDEXED','DELETED')),
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (tenant_id, external_source_id)
);

CREATE INDEX idx_documents_tenant_acl ON documents USING GIN (acl_groups);

-- 3. Chunk Catalog (Enables SHA-256 Incremental Re-Embedding & Fast Tombstoning)
CREATE TABLE document_chunks (
    chunk_id       UUID PRIMARY KEY,
    doc_id         UUID NOT NULL REFERENCES documents(doc_id) ON DELETE CASCADE,
    tenant_id      VARCHAR(64) NOT NULL,
    chunk_index    INT NOT NULL CHECK (chunk_index >= 0),
    content_sha256 CHAR(64) NOT NULL,         -- Skip re-embedding unchanged chunks on doc edit
    chunk_text     TEXT NOT NULL,
    acl_groups     TEXT[] NOT NULL,           -- Denormalized for fast pre-filter sync
    token_count    INT NOT NULL CHECK (token_count > 0),
    is_tombstoned  BOOLEAN NOT NULL DEFAULT FALSE,
    indexed_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (doc_id, chunk_index)
);

CREATE INDEX idx_chunks_tenant_active
    ON document_chunks (tenant_id, doc_id)
    WHERE is_tombstoned = FALSE;
```

#### Hybrid Vector/BM25 Index, Redis Semantic Cache & Conversation Schemas

```json
// 1. Hybrid Search Index Document (OpenSearch / Qdrant — Sharded by tenant_id)
{
  "chunk_id": "chk_98a2",
  "tenant_id": "acme",                         // Routing / Partition Key (whale tenants get dedicated shards)
  "doc_id": "d_42",
  "acl_groups": ["all-staff", "eng-core"],     // Keyword inverted bitmap for PRE-RETRIEVAL filter
  "is_tombstoned": false,
  "text_bm25": "Q4 PTO Policy: Error ERR_5042 VPN reset steps...",
  "embedding_int8": [12, -44, 89, "..."]       // 1536-dim scalar-quantized int8 HNSW (m=16, ef_construction=200, cosine)
}
```

- **Redis Semantic Cache & TPM Token Bucket:**
  - `semcache:{tenant_id}:{acl_hash}` → Redis Vector Search index (`HNSW`, cosine similarity `>= 0.92`, TTL `1h`—strictly partitioned by `tenant_id` + `acl_hash` so cached answers never leak across permission boundaries!).
  - `ratelimit:tpm:{tenant_id}:{minute_bucket}` → Redis atomic counter (`INCRBY est_tokens`, `EXPIRE 120s`) enforcing per-tenant Tokens-Per-Minute caps.
- **Conversation Store (DynamoDB / Cassandra):** Partition Key `conversation_id`, Sort Key `turn_seq` (descending scan of last `N = 10` turns for sliding-window memory, 90-day configurable tenant TTL).
- **Sharding & Retention Rules:** Pack small tenants onto shared HNSW shards with `tenant_id` routing keys; promote "whale" tenants (> 5M chunks) to dedicated shards (`shard_tier = 'DEDICATED'`). Compact tombstoned chunks nightly and enforce immediate soft-delete filtering (`is_tombstoned = false`) so deleted documents vanish from search in < 1 second.

### High-Level Architecture (Offline Ingestion + Online Streaming)

```mermaid
flowchart TB
    subgraph Offline["Offline Ingestion Pipeline (Async)"]
        Upload["Doc Upload / Connector"] --> Obj[("Object Storage")]
        Upload --> Kafka["Ingestion Queue (Kafka)"]
        Kafka --> Parse["Parser + Smart Chunker"]
        Parse --> Embed["Embedding Workers"]
        Embed --> Index[("Hybrid Index: BM25 + Vector HNSW")]
        Parse --> MetaDB[("Metadata & ACL DB")]
    end

    subgraph Online["Online Query & Streaming Path (SSE)"]
        User["User Client"] --> GW["API Gateway (Token Rate Limit)"]
        GW --> GuardIn["Input Guardrails (PII + Injection)"]
        GuardIn --> SemCache["Semantic Cache (Tenant + ACL Scoped)"]
        SemCache -->|Cache Hit| User
        SemCache -->|Cache Miss| Ret["Hybrid Retriever (Pre-Filtered ACL)"]
        Ret --> Index
        Ret --> Rerank["Cross-Encoder Reranker (Top 50 -> Top 5)"]
        Rerank --> Router["Tiered Model Router"]
        Router -->|Simple Query| SmallLLM["Small Fast LLM"]
        Router -->|Complex Query| BigLLM["Frontier LLM"]
        SmallLLM --> GuardOut["Output Guardrails (Citation Grounding)"]
        BigLLM --> GuardOut
        GuardOut -->|SSE Token Stream| User
    end
```

**End-to-end flow:** Offline workers parse new files, split them into overlapping chunks, tag each chunk with its `tenant_id` and `acl_groups`, generate embeddings, and write to the Hybrid Index. Online, a user prompt passes input guardrails and checks the ACL-scoped Semantic Cache. On a miss, the Retriever enforces ACLs *before* running BM25 + HNSW search, fuses the top 50 candidates, reranks down to the top 5 chunks, picks the cheapest capable LLM via the Tiered Router, and streams grounded tokens back over SSE.

### UML Design (Domain Model & ACL-Filtered Streaming RAG Flow)

#### Domain & Service Class Diagram

```mermaid
classDiagram
    class IngestionPipeline {
        +ingestDocument(tenantId, docMeta, s3Uri) JobId
        +deleteDocument(tenantId, docId) void
        -diffChunkHashes(oldChunks, newChunks) ChunkDiff
    }
    class SmartChunker {
        +splitRecursive(parsedDoc, maxTokens, overlapPct) DocumentChunk[]
        +scanForPromptInjection(chunkText) bool
    }
    class RAGOrchestrator {
        +streamChatCompletion(tenantId, userId, convId, query) SSEStream
        -assemblePrompt(systemRules, topChunks, history) Prompt
    }
    class InputGuardrail {
        +redactPII(rawText) RedactedPayload
        +detectJailbreak(text) bool
        +consumeTokenBudget(tenantId, estTokens) bool
    }
    class SemanticCache {
        +lookup(tenantId, aclHash, queryVec, threshold) CachedAnswer
        +store(tenantId, aclHash, queryVec, answer, ttlSec) void
    }
    class HybridRetriever {
        +searchPreFiltered(tenantId, aclGroups, query, queryVec) RankedChunk[]
        -fuseRRF(bm25List, vectorList, k) RankedChunk[]
    }
    class CrossEncoderReranker {
        +rerank(query, candidates50, topK) RankedChunk[]
    }
    class TieredModelRouter {
        +selectModel(query, chunkCount, complexityScore) LLMClient
    }
    class OutputCitationVerifier {
        +verifyInlineCitations(streamedText, allowedChunkIds) bool
    }

    IngestionPipeline --> SmartChunker : structure-aware chunking
    RAGOrchestrator --> InputGuardrail : PII + TPM check
    RAGOrchestrator --> SemanticCache : tenant+ACL lookup
    RAGOrchestrator --> HybridRetriever : pre-filtered BM25+HNSW
    RAGOrchestrator --> CrossEncoderReranker : Top 50 -> Top 5
    RAGOrchestrator --> TieredModelRouter : small vs frontier LLM
    RAGOrchestrator --> OutputCitationVerifier : grounds citations
```

#### Critical Sequence: Pre-Retrieval ACL Filtering, Semantic Cache & Grounded SSE Streaming

```mermaid
sequenceDiagram
    participant U as User Client
    participant GW as Gateway + InputGuardrail
    participant IAM as Auth / IAM Cache
    participant SC as SemanticCache (Redis)
    participant Ret as HybridRetriever + Reranker
    participant Rtr as TieredModelRouter + LLM

    U->>GW: POST /v1/chat/completions (Accept: text/event-stream)
    GW->>GW: Redact PII ([EMAIL_1], [SSN_1]) + Check Jailbreak
    GW->>IAM: Fetch live acl_groups for user_id (30s TTL)
    IAM-->>GW: acl_groups=["all-staff"], acl_hash="h_9a"

    GW->>SC: Vector lookup (tenant="acme", acl_hash="h_9a", sim >= 0.92)
    alt Semantic Cache Hit
        SC-->>GW: Cached grounded answer + citations
        GW-->>U: SSE stream cached answer (< 80 ms TTFT)
    else Cache Miss
        GW->>GW: Enforce Redis TPM token bucket (429 if exceeded)
        GW->>Ret: searchPreFiltered(tenant="acme", acl=["all-staff"], query, vec)
        Ret->>Ret: Build ACL pre-filter bitmap (restricted Finance chunks invisible!)
        Ret->>Ret: Run BM25 (Top 50) + int8 HNSW (Top 50) -> RRF -> Rerank to Top 5
        Ret-->>GW: Top 5 authorized chunks (sandboxed in XML context delimiters)

        GW->>Rtr: Route prompt (simple -> small-fast-llm, complex -> frontier-llm)
        loop Token-by-Token Generation (< 800 ms TTFT)
            Rtr-->>GW: Token delta
            GW-->>U: data: {"token": "..."}
        end
        GW->>GW: Verify every inline [chunk_id] exists in Top 5 set
        GW-->>U: event: citations [{"id": 1, "doc_id": "d_42", "chunk_id": 7}]
        GW--)SC: Async store answer under (tenant="acme", acl_hash="h_9a")
    end
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Offline Ingestion & Smart Chunking

Naive fixed-size splitting (chopping every 500 characters) cuts tables and sentences right in half, ruining retrieval quality. Use **structure-aware recursive chunking** (split by headings → paragraphs → sentences, ~300–500 tokens per chunk with **10–15% overlap**) and prepend document title and section headers to every chunk. When a file changes, hash each chunk (`sha256(text)`), re-embed **only modified chunks**, and delete orphaned chunk IDs.

### 2. Hybrid Search (BM25 + Vector HNSW) + Reranking

Pure vector search is great at meaning (*"vacation days"* matches *"PTO policy"*), yet surprisingly bad at exact error codes (`ERR_5042`), product SKUs, or acronyms. Pure keyword search (BM25) nails exact codes but misses synonyms. Combine both!

| Stage | Technique | Input → Output | Latency Budget | Why You Need It |
| :--- | :--- | :--- | :--- | :--- |
| **1. Lexical** | BM25 Inverted Index | Millions → Top 50 | `~15 ms` | Exact IDs, error codes, proper nouns |
| **2. Semantic** | Vector HNSW (ANN) | Millions → Top 50 | `~25 ms` | Synonyms, paraphrased intent |
| **3. Fusion** | **Reciprocal Rank Fusion (RRF)** | 100 → Top 50 | `< 1 ms` | Combines ranks without fragile score tuning |
| **4. Rerank** | Cross-Encoder Reranker | Top 50 → Top 5 | `~60–100 ms` | Reads `(query, chunk)` jointly for high precision |

RRF uses one dead-simple formula: `score(doc) = sum(1 / (60 + rank_i))`. A chunk ranked near the top in *both* BM25 and Vector shoots straight to #1.

### 3. Pre-Retrieval ACL Permission Filtering (Security Non-Negotiable!)

Never run top-K vector search first and filter out unauthorized chunks afterward (**post-filtering**). Two disasters happen if you post-filter:
1. If all top 20 chunks belong to a restricted Finance folder, post-filtering leaves **zero chunks**—even when a public doc at rank #25 had the answer!
2. Timing or "no result" side-channels can leak that a secret document exists.

Instead, enforce **pre-retrieval ACL filtering**: shard by `tenant_id`, fetch the caller's live `acl_groups` from the Auth/Directory cache, and pass an ACL bitmap filter *inside* the BM25 and HNSW traversal so unauthorized chunks are completely invisible during graph search.

```mermaid
flowchart LR
    Q["User Query + Live ACL Groups"] --> Filter["Pre-Filter Bitmap"] --> Search["BM25 + HNSW Search"] --> Safe["Authorized Top-K Chunks"]
```

### 4. Streaming (SSE), Semantic Caching & Tiered Model Routing

- **Why SSE over Polling or WebSockets?** LLM answers flow strictly one way (server → client). **Server-Sent Events (SSE)** works over plain HTTP/2, plays nicely with load balancers and firewalls, auto-reconnects, and gives users words in `< 800 ms` instead of staring at a blank spinner for 5 seconds.
- **Semantic Caching:** Exact string caches fail because *"How do I reset my VPN?"* and *"VPN password reset steps"* differ by characters. Embed the query and check Redis for any cached query within cosine similarity `≥ 0.92`—**strictly scoped to the same `tenant_id` and `acl_hash`** so cached answers never cross permission boundaries!
- **Tiered Model Routing:** A lightweight classifier (or heuristics on query length, multi-hop reasoning, and retrieved chunk count) sends 60–70% of simple lookup queries to a **small, cheap model** (10× cheaper, 3× faster TTFT) and reserves the **frontier model** for complex analysis, code synthesis, or low-confidence retries.

### 5. Safety Guardrails & Token Rate Limits

- **Input guardrails:** Redact PII (emails, SSNs, credit cards) with reversible placeholders (`[EMAIL_1]`) before sending prompts to external LLM APIs, and reject classic jailbreak patterns.
- **Prompt-injection defense:** Treat retrieved document text as **untrusted data**, never instructions. Wrap chunks in clear XML delimiters (`<context>...</context>`), instruct the model to ignore commands inside `<context>`, and scan chunks at ingestion for hidden injection payloads.
- **Citation grounding:** Require inline `[chunk_id]` tags and verify that every cited ID actually existed in the retrieved top-5 set before completing the stream.
- **Token-aware rate limiting:** One 100k-token prompt costs 100× more than a 1k-token prompt. Rate-limit tenants by **tokens per minute (TPM)** using a distributed Redis token bucket, not just requests per second (RPS).

---

## Easy way to remember this

Think of an **open-book exam inside a secure corporate library**. Before you walk into the stacks, the security guard checks your **ID badge** and unlocks only the rooms you are allowed to enter (**Pre-Retrieval ACL Filter**). You use *both* the exact word index (**BM25**) and a smart librarian who understands meaning (**Vector HNSW**) to grab 50 pages, quickly pick the best 5 (**Reranker**), and hand them to a junior analyst for easy questions or a senior partner for hard ones (**Tiered Routing**)—writing the answer out loud word-by-word (**SSE**) with page numbers cited!

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Pre-Retrieval ACL-Filtered Hybrid Search (BM25 + Vector + RRF)

```python
import math
from collections import Counter


def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    na = math.sqrt(sum(x * x for x in a))
    nb = math.sqrt(sum(y * y for y in b))
    return dot / (na * nb) if na and nb else 0.0


def bm25_score(query_tokens, doc_tokens, idf, avg_len, k1=1.5, b=0.75):
    tf = Counter(doc_tokens)
    dl = len(doc_tokens)
    score = 0.0
    for t in query_tokens:
        if t in tf:
            num = tf[t] * (k1 + 1)
            den = tf[t] + k1 * (1 - b + b * dl / avg_len)
            score += idf.get(t, 0.0) * (num / den)
    return score


# Toy corpus: each chunk has (id, tenant, acl_groups, text, 3D mock embedding)
CHUNKS = [
    ("c1", "acme", {"hr-exec"}, "executive bonus payout ERR_5042 confidential", [0.95, 0.1, 0.0]),
    ("c2", "acme", {"all-staff"}, "how to fix vpn error ERR_5042 reset client", [0.80, 0.5, 0.1]),
    ("c3", "acme", {"all-staff"}, "remote access network troubleshooting guide", [0.92, 0.4, 0.1]),
    ("c4", "acme", {"all-staff"}, "cafeteria lunch menu pasta salad friday", [0.05, 0.1, 0.99]),
]


def hybrid_search_acl(query_text, query_vec, tenant, user_groups, top_k=2):
    # 1. PRE-RETRIEVAL ACL FILTER: unauthorized chunks never enter scoring!
    allowed = [
        c for c in CHUNKS
        if c[1] == tenant and bool(c[2] & user_groups)
    ]
    tokenized = {c[0]: c[3].lower().split() for c in allowed}
    avg_len = sum(len(t) for t in tokenized.values()) / max(1, len(tokenized))
    df = Counter(tok for toks in tokenized.values() for tok in set(toks))
    idf = {t: math.log((len(allowed) - f + 0.5) / (f + 0.5) + 1.0) for t, f in df.items()}

    q_toks = query_text.lower().split()
    bm25_ranked = sorted(allowed, key=lambda c: bm25_score(q_toks, tokenized[c[0]], idf, avg_len), reverse=True)
    vec_ranked = sorted(allowed, key=lambda c: cosine(query_vec, c[4]), reverse=True)

    # 2. RECIPROCAL RANK FUSION (RRF)
    rrf = Counter()
    for rank, c in enumerate(bm25_ranked, start=1):
        rrf[c[0]] += 1.0 / (60 + rank)
    for rank, c in enumerate(vec_ranked, start=1):
        rrf[c[0]] += 1.0 / (60 + rank)

    return [cid for cid, _ in rrf.most_common(top_k)]


results = hybrid_search_acl(
    query_text="fix vpn ERR_5042",
    query_vec=[0.85, 0.45, 0.1],
    tenant="acme",
    user_groups={"all-staff"},
    top_k=2,
)
assert "c1" not in results, "ACL leak! Executive chunk must never appear"
assert results[0] == "c2", f"Expected exact+semantic match c2 first, got {results}"
assert results == ["c2", "c3"]
print(f"Lab A PASS: Pre-filtered ACL hybrid search ranked {results} (blocked c1)")
```

### Lab B: Semantic Cache + Tiered Model Router + PII & Token Guardrail

```python
import math
import re


def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    na = math.sqrt(sum(x * x for x in a))
    nb = math.sqrt(sum(y * y for y in b))
    return dot / (na * nb) if na and nb else 0.0


def redact_pii(text):
    text = re.sub(r"\b[\w.-]+@[\w.-]+\.\w+\b", "[EMAIL_REDACTED]", text)
    text = re.sub(r"\b\d{3}-\d{2}-\d{4}\b", "[SSN_REDACTED]", text)
    return text


class RAGGateway:
    def __init__(self, sim_threshold=0.92, tpm_limit=2000):
        self.sim_threshold = sim_threshold
        self.cache = []  # (tenant, acl_key, vec, answer)
        self.tpm_limit = tpm_limit
        self.tokens_used = {}

    def _consume_tokens(self, tenant, tokens):
        used = self.tokens_used.get(tenant, 0)
        if used + tokens > self.tpm_limit:
            return False
        self.tokens_used[tenant] = used + tokens
        return True

    def handle(self, tenant, acl_key, prompt, vec, complex_reasoning=False):
        clean_prompt = redact_pii(prompt)
        # 1. Check tenant+ACL-scoped semantic cache first
        for c_tenant, c_acl, c_vec, c_ans in self.cache:
            if c_tenant == tenant and c_acl == acl_key and cosine(vec, c_vec) >= self.sim_threshold:
                return {"source": "semantic_cache", "model": "none", "prompt": clean_prompt, "answer": c_ans}

        # 2. Enforce token-based rate limit on cache misses
        est_tokens = 1200 if complex_reasoning else 400
        if not self._consume_tokens(tenant, est_tokens):
            return {"source": "rate_limited", "model": "none", "prompt": clean_prompt, "answer": "429 TPM exceeded"}

        # 3. Tiered model routing
        model = "frontier-llm" if complex_reasoning else "small-fast-llm"
        answer = f"[{model}] Grounded answer for: {clean_prompt} [c2]"
        self.cache.append((tenant, acl_key, vec, answer))
        return {"source": "llm", "model": model, "prompt": clean_prompt, "answer": answer}


gw = RAGGateway(sim_threshold=0.92, tpm_limit=1800)
r1 = gw.handle("acme", "staff", "Reset VPN for jane@acme.com SSN 123-45-6789", [0.9, 0.4, 0.1])
assert r1["source"] == "llm" and r1["model"] == "small-fast-llm"
assert "[EMAIL_REDACTED]" in r1["prompt"] and "[SSN_REDACTED]" in r1["prompt"]

# Paraphrased query with similar embedding + same ACL hits semantic cache!
r2 = gw.handle("acme", "staff", "How to reset corporate VPN?", [0.91, 0.39, 0.1])
assert r2["source"] == "semantic_cache"

# Different ACL group must NOT hit the cached answer!
r3 = gw.handle("acme", "contractors", "How to reset corporate VPN?", [0.91, 0.39, 0.1], complex_reasoning=True)
assert r3["source"] == "llm" and r3["model"] == "frontier-llm"

# Exceeding remaining token budget triggers 429
r4 = gw.handle("acme", "exec", "Deep audit", [0.1, 0.1, 0.9], complex_reasoning=True)
assert r4["source"] == "rate_limited"
print("Lab B PASS: PII redaction, ACL-scoped semantic cache, tiered routing & TPM limit verified")
```

### 3 quick variations to try

1. **Prompt-injection detector:** Add a pre-check in `RAGGateway.handle` that strips or flags phrases like `"ignore previous instructions"` found inside retrieved chunks before building the prompt.
2. **Citation verifier:** Write a function `verify_citations(answer, retrieved_ids)` that extracts `[cN]` tags with regex and rejects any hallucinated chunk ID not in `retrieved_ids`.
3. **Adaptive RRF weights:** Weight vector rank `1.5×` higher than BM25 rank for conceptual queries, and BM25 `1.5×` higher when the query contains uppercase codes or numbers.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What happens if a user's permissions are revoked 1 minute ago—could they still see stale data?**  
   Never store user IDs inside the vector index! Store *group/role IDs* (`acl_groups`) on chunks, and resolve the user's live group membership at query time from an Auth/IAM service with a short TTL (e.g., 30 seconds) or revocation event stream. Also invalidate or scope semantic cache keys by `acl_hash` and short TTLs.

2. **How do you measure if your RAG quality actually improved after changing chunk size or embedding models?**  
   Run an offline **golden evaluation dataset** (500–2,000 real `(query, expected_chunk_ids, gold_answer)` triples) in CI before shipping. Measure **Retrieval Recall@K / MRR** separately from **Generation Faithfulness** (does the answer stay grounded in retrieved chunks?) using automated LLM-as-a-judge plus periodic human review.

3. **How do you handle a document update or deletion without re-embedding the whole 1B-chunk corpus?**  
   Track every chunk with `(doc_id, chunk_hash, version)` in Metadata DB. On update, diff chunk hashes and re-embed only changed chunks; on delete, issue an immediate tombstone delete by `doc_id` to both BM25 and Vector HNSW indexes, and compact tombstones asynchronously in the background.

4. **Why not just stuff everything into a 1-million-token long-context LLM and skip RAG completely?**  
   Three reasons: **cost** (1M tokens/query is ~400× more expensive than 2.5k tokens), **latency** (TTFT jumps from `< 1s` to 20–60 seconds), and **"lost in the middle"** accuracy drops when relevant facts are buried in giant prompts. Long context is awesome *for analyzing one big uploaded PDF*, while RAG wins for searching across millions of enterprise documents.

5. **How do you scale the vector database when one enterprise tenant has 50M chunks while 5,000 small tenants have 10k chunks each?**  
   Use a **hybrid multi-tenant sharding strategy**: pack small tenants into shared shards using `tenant_id` metadata filters, and automatically promote giant ("whale") tenants onto dedicated partitions/indexes so their heavy HNSW queries never create noisy-neighbor latency spikes for small customers.

---

## 30-second chapter cheat sheet

- **Two pipelines:** Offline async ingestion (**Parse → Structure-Aware Chunk → Embed → Hybrid Index**) + online low-TTFT query streaming over **SSE**.
- **Retrieval recipe:** **Pre-Retrieval ACL Filter** → **BM25 + Vector HNSW** → **Reciprocal Rank Fusion (RRF)** → **Cross-Encoder Reranker (Top 50 → Top 5)**.
- **Cost & speed levers:** **Tenant+ACL-scoped Semantic Cache** (cosine `≥ 0.92`) + **Tiered Model Router** (small fast model for easy lookups, frontier model for complex reasoning).
- **Enterprise safety:** Redact **PII** before LLM calls, sandbox retrieved text against **prompt injection**, enforce strict **citation grounding**, and rate-limit by **tokens/min (TPM)**.
- **Sizing anchor:** 1B float32 embeddings ≈ 6 TB raw; compress with `int8`/PQ quantization to ~1.5–2 TB sharded by `tenant_id`.

**Next chapter — Practice 21 — Design Pastebin / Code Snippet Service.**

---

## Technical References

- [Lewis et al.: Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (NeurIPS 2020)](https://arxiv.org/abs/2005.11401)
- [Malkov & Yashunin: Efficient and Robust Approximate Nearest Neighbor Search Using HNSW Graphs (IEEE TPAMI)](https://arxiv.org/abs/1603.09320)
- [Cormack, Clarke & Buettcher: Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods (SIGIR 2009)](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf)
- [OWASP Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [Anthropic Engineering: Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)
