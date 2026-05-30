# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: AI-Powered Search Engine · Created: 2026-05-25

## Philosophy

Core operational entities — organisations, collections, documents, queries — are relational tables with indexed columns for access control, status filtering, and time-range analytics. Variable-structure data — retrieval results, reranking scores, RAG answers with citations, connector configs, access policies, evaluation metrics — lives in JSONB columns with GIN indexes.

Search engines have a dominant access pattern: "execute query → return ranked results with optional answer." This is a single-request, single-response flow. Embedding all retrieval results, reranking scores, and the RAG answer in a single `queries` row means the API response is a one-row read — no joins across query_results and answers tables. For a search API serving thousands of queries per second, this latency reduction is significant.

The trade-off is that per-result ranking analysis (comparing BM25 vs. vector scores across all queries) requires JSONB path traversal rather than simple column aggregation. For teams that prioritise API response speed over deep ranking analytics, this is the right trade-off.

**Best for:** Teams building a developer-facing search API where sub-millisecond response assembly, minimal schema migrations, and rapid iteration on ranking signals are priorities.

**Trade-offs:**
- Pro: 6 tables — simple schema, fast to deploy
- Pro: Single-row query reads for API response assembly
- Pro: New ranking signals and citation formats require no schema migration
- Pro: Connector configs and access policies absorb variation without extra tables
- Con: Per-result ranking analysis requires JSONB path queries
- Con: Large result sets embedded in queries can produce oversized rows
- Con: No FK enforcement on result chunk references
- Con: Access policy enforcement must be application-layer, not SQL-level

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| BM25 | `queries.results_json` entries include `bm25_score` per result |
| HNSW | `collections.index_config_json` stores HNSW parameters (m, ef_construction) |
| RRF | `queries.results_json` entries include `fused_score` |
| SPLADE++ | Sparse model config in `collections.index_config_json` |
| OpenAPI 3.1 | REST API documented in OpenAPI |
| gRPC | `collections.index_config_json` includes `grpc_enabled` |
| OAuth 2.1 | `organisations.api_keys_json` with scoped permissions |
| MCP | `collections.mcp_json` exposes search as AI agent tool |
| RAGAS | `queries.answer_json` includes faithfulness, relevance scores |
| BEIR / MTEB | Evaluation metrics in `collections.evaluations_json` |
| Schema.org | `documents.metadata_json` includes schema_type |
| GDPR | Access policies in `collections.access_policies_json` |
| CloudEvents 1.0 | `audit_log` conforms to CloudEvents spec |

---

## Organisation & Configuration

```sql
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    users_json      JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "email": "...", "display_name": "...",
    --   "role": "admin|engineer|analyst|viewer",
    --   "is_active": true, "created_at": "..."
    -- }]
    api_keys_json   JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "key_hash": "...", "key_prefix": "srch_",
    --   "label": "...", "scopes": ["search","index","admin"],
    --   "collection_ids": ["uuid"], "rate_limit_rpm": 1000,
    --   "expires_at": "...", "is_active": true
    -- }]
    settings_json   JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_orgs_users ON organisations USING GIN (users_json);
CREATE INDEX idx_orgs_api_keys ON organisations USING GIN (api_keys_json);
```

---

## Collections

```sql
CREATE TABLE collections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    index_config_json JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "embedding_model": "text-embedding-3-large",
    --   "embedding_dimensions": 3072,
    --   "sparse_model": "splade-pp-en-v2",
    --   "rerank_model": "cohere-rerank-4",
    --   "llm_model": "claude-sonnet-4-6",
    --   "vector_index": {"type": "hnsw", "m": 16, "ef_construction": 200},
    --   "chunking": {"strategy": "recursive_character", "size": 512, "overlap": 50},
    --   "fusion": {"method": "rrf", "k": 60, "weights": {"bm25": 0.5, "dense": 0.5}},
    --   "grpc_enabled": true
    -- }
    connectors_json JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "name": "Engineering Wiki",
    --   "type": "confluence", "config": {"base_url": "...", "space_key": "ENG"},
    --   "sync_schedule": "0 */6 * * *",
    --   "last_sync_at": "...", "status": "active"
    -- }]
    access_policies_json JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "name": "Engineering only",
    --   "type": "group", "principal_ref": "engineering",
    --   "filter": {"metadata.department": "engineering"}
    -- }]
    mcp_json        JSONB,
    -- {"enabled": true, "tools": [...], "resources": [...]}
    evaluations_json JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "name": "Baseline v1", "benchmark": "custom",
    --   "ndcg_at_10": 0.82, "recall_at_10": 0.91, "mrr": 0.78,
    --   "avg_faithfulness": 0.93, "config_snapshot": {...},
    --   "completed_at": "..."
    -- }]
    stats_json      JSONB NOT NULL DEFAULT '{}',
    -- {"document_count": 15420, "chunk_count": 124000, "avg_query_latency_ms": 45}
    is_archived     BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, slug)
);
CREATE INDEX idx_collections_org ON collections (org_id);
CREATE INDEX idx_collections_connectors ON collections USING GIN (connectors_json);
CREATE INDEX idx_collections_policies ON collections USING GIN (access_policies_json);
```

---

## Documents

```sql
CREATE TABLE documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    collection_id   UUID NOT NULL REFERENCES collections(id),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    connector_id    UUID,
    external_id     TEXT,
    title           TEXT,
    source_url      TEXT,
    content_type    TEXT NOT NULL DEFAULT 'text/plain',
    storage_path    TEXT NOT NULL,
    file_size_bytes BIGINT,
    language        TEXT,
    tags            TEXT[] NOT NULL DEFAULT '{}',
    acl_groups      TEXT[] NOT NULL DEFAULT '{}',
    status          TEXT NOT NULL CHECK (status IN (
                        'pending','indexing','indexed','failed','deleted'
                    )) DEFAULT 'pending',
    metadata_json   JSONB NOT NULL DEFAULT '{}',
    -- {"department": "engineering", "author": "...", "schema_type": "Article",
    --  "created_date": "...", "last_modified": "..."}
    chunks_json     JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "index": 0, "content": "...",
    --   "token_count": 450, "page_number": 1, "section_title": "Introduction",
    --   "start_char": 0, "end_char": 2048,
    --   "dense_vector_ref": "vec://...", "sparse_vector_ref": "sparse://..."
    -- }]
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
CREATE INDEX idx_documents_metadata ON documents USING GIN (metadata_json);
```

---

## Queries

```sql
CREATE TABLE queries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    collection_id   UUID NOT NULL REFERENCES collections(id),
    api_key_id      UUID,
    query_text      TEXT NOT NULL,
    query_type      TEXT NOT NULL CHECK (query_type IN (
                        'hybrid','keyword','semantic','sparse','rag'
                    )) DEFAULT 'hybrid',
    filters_json    JSONB,
    top_k           INTEGER NOT NULL DEFAULT 10,
    has_results     BOOLEAN NOT NULL DEFAULT TRUE,
    result_count    INTEGER NOT NULL DEFAULT 0,
    results_json    JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "chunk_id": "uuid", "document_id": "uuid", "document_title": "...",
    --   "rank": 1, "bm25_score": 12.4, "dense_score": 0.87,
    --   "sparse_score": 0.72, "fused_score": 0.84, "reranked_score": 0.91,
    --   "final_rank": 1, "snippet": "...", "was_cited": true
    -- }]
    answer_json     JSONB,
    -- {
    --   "text": "Based on the engineering documentation...",
    --   "llm_model": "claude-sonnet-4-6",
    --   "citations": [
    --     {"chunk_id": "uuid", "document_id": "uuid", "document_title": "...",
    --      "cited_text": "...", "start_char": 0, "end_char": 150}
    --   ],
    --   "faithfulness": 0.95, "context_relevance": 0.88, "answer_relevance": 0.92,
    --   "input_tokens": 3200, "output_tokens": 450, "generation_ms": 1200
    -- }
    timing_json     JSONB NOT NULL DEFAULT '{}',
    -- {"retrieval_ms": 25, "rerank_ms": 80, "answer_ms": 1200, "total_ms": 1310}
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
CREATE INDEX idx_queries_feedback ON queries (user_feedback)
    WHERE user_feedback IS NOT NULL;
CREATE INDEX idx_queries_session ON queries (session_id)
    WHERE session_id IS NOT NULL;
CREATE INDEX idx_queries_results ON queries USING GIN (results_json);
CREATE INDEX idx_queries_answer ON queries USING GIN (answer_json);
```

---

## Audit Log

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    actor_id        UUID,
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

## Example Queries

### Zero-result query analysis

```sql
SELECT query_text, COUNT(*) AS occurrences,
       MAX(created_at) AS last_seen
FROM queries
WHERE collection_id = 'collection-uuid'
  AND has_results = FALSE
  AND created_at >= now() - INTERVAL '7 days'
GROUP BY query_text
ORDER BY occurrences DESC
LIMIT 20;
```

### Average retrieval latency by query type

```sql
SELECT query_type,
       COUNT(*) AS total_queries,
       AVG((timing_json->>'retrieval_ms')::REAL) AS avg_retrieval_ms,
       AVG((timing_json->>'rerank_ms')::REAL) AS avg_rerank_ms,
       AVG((timing_json->>'total_ms')::REAL) AS avg_total_ms
FROM queries
WHERE collection_id = 'collection-uuid'
  AND created_at >= now() - INTERVAL '24 hours'
GROUP BY query_type;
```

### RAG answer faithfulness distribution

```sql
SELECT
    CASE
        WHEN (answer_json->>'faithfulness')::REAL >= 0.9 THEN 'high'
        WHEN (answer_json->>'faithfulness')::REAL >= 0.7 THEN 'medium'
        ELSE 'low'
    END AS faithfulness_bucket,
    COUNT(*) AS query_count
FROM queries
WHERE collection_id = 'collection-uuid'
  AND answer_json IS NOT NULL
  AND created_at >= now() - INTERVAL '7 days'
GROUP BY faithfulness_bucket
ORDER BY faithfulness_bucket;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation | 1 | organisations (embeds users, API keys) |
| Collections | 1 | collections (embeds index config, connectors, access policies, evaluations, MCP) |
| Documents | 1 | documents (embeds chunks, metadata) |
| Queries | 1 | queries (partitioned; embeds results, answer, timing) |
| Audit | 1 | audit_log (partitioned) |
| **Total** | **5** | |

---

## Key Design Decisions

1. **`results_json` on queries** — the API response pattern is "query → ranked results + answer"; embedding all results in a single row makes response assembly a one-row read, critical for sub-10ms response latency at thousands of queries per second.

2. **`answer_json` on queries** — RAG answers with citations, RAGAS metrics, and token counts are tightly coupled to the query; embedding them avoids a separate answers table and keeps the full query lifecycle in one row.

3. **Per-result scoring in results_json** — each result object includes `bm25_score`, `dense_score`, `sparse_score`, `fused_score`, and `reranked_score`, preserving full ranking transparency within the embedded array.

4. **`index_config_json` on collections** — embedding model, chunking strategy, fusion weights, and HNSW parameters are collection-level configuration; JSONB accommodates new ranking signals and index types without migration.

5. **`connectors_json` on collections** — connector configurations vary widely by type (Confluence needs space_key, S3 needs bucket/prefix, database needs query); JSONB absorbs this variation naturally.

6. **`access_policies_json` on collections** — access policies are collection-scoped configuration applied at query time; embedding them keeps the policy evaluation path to a single collection row read.

7. **`chunks_json` on documents** — chunks are always consumed with their parent document during indexing; embedding avoids a separate chunks table. For documents with hundreds of chunks, the JSONB column may grow large — a documented trade-off.

8. **`evaluations_json` on collections** — evaluation runs are collection-level metrics snapshots; embedding them with config_snapshot enables comparison across configuration changes in a single query.

9. **5 tables** — this domain's access patterns are strongly request-scoped (one query → one response), making embedded JSONB particularly effective and reducing the need for cross-entity joins.

10. **`was_cited` per result** — tracking whether each retrieved chunk was actually cited in the RAG answer enables citation coverage analysis from the embedded results array.
