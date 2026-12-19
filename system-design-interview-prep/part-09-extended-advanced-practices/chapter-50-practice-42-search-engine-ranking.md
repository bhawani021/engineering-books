# Chapter 50 — Practice 42 — Design a Search Engine & Page Ranking System (Google Search)

*System Design Interview Preparation: From Zero to Offer · Part 9 — Extended Advanced Practice Projects (Level 3)*  
**Bhawani Shanker**

> **Where we are:** Step 50 of 60 · Practice 42 of 50 (Level 3 — Advanced) · Previously: Distributed Message Broker & Event Streaming Platform (Kafka) · Now: Search Engine & Page Ranking System (Google Search) · Next: Multi-Tenant SaaS Billing & Usage Metering Engine  
> **One-sentence big idea:** Build an offline **document-partitioned inverted index** enriched with **PageRank** authority scores, then answer sub-200 ms queries via **scatter-gather top-K heap merging**, **BM25 + PageRank blending**, query caching, and dynamic snippets.

---

## Step 1 (R): Clarifying Requirements

You already designed the Web Crawler in Practice 9. Here, assume billions of crawled HTML pages sit in object storage—your job is to **index, rank, and search them in under 200 ms**.

**Functional requirements:**
- **Offline indexing pipeline:** Parse crawled HTML, extract text, titles, and outgoing links, normalize/stem words, and build a searchable index.
- **Keyword & multi-word search:** Given a query like `"distributed consensus raft"`, return the top 10 most relevant, authoritative web pages.
- **Authority + text ranking:** Combine text relevance (**BM25 / TF-IDF**) with link-graph authority (**PageRank**) so spammy keyword-stuffed pages never beat trusted sources.
- **Spell correction ("Did you mean?"):** Catch common typos (`"kuberntes" → "kubernetes"`) automatically.
- **Dynamic snippets:** Generate a 2-line preview highlighting *where* the query terms appear on each winning page.

**Non-functional requirements:**
- **Ultra-low search latency:** `< 200 ms` p99 end-to-end across 10 billion pages.
- **Global scale:** Handle **100,000 queries/sec** (peak **200,000 QPS**).
- **Freshness tiers:** Breaking news indexed within minutes; full web graph & PageRank refreshed daily/weekly.
- **High availability & tail-latency safety:** A single slow index shard must never stall a user's search.

**Out of scope:** Crawler politeness/URL frontier (Practice 9), personalized ad auctions, image/video search, and LLM AI Overviews.

---

## Step 2 (E): Back-of-the-Envelope Math

Scale math immediately shows why we need sharded inverted indexes and aggressive compression:

- **Web corpus:** **10 billion** indexed pages × 10 KB clean extracted text = **100 TB** raw text (~35 TB compressed).
- **Inverted index size:** Assume ~500 unique words/page → **5 trillion `(term, doc_id)` postings**. Using **delta-encoding + Variable-Byte (VarInt)** compression (~4 bytes/posting with positions), the inverted index is **~20 TB**.
- **Document store (for snippets/titles):** 10B pages × 5 KB compressed = **~50 TB** on NVMe/SSD.
- **Index sharding:** To serve queries from RAM/fast NVMe at ~50 GB per shard, split the 20 TB inverted index into **~400–500 shards** (each replicated 3× across availability zones for throughput and fault tolerance).
- **Query load & caching:** **100,000 QPS** global traffic. The top 1% of queries (`"weather"`, `"gmail"`, `"nfl"`) generate **~35% of all searches**—a Redis Query Cache cuts backend index load down to ~65,000 QPS.

**Math takeaway:** Scanning 100 TB of text per query is impossible. A **20 TB compressed, document-partitioned inverted index** across ~500 RAM-backed shards turns a web-scale scan into a **< 50 ms parallel lookup**.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core REST & Internal gRPC APIs

| Protocol & Endpoint | Request / Params | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `GET /v1/search` | `?q=raft+consensus&page=1&size=10` | `200 { corrected_q, total_est, results[{title, url, snippet, score}] }` | Public user-facing web search endpoint |
| `POST /v1/internal/index/batch` | `{ docs[{ doc_id, url, title, body, outlinks[] }] }` | `202 { batch_id, accepted_count }` | Ingest crawled pages into indexing pipeline |
| `gRPC IndexShard.SearchTopK` | `{ terms[], top_k: 20, deadline_ms: 80 }` | `{ hits[{ doc_id, bm25, pagerank, positions[] }] }` | Scatter-gather RPC sent to each index shard |
| `gRPC DocStore.GetSnippets` | `{ doc_ids[], terms[] }` | `{ snippets[{ doc_id, title, url, highlighted_text }] }` | Fetch title & build snippets for final top 10 only |

### High-Level Architecture

```mermaid
flowchart TB
    subgraph Offline["Offline Indexing & PageRank Pipeline"]
        RAW[("Crawled HTML Lake (S3)")] --> PARSE["Parser, Tokenizer & Stemmer"]
        PARSE -->|"Anchor & Link Graph"| PR["PageRank Graph Job (Spark / Pregel)"]
        PARSE -->|"Token Streams"| IDX["Distributed Index Builder (MapReduce)"]
        PR -->|"Static Authority Scores"| IDX
        IDX -->|"Atomic Segment Swap"| SHARDS[("Document-Partitioned Index Shards (1..N, 3x Replicas)")]
        PARSE --> DOCS[("Compressed Document Store (Bigtable / NVMe)")]
    end

    subgraph Online["Online Query Serving (< 200 ms)"]
        U["User Browser"] --> QFE["Query Frontend & Spell Corrector"]
        QFE --> QC[("Redis Query Result Cache")]
        QFE -->|"Cache Miss"| AGG["Scatter-Gather Query Aggregator"]
        AGG -->|"Parallel SearchTopK"| SHARDS
        AGG -->|"Top-10 doc_ids Only"| DOCS
        DOCS --> SNIP["Dynamic Snippet Generator"]
        SNIP --> AGG
    end
```

**Offline path:** Crawled pages are stripped of HTML tags, tokenized, lowercased, and stemmed (`"running" → "run"`). One batch job builds the **sharded inverted index**; a parallel graph job computes **PageRank** from the link graph and attaches each page's static authority score directly into the index. **Online path:** `Query Frontend` normalizes the query, fixes typos, and checks Redis. On a miss, `Query Aggregator` scatters the query to all `N` shards in parallel, merges each shard's local top-20 via a **min-heap**, fetches document text *only* for the winning top 10, generates highlighted snippets, caches the page, and responds.

### UML Design

#### Search & Ranking Engine Class Diagram

```mermaid
classDiagram
    class IndexingPipeline {
        -Tokenizer tokenizer
        -Stemmer stemmer
        +processDocument(rawHtml) ParsedDoc
        +buildShardSegments(docs, pageRanks) IndexSegment
    }
    class PageRankCalculator {
        +float dampingFactor
        +int maxIterations
        +compute(linkGraph) Map~long, float~
    }
    class InvertedIndexShard {
        +int shardId
        -Map~String, PostingList~ lexicon
        -Map~long, DocMetadata~ docMeta
        +searchTopK(terms, k) List~ScoredDoc~
    }
    class QueryAggregator {
        -RedisClient queryCache
        -SpellCorrector spellChecker
        -List~InvertedIndexShard~ shards
        -SnippetGenerator snippetGen
        +executeSearch(rawQuery, page) SearchResponse
    }
    class SpellCorrector {
        -Map~String, int~ termFreqs
        +correct(rawQuery) String
    }
    class SnippetGenerator {
        +buildSnippet(docText, queryTerms, windowSize) String
    }
    IndexingPipeline --> InvertedIndexShard : publishes immutable segments
    PageRankCalculator --> IndexingPipeline : supplies static authority
    QueryAggregator --> SpellCorrector : rewrites typos
    QueryAggregator --> InvertedIndexShard : scatters SearchTopK
    QueryAggregator --> SnippetGenerator : highlights final top 10
```

#### Scatter-Gather Query Execution Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant QFE as Query Frontend + SpellCheck
    participant Cache as Redis Query Cache
    participant Agg as Query Aggregator
    participant Shards as Index Shards (1..N)
    participant DocS as DocStore & Snippets

    User->>QFE: GET /v1/search?q=kuberntes+pods
    QFE->>QFE: SpellCheck -> "kubernetes pods"
    QFE->>Cache: GET qcache:hash("kubernetes pods"):p1
    Cache-->>QFE: MISS
    QFE->>Agg: Search("kubernetes pods", k=10)
    par Scatter to all N shards (deadline=80ms)
        Agg->>Shards: SearchTopK(["kubernet", "pod"], k=20)
        Shards-->>Agg: Local Top-20 (doc_id, BM25 + PageRank)
    end
    Agg->>Agg: Merge N*20 hits with Min-Heap -> Global Top-10
    Agg->>DocS: GetSnippets(top10_doc_ids, ["kubernetes", "pods"])
    DocS-->>Agg: Titles, URLs & Highlighted Snippets
    Agg->>Cache: SETEX qcache:... (TTL=300s)
    Agg-->>User: 200 OK (Top 10 results + "Did you mean: kubernetes pods")
```

### Detailed Database & Storage Schema Design

A web search engine relies on **three specialized stores**: a relational/wide-column metadata & link graph store, an **on-disk compressed inverted index**, and a Redis query cache.

#### Search Corpus & Index Entity-Relationship Diagram

```mermaid
erDiagram
    DOCUMENTS ||--o{ PAGE_LINKS : "links from"
    DOCUMENTS ||--o{ POSTINGS_LIST : "indexed in"
    LEXICON_TERMS ||--o{ POSTINGS_LIST : "maps to"
    INDEX_SHARDS ||--o{ DOCUMENTS : "owns partition of"

    INDEX_SHARDS {
        int shard_id PK
        varchar active_generation
        bigint doc_count
        varchar status
    }
    DOCUMENTS {
        bigint doc_id PK
        int shard_id FK
        varchar url_hash UK
        text url
        varchar title
        int token_length
        double pagerank_score
        timestamp crawled_at
    }
    PAGE_LINKS {
        bigint src_doc_id PK
        bigint dst_doc_id PK
        varchar anchor_text
    }
    LEXICON_TERMS {
        varchar term PK
        int doc_frequency
        bigint posting_file_offset
        int posting_byte_len
    }
    POSTINGS_LIST {
        varchar term FK
        bigint doc_id FK
        int term_frequency
        int_array positions
    }
```

#### Metadata & Link Graph Schema (PostgreSQL / Wide-Column Logical DDL)

```sql
CREATE TABLE documents (
    doc_id         BIGINT           PRIMARY KEY,
    shard_id       INTEGER          NOT NULL, -- hash(doc_id) % NUM_SHARDS
    url_hash       CHAR(64)         NOT NULL UNIQUE,
    url            TEXT             NOT NULL,
    title          VARCHAR(512)     NOT NULL,
    token_length   INTEGER          NOT NULL CHECK (token_length > 0),
    pagerank_score DOUBLE PRECISION NOT NULL DEFAULT 0.15,
    compressed_txt BYTEA            NOT NULL, -- Zstd compressed clean text for snippets
    crawled_at     TIMESTAMPTZ      NOT NULL DEFAULT NOW()
);

-- Powers incremental re-indexing of freshly crawled documents per shard
CREATE INDEX idx_documents_shard_crawled
    ON documents (shard_id, crawled_at DESC);

CREATE TABLE page_links (
    src_doc_id  BIGINT       NOT NULL,
    dst_doc_id  BIGINT       NOT NULL,
    anchor_text VARCHAR(256) NULL,
    PRIMARY KEY (src_doc_id, dst_doc_id)
);

-- Powers reverse-link lookup (inbound links to a target page) for PageRank & anchor text
CREATE INDEX idx_page_links_dst
    ON page_links (dst_doc_id, src_doc_id);
```

#### On-Disk Inverted Index Segment Format & Redis Cache Schema

Inside each shard, immutable **Lucene-style segments** store the lexicon in an in-memory **FST (Finite State Transducer)** pointing to delta-encoded postings lists sorted by `doc_id` (or by static PageRank impact for early termination!):

```text
Shard 42 / segment_0017:
  lexicon.fst      : "raft" -> (df=84210, offset=0x14A00, len=182KB)
  postings.doc     : Delta-encoded doc_ids [102, +14(=116), +8(=124)...] + Skip Pointers every 128 docs
  postings.pos     : Term frequencies (tf) & word positions [3, 47, 102] for phrase & snippet matching
  doc_norms.bin    : Fixed-width array [doc_id -> (token_length, pagerank_score)]
```

| Purpose | Redis Key Pattern | Data Type | TTL | Why It Works |
| :--- | :--- | :--- | :--- | :--- |
| **Query Result Cache** | `qcache:{sha256(norm_q)}:p{page}` | `STRING` (JSON top 10) | `5m` | Absorbs ~35% head-query traffic in `< 2 ms` |
| **Spell Corrections** | `spell:fix:{typo_term}` | `STRING` (suggested term) | `24h` | Avoids recomputing edit distance for popular typos |
| **Hot Breaking-News Tier** | `fresh:terms:{term}` | `ZSET` (`doc_id` by timestamp) | `1h` | Lets breaking news appear in seconds before batch rebuild |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Document-Partitioned vs. Term-Partitioned Inverted Index

How should we shard a 20 TB inverted index across 500 machines? There are two classic strategies:
- **Term-Partitioned (Shard by Word):** Shard 1 holds `"apple"`, Shard 2 holds `"consensus"`. **Fatal flaws:** (1) A multi-word query like `"system design"` must ship giant megabyte posting lists across the network to intersect them; (2) Popular words like `"news"` melt one shard; (3) If Shard 2 dies, *every* query containing `"consensus"` completely fails!
- **Document-Partitioned (Shard by `doc_id` — Google's choice):** Each shard holds a full mini-index for `1/500th` of the web. Every shard intersects `"system"` and `"design"` **locally in RAM** with zero cross-shard posting transfers, returns only its tiny top-20 `doc_id`s, balances load evenly, and if 1 shard times out, the other 499 shards still return great results!

### 2. Ranking: BM25 Text Relevance + PageRank Authority

Pure **TF-IDF** fails because a spam page repeating `"best laptop"` 500 times gets a huge score. Modern search blends two orthogonal signals:
- **BM25 (Best Matching 25):** Improves TF-IDF by adding **term-frequency saturation** (`k1 ≈ 1.2`—repeating a word 50 times barely scores higher than 5 times) and **document-length normalization** (`b ≈ 0.75`—preventing giant 50-page documents from beating concise answers).
- **PageRank (Link Authority):** Models a random web surfer who follows links with probability `d = 0.85` and teleports randomly with `1 - d = 0.15`:
  `PR(u) = (1 - d) / N + d * sum(PR(v) / out_degree(v))` for every inbound link `v → u`.
  Computed offline via iterative map-reduce/Pregel until scores converge (typically 20–50 iterations), plus distributing **dangling-node** mass (pages with zero outgoing links) evenly across all pages.
- **Final score:** `score(d, q) = w1 * BM25(d, q) + w2 * log(1 + PR(d)) + w3 * freshness(d)` (and in production, a lightweight Learning-to-Rank model re-ranks the final top 100 candidates).

### 3. Scatter-Gather Top-K Merging & Tail-Latency Defense

When an aggregator fans out to **500 shards**, even if each shard has a 99% chance of replying in `< 40 ms`, the probability that *at least one* of 500 shards is slow is `1 - 0.99^500 = 99.3%`! Beat the **tail at scale** with three techniques:
1. **Skip pointers & WAND (Weak AND):** Skip large chunks of sorted postings lists that cannot beat the current top-K score threshold.
2. **Hedged requests:** If a shard replica hasn't answered in `25 ms`, send a duplicate request to its secondary replica and take whichever finishes first.
3. **Partial-result cutoff:** Enforce a strict `80 ms` scatter deadline—if 497 of 500 shards have replied, merge their top-20 hits using a **size-K min-heap** and return immediately rather than making the user wait 2 seconds!

### 4. Spell Correction, Query Caching & Dynamic Snippets

- **Spell Correction:** Check each query token against a dictionary of high-frequency corpus terms and historical search-log reformulations (users typing `"kuberntes"` and immediately retyping `"kubernetes"`). Rank candidates within **Levenshtein edit distance ≤ 2** by term frequency.
- **Dynamic Snippets:** Never fetch document bodies during shard scoring—only fetch compressed text from `DocStore` for the **final 10 winning `doc_id`s**. Scan stored match positions to pick the densest 160-character window containing the most query terms and wrap matches in `<b>...</b>`.

---

## Easy way to remember this

Think of **500 librarians in one room**, each holding an alphabetical back-of-the-book index for their own 20 million books (**document-partitioned shards**). You shout a question (**scatter**), each librarian checks both *how well a book matches* (**BM25**) and *how many other books cite it* (**PageRank**) to shout back their top 20 picks, and the head librarian picks the global top 10 (**min-heap merge**) and photocopies one highlighted paragraph from each (**dynamic snippet**).

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Sharded Document-Partitioned Inverted Index, BM25 + PageRank & Scatter-Gather Top-K Merge

```python
import heapq
import math
import re
from collections import Counter, defaultdict


def tokenize(text):
    return re.findall(r"[a-z0-9]+", text.lower())


def compute_pagerank(doc_ids, outlinks, damping=0.85, iters=30):
    n = len(doc_ids)
    pr = {d: 1.0 / n for d in doc_ids}
    for _ in range(iters):
        dangling_sum = sum(pr[d] for d in doc_ids if not outlinks.get(d))
        next_pr = {d: (1.0 - damping) / n + damping * (dangling_sum / n) for d in doc_ids}
        for src, targets in outlinks.items():
            if targets:
                share = damping * pr[src] / len(targets)
                for dst in targets:
                    if dst in next_pr:
                        next_pr[dst] += share
        pr = next_pr
    return pr


class DocumentIndexShard:
    def __init__(self, shard_id):
        self.shard_id = shard_id
        self.postings = defaultdict(dict)  # term -> {doc_id: tf}
        self.doc_len = {}
        self.pagerank = {}

    def index_doc(self, doc_id, text, pr_score):
        tokens = tokenize(text)
        self.doc_len[doc_id] = max(1, len(tokens))
        self.pagerank[doc_id] = pr_score
        for term, tf in Counter(tokens).items():
            self.postings[term][doc_id] = tf

    def search_top_k(self, terms, global_n, global_df, avg_dl, k=3, k1=1.2, b=0.75):
        candidates = set()
        for t in terms:
            candidates.update(self.postings.get(t, {}).keys())
        scored = []
        for doc_id in candidates:
            bm25 = 0.0
            dl = self.doc_len[doc_id]
            for t in terms:
                tf = self.postings.get(t, {}).get(doc_id, 0)
                if tf == 0:
                    continue
                df = global_df[t]
                idf = math.log((global_n - df + 0.5) / (df + 0.5) + 1.0)
                bm25 += idf * (tf * (k1 + 1)) / (tf + k1 * (1 - b + b * dl / avg_dl))
            # Blend text relevance (BM25) + link authority (PageRank)
            total_score = bm25 + 3.0 * self.pagerank[doc_id]
            scored.append((round(total_score, 4), doc_id, self.shard_id))
        return heapq.nlargest(k, scored)


docs = {
    1: "raft consensus protocol explained simply for distributed systems",
    2: "raft raft raft spam keyword stuffing raft raft",
    3: "official raft distributed consensus specification and paper",
    4: "cooking pasta recipes with tomato sauce",
    5: "paxos and raft distributed consensus comparison guide",
}
links = {1: [3], 2: [], 4: [3], 5: [3, 1], 3: [5]}  # Everyone cites doc 3!
pr = compute_pagerank(list(docs.keys()), links)

shards = [DocumentIndexShard(i) for i in range(3)]
global_df = Counter()
for doc_id, text in docs.items():
    shards[doc_id % 3].index_doc(doc_id, text, pr[doc_id])
    for t in set(tokenize(text)):
        global_df[t] += 1
avg_dl = sum(len(tokenize(t)) for t in docs.values()) / len(docs)

# Scatter-gather across all 3 shards and merge with Top-K heap
q_terms = tokenize("distributed raft consensus")
merged_heap = []
for shard in shards:
    for hit in shard.search_top_k(q_terms, len(docs), global_df, avg_dl, k=2):
        heapq.heappush(merged_heap, hit)
        if len(merged_heap) > 3:
            heapq.heappop(merged_heap)

top3 = sorted(merged_heap, reverse=True)
assert top3[0][1] == 3  # Authoritative doc 3 beats keyword-stuffed spam doc 2!
assert 2 not in [d for _, d, _ in top3[:2]]
assert abs(sum(pr.values()) - 1.0) < 1e-6
print("Lab A PASS: PageRank sum = 1.0 | Top-3 scatter-gather =", top3)
```

### Lab B: Edit-Distance Spell Corrector, Query Cache & Dynamic Window Snippet Generator

```python
import re


def edit_distance(a, b):
    dp = list(range(len(b) + 1))
    for i, ca in enumerate(a, 1):
        prev, dp[0] = dp[0], i
        for j, cb in enumerate(b, 1):
            cur = dp[j]
            dp[j] = prev if ca == cb else 1 + min(prev, dp[j], dp[j - 1])
            prev = cur
    return dp[-1]


class SpellAndSnippetService:
    def __init__(self, vocab_freq):
        self.vocab_freq = vocab_freq
        self.query_cache = {}

    def correct_query(self, raw_query):
        out = []
        for tok in raw_query.lower().split():
            if tok in self.vocab_freq:
                out.append(tok)
            else:
                cands = [(edit_distance(tok, w), -freq, w)
                         for w, freq in self.vocab_freq.items() if abs(len(w) - len(tok)) <= 2]
                best = min(cands)
                out.append(best[2] if best[0] <= 2 else tok)
        return " ".join(out)

    def build_snippet(self, text, query_terms, window_words=10):
        words = text.split()
        qset = set(query_terms)
        best_start, best_hits = 0, -1
        for i in range(max(1, len(words) - window_words + 1)):
            chunk = words[i:i + window_words]
            hits = sum(1 for w in chunk if re.sub(r"\W+", "", w.lower()) in qset)
            if hits > best_hits:
                best_hits, best_start = hits, i
        snippet_words = []
        for w in words[best_start:best_start + window_words]:
            clean = re.sub(r"\W+", "", w.lower())
            snippet_words.append(f"<b>{w}</b>" if clean in qset else w)
        return "..." + " ".join(snippet_words) + "..."

    def search_cached(self, raw_query, doc_text):
        corrected = self.correct_query(raw_query)
        if corrected in self.query_cache:
            return corrected, self.query_cache[corrected], True
        snippet = self.build_snippet(doc_text, corrected.split())
        self.query_cache[corrected] = snippet
        return corrected, snippet, False


svc = SpellAndSnippetService({"kubernetes": 9000, "pods": 7000, "cluster": 5000, "kafka": 6000})
article = (
    "In modern cloud computing teams deploy stateless apps at scale. "
    "Using Kubernetes pods inside a multi-zone cluster keeps services resilient and fast."
)
q1, snip1, hit1 = svc.search_cached("kuberntes podz", article)
q2, snip2, hit2 = svc.search_cached("kubernetes pods", article)
assert q1 == "kubernetes pods" and not hit1
assert "<b>Kubernetes</b>" in snip1 and "<b>pods</b>" in snip1
assert hit2 is True and snip2 == snip1
print("Lab B PASS: Corrected =", q1, "| Cache hit on 2nd =", hit2, "| Snippet =", snip1)
```

### 3 quick variations to try

1. **Multi-word phrase search (`"raft consensus"`):** Store word positions `[pos1, pos2]` in `postings` and require `pos("consensus") == pos("raft") + 1` for exact phrase queries.
2. **Tiered Index (Hot vs. Cold):** Split each shard into a small high-PageRank **Tier-1 RAM index** (top 10% of pages) and a **Tier-2 SSD index**—only query Tier-2 if Tier-1 returns fewer than `K` high-confidence matches!
3. **Personalization & freshness boost:** Add a `published_age_hours` decay term so breaking news queries (`"earthquake today"`) boost 10-minute-old articles above 5-year-old Wikipedia pages.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **How do you handle a breaking news story that needs to be searchable in 30 seconds if the full index rebuild takes hours?**  
   Run a **Lambda / Dual-Tier Index**: keep a huge immutable **Main Index** rebuilt hourly/daily, plus a tiny in-memory **Real-Time Freshness Index** fed straight from a Kafka stream of newly crawled news/blog URLs. The Query Aggregator queries both tiers in parallel and merges results, giving sub-minute freshness without mutating giant index segments.

2. **How do you stop search spam (link farms creating 100,000 fake websites pointing to one scam page)?**  
   Use **TrustRank** (seed PageRank teleportation mass primarily on human-vetted high-trust domains like `.edu`/major news rather than uniformly), apply **spam-graph classifiers** that detect dense reciprocal link rings, and cap how much PageRank any single domain can pass to another domain.

3. **Why not just load the entire inverted index into one giant Elasticsearch cluster without custom sharding tricks?**  
   At 10 billion pages (20 TB index, 100K QPS), default search clusters hit severe tail latency and GC pauses. Custom web-scale engines partition into **Tier-1 (hot/high-PageRank) vs. Tier-2 (long-tail)** shards, pre-sort postings by static PageRank for **early termination**, and aggressively hedge slow shard RPCs.

4. **How do you update a single document in an immutable inverted index (like deleting a removed page)?**  
   Never rewrite a 50 GB posting file in place! Maintain a tiny in-memory **tombstone bitset** (`deleted_doc_ids`) per shard to filter deleted documents out during scoring in `O(1)`, and physically purge them during background **segment merges** (just like LSM compaction).

5. **What happens when a user searches a super-common stopword phrase like `"to be or not to be"`?**  
   If you blindly strip stopwords (`"to"`, `"be"`, `"or"`), the query becomes empty! Modern engines **do index stopwords** using heavily compressed bitmaps and **bigram/phrase indexes** (`"to_be"`) so famous quotes and titles like `"The Who"` stay fast and accurate.

---

## 30-second chapter cheat sheet

- **Core data structure:** **Compressed Inverted Index** (`term → delta-encoded sorted doc_ids + tf + positions`) stored in immutable segments with skip pointers.
- **Sharding winner:** **Document-Partitioned Shards** (shard by `doc_id`)—local multi-term intersection, zero hot-word bottlenecks, and graceful degradation if a shard stalls.
- **Ranking formula:** Blend **BM25** (saturated term frequency + length normalization) with offline **PageRank** (link-graph authority) so spam never beats trusted pages.
- **Sub-200 ms serving:** **Redis Query Cache** (absorbs ~35% head queries) + **Scatter-Gather Top-K min-heap merge** with **hedged requests / 80 ms cutoffs** + **Top-10-only dynamic snippets**.

**Next chapter — Practice 43 — Design a Multi-Tenant SaaS Billing & Usage Metering Engine.**

---

## Technical References

- [Sergey Brin & Lawrence Page: The Anatomy of a Large-Scale Hypertextual Web Search Engine](http://infolab.stanford.edu/~backrub/google.html)
- [Stanford NLP Group: Introduction to Information Retrieval (Inverted Indexes, BM25, PageRank)](https://nlp.stanford.edu/IR-book/)
- [Stephen Robertson & Hugo Zaragoza: The Probabilistic Relevance Framework: BM25 and Beyond](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf)
- [Jeffrey Dean & Luiz André Barroso: The Tail at Scale (Communications of the ACM)](https://research.google/pubs/the-tail-at-scale/)
- [Apache Lucene Documentation: Index File Formats & Postings Compression](https://lucene.apache.org/core/9_10_0/core/org/apache/lucene/codecs/lucene99/package-summary.html)
