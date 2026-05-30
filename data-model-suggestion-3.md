# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: AI-Powered Search Engine · Created: 2026-05-25

## Philosophy

Every state change in the search engine — document indexed, query executed, ranking signal computed, answer generated, connector synced, configuration changed — is recorded as an immutable event in a single append-only `event_store` table. The current state of any entity is derived by replaying its event stream. Materialised read models provide fast access for query analytics dashboards and relevance tuning.

Search engines generate enormous volumes of query data that is inherently temporal: today's ranking quality may differ from last week's due to a rerank model change, a new connector sync, or a fusion weight adjustment. An event-sourced architecture makes these temporal correlations first-class queries: "what was the NDCG@10 before and after we switched from BM25-only to hybrid retrieval?" is a stream comparison, not a forensic exercise across audit tables.

This architecture is particularly powerful for the query analytics dashboard — the distinguishing feature of this platform. Zero-result queries, low-confidence answers, and relevance degradation are natural event stream analyses. The query pipeline itself (retrieval → reranking → answer generation) maps directly to a sequence of events, enabling per-stage performance analysis.

**Best for:** Teams building a search platform where query analytics, ranking experiments, and relevance monitoring over time are primary differentiators, and where correlating configuration changes with quality shifts is essential for continuous improvement.

**Trade-offs:**
- Pro: Perfect query audit trail — every retrieval, rerank, and answer is an immutable event
- Pro: Configuration change impact analysis is a natural stream comparison
- Pro: Zero-result and low-confidence query patterns emerge from event aggregation
- Pro: New analytics read models added without changing the event schema
- Con: Higher write amplification — every query stage writes events AND updates read models
- Con: High-volume queries (millions/day) generate enormous event volumes
- Con: Eventual consistency — analytics dashboard may lag by seconds
- Con: Event replay for full state reconstruction requires snapshots at scale

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| BM25 | `retrieval_completed` events include `bm25_scores` per result |
| HNSW | Index configuration events track HNSW parameters |
| RRF | `fusion_completed` events include `fused_scores` and RRF k parameter |
| SPLADE++ | Sparse retrieval events track sparse model and scores |
| RAGAS | `answer_generated` events include faithfulness, relevance metrics |
| BEIR / MTEB | Evaluation events store NDCG@10, recall@k benchmarks |
| MCP | Configuration events track MCP server enablement |
| CloudEvents 1.0 | All events conform to CloudEvents spec |
| OAuth 2.1 | Actor attribution on all events |
| GDPR | Query-level access logging via event stream |

---

## Event Infrastructure

```sql
CREATE TABLE event_store (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL CHECK (stream_type IN (
                        'query','document','collection','connector',
                        'evaluation','config','org','billing'
                    )),
    stream_id       UUID NOT NULL,
    version         BIGINT NOT NULL,
    event_type      TEXT NOT NULL,
    payload         JSONB NOT NULL,
    actor_id        UUID,
    actor_type      TEXT NOT NULL CHECK (actor_type IN (
                        'user','system','api_key','ai','connector'
                    )),
    ce_source       TEXT NOT NULL,
    ce_type         TEXT NOT NULL,
    ce_specversion  TEXT NOT NULL DEFAULT '1.0',
    ce_time         TIMESTAMPTZ NOT NULL DEFAULT now(),
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_type, stream_id, version)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_events_stream ON event_store (stream_type, stream_id, version);
CREATE INDEX idx_events_type ON event_store (event_type);
CREATE INDEX idx_events_actor ON event_store (actor_id);
CREATE INDEX idx_events_time ON event_store (ce_time);
CREATE INDEX idx_events_payload ON event_store USING GIN (payload);

CREATE TABLE stream_snapshots (
    stream_type     TEXT NOT NULL,
    stream_id       UUID NOT NULL,
    version         BIGINT NOT NULL,
    snapshot        JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_type, stream_id)
);

CREATE TABLE projection_checkpoints (
    projection_name TEXT PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_event_time TIMESTAMPTZ NOT NULL,
    status          TEXT NOT NULL CHECK (status IN ('running','paused','error')) DEFAULT 'running',
    error_message   TEXT,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Stream Types and Key Events

| Stream | Key Events |
|--------|------------|
| `query` | `query_received`, `retrieval_completed`, `reranking_completed`, `answer_generated`, `answer_cited`, `user_feedback_received`, `query_failed` |
| `document` | `document_ingested`, `document_chunked`, `chunks_embedded`, `document_indexed`, `document_updated`, `document_deleted` |
| `collection` | `collection_created`, `index_rebuilt`, `access_policy_added`, `access_policy_removed`, `mcp_enabled` |
| `connector` | `connector_configured`, `sync_started`, `sync_completed`, `sync_failed`, `connector_paused` |
| `evaluation` | `evaluation_started`, `evaluation_completed`, `benchmark_comparison` |
| `config` | `embedding_model_changed`, `rerank_model_changed`, `fusion_weights_changed`, `chunking_strategy_changed`, `llm_model_changed` |
| `org` | `org_created`, `user_invited`, `api_key_created`, `rate_limit_changed` |
| `billing` | `embedding_billed`, `reranking_billed`, `answer_billed`, `query_billed`, `storage_billed` |

### Example Events

```json
// query stream: query_received
{
  "query_text": "How do I configure RBAC in our platform?",
  "query_type": "rag",
  "collection_id": "uuid",
  "api_key_id": "uuid",
  "filters": {"metadata.department": "engineering"},
  "top_k": 10,
  "session_id": "uuid"
}

// query stream: retrieval_completed
{
  "retrieval_method": "hybrid",
  "bm25_results": 50,
  "dense_results": 50,
  "sparse_results": 40,
  "fused_results": 10,
  "results": [
    {"chunk_id": "uuid", "document_id": "uuid", "rank": 1,
     "bm25_score": 14.2, "dense_score": 0.91, "sparse_score": 0.78,
     "fused_score": 0.88},
    {"chunk_id": "uuid", "document_id": "uuid", "rank": 2,
     "bm25_score": 11.8, "dense_score": 0.85, "sparse_score": 0.71,
     "fused_score": 0.82}
  ],
  "retrieval_ms": 25,
  "rrf_k": 60,
  "fusion_weights": {"bm25": 0.5, "dense": 0.5}
}

// query stream: reranking_completed
{
  "rerank_model": "cohere-rerank-4",
  "input_results": 10,
  "reranked_results": [
    {"chunk_id": "uuid", "original_rank": 3, "reranked_rank": 1, "reranked_score": 0.95},
    {"chunk_id": "uuid", "original_rank": 1, "reranked_rank": 2, "reranked_score": 0.91}
  ],
  "rerank_ms": 80,
  "rank_changes": 4
}

// query stream: answer_generated
{
  "answer_text": "To configure RBAC in the platform, navigate to...",
  "llm_model": "claude-sonnet-4-6",
  "citations": [
    {"chunk_id": "uuid", "document_id": "uuid", "document_title": "RBAC Guide",
     "cited_text": "Role-based access control is configured via...",
     "start_char": 0, "end_char": 150}
  ],
  "faithfulness": 0.95,
  "context_relevance": 0.88,
  "answer_relevance": 0.92,
  "input_tokens": 3200,
  "output_tokens": 450,
  "generation_ms": 1200
}

// query stream: user_feedback_received
{
  "feedback": "helpful",
  "session_id": "uuid"
}

// config stream: fusion_weights_changed
{
  "collection_id": "uuid",
  "old_weights": {"bm25": 0.5, "dense": 0.5},
  "new_weights": {"bm25": 0.3, "dense": 0.5, "sparse": 0.2},
  "reason": "Adding SPLADE++ sparse retrieval"
}

// connector stream: sync_completed
{
  "connector_id": "uuid",
  "collection_id": "uuid",
  "connector_type": "confluence",
  "documents_added": 42,
  "documents_updated": 15,
  "documents_deleted": 3,
  "total_documents": 1540,
  "sync_duration_ms": 45000
}

// evaluation stream: evaluation_completed
{
  "collection_id": "uuid",
  "benchmark": "custom",
  "query_count": 200,
  "ndcg_at_10": 0.82,
  "recall_at_5": 0.78,
  "recall_at_10": 0.91,
  "mrr": 0.85,
  "avg_faithfulness": 0.93,
  "config_snapshot": {
    "embedding_model": "text-embedding-3-large",
    "rerank_model": "cohere-rerank-4",
    "fusion_weights": {"bm25": 0.3, "dense": 0.5, "sparse": 0.2}
  }
}
```

---

## Read Models

```sql
CREATE TABLE rm_collections (
    collection_id   UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    index_config_json JSONB NOT NULL DEFAULT '{}',
    connectors_json JSONB NOT NULL DEFAULT '[]',
    access_policies_json JSONB NOT NULL DEFAULT '[]',
    mcp_json        JSONB,
    stats_json      JSONB NOT NULL DEFAULT '{}',
    evaluations_json JSONB NOT NULL DEFAULT '[]',
    config_version  BIGINT NOT NULL DEFAULT 0,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rm_collections_org ON rm_collections (org_id);

CREATE TABLE rm_query_analytics (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    collection_id   UUID NOT NULL,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    total_queries   BIGINT NOT NULL DEFAULT 0,
    zero_result_count BIGINT NOT NULL DEFAULT 0,
    zero_result_rate REAL,
    avg_retrieval_ms REAL,
    avg_rerank_ms   REAL,
    avg_answer_ms   REAL,
    avg_total_ms    REAL,
    query_type_breakdown_json JSONB NOT NULL DEFAULT '{}',
    -- {"hybrid": 5200, "rag": 3100, "keyword": 800, "semantic": 400}
    top_zero_result_queries_json JSONB NOT NULL DEFAULT '[]',
    -- [{"query": "...", "count": 15}, {"query": "...", "count": 12}]
    answer_quality_json JSONB NOT NULL DEFAULT '{}',
    -- {"avg_faithfulness": 0.93, "avg_context_relevance": 0.87,
    --  "avg_answer_relevance": 0.91, "low_faithfulness_count": 12}
    feedback_json   JSONB NOT NULL DEFAULT '{}',
    -- {"helpful": 420, "not_helpful": 15, "partially_helpful": 45}
    ranking_signal_json JSONB NOT NULL DEFAULT '{}',
    -- {"avg_bm25_top1": 14.2, "avg_dense_top1": 0.89, "avg_rerank_change": 2.1,
    --  "rerank_improved_pct": 0.78}
    config_at_period JSONB,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (period_start);

CREATE INDEX idx_rm_analytics_collection ON rm_query_analytics (collection_id, period_start);

CREATE TABLE rm_connector_status (
    connector_id    UUID PRIMARY KEY,
    collection_id   UUID NOT NULL,
    org_id          UUID NOT NULL,
    name            TEXT NOT NULL,
    connector_type  TEXT NOT NULL,
    status          TEXT NOT NULL,
    last_sync_at    TIMESTAMPTZ,
    last_sync_json  JSONB,
    -- {"documents_added": 42, "documents_updated": 15, "duration_ms": 45000}
    sync_history_json JSONB NOT NULL DEFAULT '[]',
    -- [{sync_at: "...", added: 42, updated: 15, deleted: 3, duration_ms: 45000}, ...]
    error_message   TEXT,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rm_connectors_collection ON rm_connector_status (collection_id);

CREATE TABLE rm_evaluation_dashboard (
    evaluation_id   UUID PRIMARY KEY,
    collection_id   UUID NOT NULL,
    org_id          UUID NOT NULL,
    name            TEXT NOT NULL,
    benchmark       TEXT NOT NULL,
    ndcg_at_10      REAL,
    recall_at_10    REAL,
    mrr             REAL,
    avg_faithfulness REAL,
    config_snapshot JSONB NOT NULL,
    comparison_json JSONB,
    -- {"vs_previous": {"ndcg_delta": +0.04, "recall_delta": +0.02},
    --  "vs_baseline": {"ndcg_delta": +0.12, "recall_delta": +0.08}}
    completed_at    TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rm_evals_collection ON rm_evaluation_dashboard (collection_id);

CREATE TABLE rm_cost_dashboard (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    collection_id   UUID,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    query_count     BIGINT NOT NULL DEFAULT 0,
    embedding_tokens BIGINT NOT NULL DEFAULT 0,
    embedding_cost_cents BIGINT NOT NULL DEFAULT 0,
    reranking_count BIGINT NOT NULL DEFAULT 0,
    reranking_cost_cents BIGINT NOT NULL DEFAULT 0,
    answer_tokens   BIGINT NOT NULL DEFAULT 0,
    answer_cost_cents BIGINT NOT NULL DEFAULT 0,
    storage_bytes   BIGINT NOT NULL DEFAULT 0,
    storage_cost_cents BIGINT NOT NULL DEFAULT 0,
    total_cost_cents BIGINT NOT NULL DEFAULT 0,
    cost_per_query_cents REAL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rm_cost_org ON rm_cost_dashboard (org_id, period_start);
```

---

## Example Temporal Queries

### How did search quality change after switching rerank models?

```sql
SELECT period_start,
       (config_at_period->>'rerank_model') AS rerank_model,
       avg_retrieval_ms, avg_rerank_ms,
       (ranking_signal_json->>'rerank_improved_pct')::REAL AS rerank_improvement,
       answer_quality_json
FROM rm_query_analytics
WHERE collection_id = 'collection-uuid'
ORDER BY period_start DESC
LIMIT 10;
```

### Find the most common zero-result queries this week

```sql
SELECT payload->>'query_text' AS query,
       COUNT(*) AS occurrences
FROM event_store
WHERE stream_type = 'query'
  AND event_type = 'retrieval_completed'
  AND (payload->>'fused_results')::INTEGER = 0
  AND ce_time >= now() - INTERVAL '7 days'
GROUP BY payload->>'query_text'
ORDER BY occurrences DESC
LIMIT 20;
```

### Correlate fusion weight changes with quality shifts

```sql
SELECT e.ce_time AS changed_at,
       e.payload->'old_weights' AS old_weights,
       e.payload->'new_weights' AS new_weights,
       a.avg_total_ms,
       a.zero_result_rate,
       a.answer_quality_json
FROM event_store e
JOIN rm_query_analytics a
  ON a.collection_id = (e.payload->>'collection_id')::UUID
  AND a.period_start = (e.ce_time::DATE)
WHERE e.event_type = 'fusion_weights_changed'
ORDER BY e.ce_time DESC;
```

### Query pipeline stage timing breakdown

```sql
SELECT DATE(ce_time) AS day,
       AVG((payload->>'retrieval_ms')::REAL) AS avg_retrieval,
       AVG((payload->>'rerank_ms')::REAL) AS avg_rerank
FROM event_store
WHERE stream_type = 'query'
  AND event_type IN ('retrieval_completed', 'reranking_completed')
  AND ce_time >= now() - INTERVAL '30 days'
GROUP BY DATE(ce_time)
ORDER BY day;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Infrastructure | 3 | event_store (partitioned), stream_snapshots, projection_checkpoints |
| Read Models | 5 | rm_collections, rm_query_analytics (partitioned), rm_connector_status, rm_evaluation_dashboard, rm_cost_dashboard |
| **Total** | **8** | |

---

## Key Design Decisions

1. **Query pipeline as a multi-event stream** — each query produces a sequence of events (`query_received` → `retrieval_completed` → `reranking_completed` → `answer_generated` → `user_feedback_received`), enabling per-stage performance analysis and identifying which pipeline stage is the bottleneck.

2. **Per-result ranking signals in retrieval events** — each `retrieval_completed` event includes full per-result BM25, dense, sparse, and fused scores, enabling temporal analysis of which ranking signal contributes most to relevance and how this changes over time.

3. **`reranking_completed` events track rank changes** — recording original_rank vs. reranked_rank enables measurement of reranker effectiveness (how much did reranking change the final ordering?) and correlation with user feedback.

4. **Config changes as events for impact analysis** — `embedding_model_changed`, `fusion_weights_changed`, and `rerank_model_changed` events enable answering "how did search quality change after the config update?" by comparing analytics periods before and after.

5. **`rm_query_analytics` with `config_at_period`** — each analytics period captures the collection configuration that was active, enabling direct correlation between config changes and quality metrics without replaying the full event stream.

6. **`rm_query_analytics.ranking_signal_json`** — aggregated ranking signal analysis (average BM25 score of top-1 result, percentage of queries where reranking improved ordering) enables data-driven fusion weight tuning.

7. **`rm_connector_status` with `sync_history_json`** — captures connector sync history, enabling monitoring of content freshness and identifying sync failures that may explain relevance degradation.

8. **`rm_evaluation_dashboard` with `comparison_json`** — evaluation results include delta comparisons against previous and baseline evaluations, enabling quick "did this change improve or degrade quality?" assessments.

9. **Eight stream types** — `query` (search pipeline), `document` (indexing lifecycle), `collection` (index management), `connector` (sync pipeline), `evaluation` (benchmarks), `config` (settings), `org` (access), `billing` (cost); each concern has its own event sequence.

10. **User feedback as query stream events** — `user_feedback_received` events are part of the query stream (not a separate stream), enabling direct correlation between retrieval quality metrics and user satisfaction without cross-stream joins.
