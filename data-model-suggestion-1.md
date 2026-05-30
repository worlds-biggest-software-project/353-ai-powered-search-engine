# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: AI-Powered Search Engine · Created: 2026-05-25

## Philosophy

Every domain concept — organisation, collection, document, chunk, query, result, answer, connector, access policy, evaluation — gets its own table with explicit foreign keys. This design enforces referential integrity: a query result must reference a valid chunk, a connector must belong to a valid collection, and access policies must reference existing documents.

Search engines are fundamentally about measurability: relevance scoring, NDCG@k, recall@k, answer faithfulness, query-to-answer latency. A normalised schema makes every metric independently queryable without JSONB unpacking, enabling the query analytics dashboard that surfaces zero-result queries, low-confidence answers, and relevance degradation over time. Each query result is its own row with BM25 score, vector score, fused score, and reranked score — enabling fine-grained ranking analysis impossible with embedded JSON arrays.

The trade-off is join complexity for the hot path: assembling a full query response (retrieval results + reranked order + RAG answer with citations) touches `queries`, `query_results`, and `answers`. For high-throughput search APIs, read replicas or materialised views may be needed.

**Best for:** Teams building a production search platform where query analytics, A/B ranking experiments, and fine-grained relevance tuning are critical — especially when serving as the search backend for a SaaS product where per-query metrics drive business decisions.

**Trade-offs:**
- Pro: Fine-grained query analytics — every retrieval result is independently queryable
- Pro: Ranking experiments can compare BM25, vector, fused, and reranked scores per result
- Pro: Access policies as first-class entities enable SQL-level permission filtering
- Pro: Evaluation runs with per-query metrics support BEIR/MTEB-style benchmarking
- Con: 16 tables — join-heavy query response assembly
- Con: High-volume query logging (millions/day) requires partitioning on queries and results
- Con: Schema changes for new ranking signals require ALTER TABLE

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| BM25 (Robertson & Walker, 1994) | `query_results.bm25_score` stores per-result BM25 scores |
| HNSW (Malkov & Yashunin, 2020) | `collections.vector_index_type` tracks HNSW configuration |
| RRF (Cormack et al., 2009) | `query_results.fused_score` stores RRF-merged rank scores |
| SPLADE++ | `collections.sparse_model` tracks SPLADE++ or BM25-as-sparse configuration |
| OpenAPI 3.1 | REST API documented in OpenAPI; SDK auto-generation from spec |
| JSON Schema 2020-12 | Document metadata schemas validated against JSON Schema |
| gRPC / Protocol Buffers | `collections.grpc_enabled` for high-performance query interface |
| OAuth 2.1 (RFC 9700) | `api_keys` with PKCE-compliant scoped permissions |
| MCP (2025-11-25) | `collections.mcp_enabled` exposes search as AI agent tool |
| RAGAS | `evaluations` store faithfulness, context_relevance, answer_relevance scores |
| BEIR / MTEB | `evaluations` store NDCG@10, recall@k aligned with benchmark methodology |
| Schema.org | `documents.schema_type` maps to Schema.org types for semantic enrichment |
| GDPR | `access_policies` enforce data-level permissions; audit_log tracks access |
| OWASP API Security Top 10 | Rate limiting in `api_keys.rate_limit_rpm`; BOLA prevention via org_id scoping |
| CloudEvents 1.0 | `audit_log` conforms to CloudEvents spec |

---

## Organisation & Access Management

```sql
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    settings_json   JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    email           TEXT NOT NULL,
    display_name    TEXT NOT NULL,
    role            TEXT NOT NULL CHECK (role IN (
                        'admin','engineer','analyst','viewer'
                    )),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, email)
);
CREATE INDEX idx_users_org ON users (org_id);

CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    user_id         UUID REFERENCES users(id),
    key_hash        TEXT NOT NULL UNIQUE,
    key_prefix      TEXT NOT NULL,
    label           TEXT NOT NULL,
    scopes          TEXT[] NOT NULL DEFAULT '{}',
    collection_ids  UUID[],
    rate_limit_rpm  INTEGER NOT NULL DEFAULT 60,
    expires_at      TIMESTAMPTZ,
    last_used_at    TIMESTAMPTZ,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_api_keys_org ON api_keys (org_id);
```

---

## Collections & Configuration

```sql
CREATE TABLE collections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    description     TEXT,
    embedding_model TEXT NOT NULL,
    -- e.g. 'text-embedding-3-large', 'gemini-embedding-2', 'bge-m3'
    embedding_dimensions INTEGER NOT NULL,
    sparse_model    TEXT,
    -- e.g. 'splade-pp-en-v2', 'bm25_sparse'
    rerank_model    TEXT,
    -- e.g. 'cohere-rerank-4', 'cross-encoder/ms-marco-MiniLM-L-12-v2'
    llm_model       TEXT,
    -- for RAG answer synthesis, e.g. 'claude-sonnet-4-6', 'gpt-4.1'
    vector_index_type TEXT NOT NULL CHECK (vector_index_type IN (
                        'hnsw','ivf','flat','hnsw_pq','hnsw_sq'
                    )) DEFAULT 'hnsw',
    hnsw_m          INTEGER NOT NULL DEFAULT 16,
    hnsw_ef_construction INTEGER NOT NULL DEFAULT 200,
    chunking_strategy TEXT NOT NULL CHECK (chunking_strategy IN (
                        'recursive_character','sentence','semantic',
                        'paragraph','fixed_token','custom'
                    )) DEFAULT 'recursive_character',
    chunk_size      INTEGER NOT NULL DEFAULT 512,
    chunk_overlap   INTEGER NOT NULL DEFAULT 50,
    rrf_k           INTEGER NOT NULL DEFAULT 60,
    fusion_weights  JSONB NOT NULL DEFAULT '{"bm25": 0.5, "dense": 0.5}',
    grpc_enabled    BOOLEAN NOT NULL DEFAULT FALSE,
    mcp_enabled     BOOLEAN NOT NULL DEFAULT FALSE,
    document_count  INTEGER NOT NULL DEFAULT 0,
    chunk_count     BIGINT NOT NULL DEFAULT 0,
    is_archived     BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, slug)
);
CREATE INDEX idx_collections_org ON collections (org_id);

CREATE TABLE connectors (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    collection_id   UUID NOT NULL REFERENCES collections(id),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            TEXT NOT NULL,
    connector_type  TEXT NOT NULL CHECK (connector_type IN (
                        'confluence','notion','google_drive','sharepoint',
                        's3','gcs','database','webhook','api','file_upload'
                    )),
    config_json     JSONB NOT NULL DEFAULT '{}',
    -- e.g. {"base_url": "...", "space_key": "ENG", "auth_ref": "vault://..."}
    sync_schedule   TEXT,
    -- cron expression, e.g. "0 */6 * * *"
    last_sync_at    TIMESTAMPTZ,
    status          TEXT NOT NULL CHECK (status IN (
                        'active','paused','error','configuring'
                    )) DEFAULT 'configuring',
    error_message   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_connectors_collection ON connectors (collection_id);

CREATE TABLE access_policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    collection_id   UUID NOT NULL REFERENCES collections(id),
    name            TEXT NOT NULL,
    policy_type     TEXT NOT NULL CHECK (policy_type IN (
                        'user','group','role','api_key','public'
                    )),
    principal_ref   TEXT NOT NULL,
    -- user_id, group_name, role_name, api_key_id, or '*'
    filter_expression JSONB NOT NULL,
    -- e.g. {"metadata.department": "engineering"} or {"tags": {"$in": ["public"]}}
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_policies_collection ON access_policies (collection_id);
```

---

## Documents & Chunks

```sql
CREATE TABLE documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    collection_id   UUID NOT NULL REFERENCES collections(id),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    connector_id    UUID REFERENCES connectors(id),
    external_id     TEXT,
    title           TEXT,
    source_url      TEXT,
    content_type    TEXT NOT NULL DEFAULT 'text/plain',
    storage_path    TEXT NOT NULL,
    file_size_bytes BIGINT,
    language        TEXT,
    schema_type     TEXT,
    -- Schema.org type, e.g. 'Article', 'Product', 'FAQ'
    metadata        JSONB NOT NULL DEFAULT '{}',
    tags            TEXT[] NOT NULL DEFAULT '{}',
    chunk_count     INTEGER NOT NULL DEFAULT 0,
    acl_groups      TEXT[] NOT NULL DEFAULT '{}',
    status          TEXT NOT NULL CHECK (status IN (
                        'pending','indexing','indexed','failed','deleted'
                    )) DEFAULT 'pending',
    indexed_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_documents_collection ON documents (collection_id);
CREATE INDEX idx_documents_connector ON documents (connector_id) WHERE connector_id IS NOT NULL;
CREATE INDEX idx_documents_status ON documents (status);
CREATE INDEX idx_documents_external ON documents (external_id) WHERE external_id IS NOT NULL;
CREATE INDEX idx_documents_tags ON documents USING GIN (tags);
CREATE INDEX idx_documents_acl ON documents USING GIN (acl_groups);
CREATE INDEX idx_documents_metadata ON documents USING GIN (metadata);

CREATE TABLE chunks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id     UUID NOT NULL REFERENCES documents(id),
    collection_id   UUID NOT NULL REFERENCES collections(id),
    chunk_index     INTEGER NOT NULL,
    content         TEXT NOT NULL,
    token_count     INTEGER NOT NULL,
    page_number     INTEGER,
    section_title   TEXT,
    start_char      INTEGER,
    end_char        INTEGER,
    dense_vector_ref TEXT,
    sparse_vector_ref TEXT,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (document_id, chunk_index)
);
CREATE INDEX idx_chunks_document ON chunks (document_id);
CREATE INDEX idx_chunks_collection ON chunks (collection_id);
```

---

## Query Pipeline

```sql
CREATE TABLE queries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    collection_id   UUID NOT NULL REFERENCES collections(id),
    api_key_id      UUID REFERENCES api_keys(id),
    query_text      TEXT NOT NULL,
    query_type      TEXT NOT NULL CHECK (query_type IN (
                        'hybrid','keyword','semantic','sparse','rag'
                    )) DEFAULT 'hybrid',
    filters         JSONB,
    top_k           INTEGER NOT NULL DEFAULT 10,
    rerank_top_n    INTEGER,
    include_answer  BOOLEAN NOT NULL DEFAULT FALSE,
    result_count    INTEGER NOT NULL DEFAULT 0,
    has_results     BOOLEAN NOT NULL DEFAULT TRUE,
    retrieval_ms    REAL,
    rerank_ms       REAL,
    answer_ms       REAL,
    total_ms        REAL,
    user_feedback   TEXT CHECK (user_feedback IN (
                        'helpful','not_helpful','partially_helpful'
                    )),
    session_id      UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_queries_org ON queries (org_id);
CREATE INDEX idx_queries_collection ON queries (collection_id);
CREATE INDEX idx_queries_no_results ON queries (collection_id)
    WHERE has_results = FALSE;
CREATE INDEX idx_queries_session ON queries (session_id)
    WHERE session_id IS NOT NULL;

CREATE TABLE query_results (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    query_id        UUID NOT NULL REFERENCES queries(id),
    chunk_id        UUID NOT NULL REFERENCES chunks(id),
    document_id     UUID NOT NULL REFERENCES documents(id),
    rank_position   INTEGER NOT NULL,
    bm25_score      REAL,
    dense_score     REAL,
    sparse_score    REAL,
    fused_score     REAL NOT NULL,
    reranked_score  REAL,
    final_rank      INTEGER NOT NULL,
    was_cited       BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_results_query ON query_results (query_id);
CREATE INDEX idx_results_chunk ON query_results (chunk_id);
CREATE INDEX idx_results_document ON query_results (document_id);

CREATE TABLE answers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    query_id        UUID NOT NULL REFERENCES queries(id),
    answer_text     TEXT NOT NULL,
    llm_model       TEXT NOT NULL,
    citations       JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "chunk_id": "uuid", "document_id": "uuid",
    --   "document_title": "...", "source_url": "...",
    --   "cited_text": "...", "start_char": 0, "end_char": 150
    -- }]
    faithfulness_score REAL,
    context_relevance  REAL,
    answer_relevance   REAL,
    input_tokens    INTEGER,
    output_tokens   INTEGER,
    generation_ms   REAL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_answers_query ON answers (query_id);
```

---

## Evaluation & Operations

```sql
CREATE TABLE evaluations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    collection_id   UUID NOT NULL REFERENCES collections(id),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            TEXT NOT NULL,
    benchmark       TEXT NOT NULL CHECK (benchmark IN (
                        'custom','beir','mteb','ragas','trec'
                    )),
    query_count     INTEGER NOT NULL,
    ndcg_at_10      REAL,
    recall_at_5     REAL,
    recall_at_10    REAL,
    mrr             REAL,
    avg_faithfulness REAL,
    avg_context_relevance REAL,
    avg_answer_relevance REAL,
    config_snapshot JSONB NOT NULL,
    -- snapshot of collection config at evaluation time
    results_json    JSONB NOT NULL DEFAULT '{}',
    status          TEXT NOT NULL CHECK (status IN (
                        'running','completed','failed'
                    )) DEFAULT 'running',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);
CREATE INDEX idx_evaluations_collection ON evaluations (collection_id);

CREATE TABLE cost_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    collection_id   UUID REFERENCES collections(id),
    usage_type      TEXT NOT NULL CHECK (usage_type IN (
                        'embedding','reranking','answer_generation',
                        'indexing','query','storage'
                    )),
    quantity        INTEGER NOT NULL,
    unit            TEXT NOT NULL CHECK (unit IN (
                        'tokens','queries','documents','bytes','chunks'
                    )),
    cost_cents      BIGINT NOT NULL DEFAULT 0,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_cost_records_org ON cost_records (org_id, period_start);

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    actor_id        UUID REFERENCES users(id),
    actor_type      TEXT NOT NULL CHECK (actor_type IN (
                        'user','system','api_key','ai','connector'
                    )),
    action          TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    entity_id       UUID NOT NULL,
    changes_json    JSONB,
    ce_source       TEXT NOT NULL,
    ce_type         TEXT NOT NULL,
    ce_specversion  TEXT NOT NULL DEFAULT '1.0',
    ce_time         TIMESTAMPTZ NOT NULL DEFAULT now(),
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_org ON audit_log (org_id, created_at);
CREATE INDEX idx_audit_entity ON audit_log (entity_type, entity_id);
CREATE INDEX idx_audit_actor ON audit_log (actor_id);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation & Access | 3 | organisations, users, api_keys |
| Collections & Config | 3 | collections, connectors, access_policies |
| Documents & Chunks | 2 | documents, chunks |
| Query Pipeline | 3 | queries (partitioned), query_results, answers |
| Evaluation & Ops | 3 | evaluations, cost_records, audit_log (partitioned) |
| **Total** | **14** | |

---

## Key Design Decisions

1. **`query_results` as a separate table with per-signal scores** — each retrieval result stores `bm25_score`, `dense_score`, `sparse_score`, `fused_score`, and `reranked_score` independently, enabling ranking analysis (which signal contributed most to relevance?) and A/B experiments (what happens if we change RRF k?).

2. **`answers` as a separate table from `queries`** — RAG answer synthesis is optional (not all queries request an answer); separating answers with their own RAGAS metrics (faithfulness, context_relevance, answer_relevance) enables answer quality analytics independent of retrieval analytics.

3. **`queries` partitioned by `created_at`** — high-volume search APIs generate millions of queries per day; range partitioning enables efficient time-range analytics and partition pruning for the query analytics dashboard.

4. **`access_policies` as first-class entities** — document-level permission filtering at query time is a differentiating feature; storing policies with filter expressions enables SQL-level enforcement and auditing of who can see which documents.

5. **`connectors` with sync schedule** — the connector framework for ingesting from wikis, databases, and cloud storage requires persistent configuration and sync state tracking; separating connectors from collections enables multiple connectors per collection.

6. **`collections.fusion_weights`** — configurable BM25/dense/sparse fusion weights enable per-collection tuning without code changes; stored as JSONB to support future addition of new retrieval signals.

7. **`documents.acl_groups` as TEXT array** — access-control-aware retrieval filters documents by ACL group membership at query time; GIN index on the array enables efficient containment queries.

8. **`evaluations.config_snapshot`** — each evaluation captures the full collection configuration (embedding model, chunking strategy, fusion weights) at evaluation time, enabling comparison of metrics across configuration changes.

9. **`query_results.was_cited`** — tracks whether a retrieved chunk was actually cited in the RAG answer, enabling citation coverage analysis: "what percentage of retrieved chunks are actually used?"

10. **14 tables (not 16)** — this domain naturally groups into fewer entities than inspection or document processing platforms; forcing 16 would mean splitting entities that belong together.
