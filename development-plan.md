# AI-Powered Search Engine — Phased Development Plan

> Project: 353-ai-powered-search-engine · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the three data-model suggestions. The relational schema is based on **Data Model Suggestion 1 (Entity-Centric Normalized Relational)** because per-signal ranking scores (`bm25_score`, `dense_score`, `sparse_score`, `fused_score`, `reranked_score`), first-class access policies, and partitioned query logs are the foundation of the project's differentiating features: query analytics, relevance tuning, and access-control-aware retrieval.

---

## Product Summary

An open-source, self-hostable hybrid search engine. It ingests private corpora, indexes each chunk into both a BM25 keyword index and a dense vector index, merges the two ranked lists with Reciprocal Rank Fusion (RRF), reranks the top candidates with a cross-encoder, and optionally synthesises a citation-grounded answer with an LLM. It exposes a REST API (OpenAPI 3.1), Python + JavaScript SDKs, and an MCP server so AI agents can call it as a tool. Multi-tenant API-key scoping, document-level access control, query analytics, and an evaluation harness (NDCG@k, recall@k, RAGAS) round out the platform.

**Primary personas:** SaaS engineering teams embedding search into their product; knowledge-base / documentation teams; enterprise platform groups running RAG over internal corpora.

**Key differentiators (AI-native):** semantic reranking, RAG answer synthesis with inline citations, LLM-driven query rewriting, zero-result recovery, query analytics surfacing failing queries, access-control-aware retrieval, and an evaluation-in-the-loop harness.

**Deployment model:** self-hosted via Docker Compose (single-node MVP); managed SaaS is a follow-on. No proprietary cloud dependencies — all infra components are Apache 2.0 / BSD-3-Clause.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | **Python 3.12** | The retrieval/embedding/RAG ecosystem (sentence-transformers, FastEmbed, rank fusion, RAGAS, LLM SDKs) is Python-first; the engine is ML-heavy, not throughput-bound at MVP scale. |
| API framework | **FastAPI** | Native async (critical for fan-out to embedding/LLM providers), automatic OpenAPI 3.1 generation (a stated requirement), Pydantic v2 request/response validation. |
| Validation / models | **Pydantic v2** | Single source of truth for request/response schemas, config, and OpenAPI; JSON Schema 2020-12 output aligns with `standards.md`. |
| Relational DB | **PostgreSQL 16** | First-class JSONB + GIN, range partitioning for `queries`/`audit_log`, mature; the relational analytics queries in data-model-suggestion-1 require SQL. |
| Keyword index | **OpenSearch 2.x** (Apache 2.0) | Lucene BM25 is the de-facto standard (`standards.md`); Apache 2.0 avoids the SSPL/GPL restrictions of Elasticsearch/Meilisearch/Typesense; also provides native HNSW if we ever consolidate. |
| Vector store | **Qdrant** (Apache 2.0) | Best-in-class filtered ANN (predicate pushdown into HNSW), native sparse-vector support for the v1.1 SPLADE work, RRF + nested prefetch server-side, clean REST/gRPC + OpenAPI. |
| Embeddings | **Pluggable provider interface** — default `BAAI/bge-small-en-v1.5` (local, via FastEmbed); optional OpenAI / Cohere / Gemini | Self-hostable default with zero external dependency; provider abstraction lets users swap in hosted models per collection (`collections.embedding_model`). |
| Reranker | **Pluggable** — default cross-encoder `cross-encoder/ms-marco-MiniLM-L-6-v2` (local); optional Cohere Rerank | Reranking is a must-have MVP feature; local default keeps the engine self-contained. |
| LLM (RAG) | **Pluggable LLM provider** — default Anthropic Claude; supports OpenAI-compatible endpoints | RAG answer synthesis with citations is a must-have; provider abstraction avoids lock-in. |
| Task queue | **Celery + Redis** | Ingestion (chunk → embed → index) and connector syncs are long-running and bursty; Redis doubles as the rate-limit token store and result cache. |
| Object storage | **MinIO** (S3-compatible) for self-host; raw document bytes | `documents.storage_path` points at object storage; MinIO is self-hostable, S3 in managed mode. |
| Frontend | **Next.js (App Router) + React + Tailwind + shadcn/ui** | Query analytics dashboard, collection management, and a search playground; server components for data-fetch, client components for interactive charts. |
| MCP server | **`mcp` Python SDK** over JSON-RPC 2.0 | `standards.md` flags MCP (2025-11-25) as the emerging agent integration standard; exposes search + answer as callable tools. |
| Auth | **API keys (hashed, scoped) + OAuth 2.1 / OIDC for dashboard** | API-key bearer tokens for the search API (Algolia/Meilisearch pattern, RFC 7617); OAuth 2.1 with PKCE (RFC 9700) for human dashboard login per OWASP. |
| Testing | **pytest + pytest-asyncio + httpx + testcontainers** | Unit + async API tests; testcontainers spins real Postgres/OpenSearch/Qdrant/Redis for integration tests. |
| Code quality | **ruff (lint+format) + mypy (strict) + pre-commit** | Standard modern Python toolchain; mypy strict because Pydantic models carry the contracts. |
| Package / build | **uv + pyproject.toml** | Fast, reproducible installs; single lockfile. |
| Containerisation | **Docker + docker-compose** | Self-host is the primary deployment model; compose wires API, worker, Postgres, OpenSearch, Qdrant, Redis, MinIO, dashboard. |
| Evaluation | **Custom harness + RAGAS** | NDCG@k / recall@k / MRR computed in-house against labelled sets; RAGAS for faithfulness/relevance (`standards.md`). |
| SDKs | **Python (generated from OpenAPI) + JavaScript/TypeScript** | Both are stated MVP requirements; generated from the OpenAPI 3.1 contract to stay in sync. |

### Project Structure

```
ai-search-engine/
├── pyproject.toml
├── uv.lock
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── alembic.ini
├── README.md
├── openapi/                         # exported OpenAPI 3.1 spec (CI artefact)
│   └── openapi.json
├── migrations/                      # Alembic migrations
│   └── versions/
├── src/
│   └── aisearch/
│       ├── __init__.py
│       ├── main.py                  # FastAPI app factory + router mounting
│       ├── config.py                # Pydantic Settings (env-driven)
│       ├── db/
│       │   ├── engine.py            # async SQLAlchemy engine/session
│       │   ├── models.py            # SQLAlchemy ORM models (mirror the DDL)
│       │   └── partitions.py        # partition management for queries/audit_log
│       ├── schemas/                 # Pydantic request/response models
│       │   ├── collection.py
│       │   ├── document.py
│       │   ├── search.py
│       │   ├── answer.py
│       │   └── common.py
│       ├── api/
│       │   ├── deps.py              # auth, db session, rate-limit dependencies
│       │   ├── errors.py            # exception handlers -> Problem Details
│       │   └── routes/
│       │       ├── collections.py
│       │       ├── documents.py
│       │       ├── search.py
│       │       ├── answers.py
│       │       ├── analytics.py
│       │       ├── connectors.py
│       │       ├── evaluations.py
│       │       └── keys.py
│       ├── core/                    # the retrieval engine (no web/db coupling)
│       │   ├── chunking.py
│       │   ├── fusion.py            # RRF + weighted fusion
│       │   ├── pipeline.py          # orchestrates retrieve→fuse→rerank→answer
│       │   └── access.py            # access-policy filter compilation
│       ├── providers/               # pluggable external models
│       │   ├── embeddings/
│       │   │   ├── base.py          # EmbeddingProvider protocol
│       │   │   ├── fastembed.py
│       │   │   ├── openai.py
│       │   │   └── cohere.py
│       │   ├── rerankers/
│       │   │   ├── base.py
│       │   │   ├── cross_encoder.py
│       │   │   └── cohere.py
│       │   └── llm/
│       │       ├── base.py
│       │       ├── anthropic.py
│       │       └── openai.py
│       ├── indexes/                 # storage backends
│       │   ├── keyword.py           # OpenSearch BM25 client
│       │   ├── vectors.py           # Qdrant dense (+ sparse) client
│       │   └── storage.py           # MinIO/S3 object storage
│       ├── ingestion/
│       │   ├── tasks.py             # Celery tasks: ingest_document, sync_connector
│       │   ├── loaders.py           # content-type -> text extraction
│       │   └── connectors/
│       │       ├── base.py          # Connector protocol
│       │       ├── file_upload.py
│       │       ├── s3.py
│       │       └── confluence.py
│       ├── analytics/
│       │   └── queries.py           # analytics SQL aggregations
│       ├── evaluation/
│       │   ├── metrics.py           # ndcg@k, recall@k, mrr
│       │   ├── ragas_adapter.py
│       │   └── runner.py
│       ├── mcp/
│       │   └── server.py            # MCP server exposing search/answer tools
│       └── security/
│           ├── apikeys.py           # hash, verify, scope checks
│           └── ratelimit.py
├── sdks/
│   ├── python/                      # generated + hand-written ergonomics
│   └── javascript/
├── dashboard/                       # Next.js app
│   ├── package.json
│   └── app/
└── tests/
    ├── conftest.py                  # testcontainers fixtures
    ├── unit/
    ├── integration/
    ├── e2e/
    └── fixtures/                    # sample corpora, labelled query sets
```

---

## Phase 1: Foundation, Config, and Data Layer

### Purpose
Establish the project skeleton, configuration, the PostgreSQL schema (from data-model-suggestion-1), and the async DB layer. After this phase the app boots, connects to Postgres, runs migrations, and exposes a health endpoint. Everything else builds on these models.

### Tasks

#### 1.1 — Project scaffold and tooling

**What:** Initialise the repo with `pyproject.toml` (uv), ruff, mypy strict, pre-commit, pytest, and the directory tree above.

**Design:**
- `pyproject.toml` declares dependencies: `fastapi`, `uvicorn[standard]`, `pydantic>=2`, `pydantic-settings`, `sqlalchemy[asyncio]>=2`, `asyncpg`, `alembic`, `celery`, `redis`, `httpx`, `qdrant-client`, `opensearch-py`, `fastembed`, `sentence-transformers`, `minio`, plus dev group `pytest`, `pytest-asyncio`, `testcontainers`, `ruff`, `mypy`.
- `ruff` config: line-length 100, select `E,F,I,UP,B,SIM`; `mypy` strict = true.
- `src/aisearch/main.py` exposes `create_app() -> FastAPI` (app factory) with a `/healthz` route returning `{"status": "ok", "version": <pkg version>}`.

**Testing:**
- `Unit: create_app() returns FastAPI instance with /healthz route registered`.
- `E2E: GET /healthz → 200, body {"status":"ok"}`.
- `CI: ruff check, ruff format --check, mypy src pass with zero errors`.

#### 1.2 — Configuration (Pydantic Settings)

**What:** A single `Settings` object loaded from environment variables / `.env`.

**Design:**
```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="AISEARCH_", env_file=".env")
    database_url: PostgresDsn
    redis_url: RedisDsn
    opensearch_url: AnyHttpUrl
    qdrant_url: AnyHttpUrl
    s3_endpoint: str
    s3_access_key: str
    s3_secret_key: SecretStr
    s3_bucket: str = "aisearch-docs"
    default_embedding_provider: Literal["fastembed", "openai", "cohere"] = "fastembed"
    default_embedding_model: str = "BAAI/bge-small-en-v1.5"
    default_rerank_model: str = "cross-encoder/ms-marco-MiniLM-L-6-v2"
    default_llm_provider: Literal["anthropic", "openai"] = "anthropic"
    default_llm_model: str = "claude-sonnet-4-6"
    openai_api_key: SecretStr | None = None
    cohere_api_key: SecretStr | None = None
    anthropic_api_key: SecretStr | None = None
    rate_limit_default_rpm: int = 60
    log_level: str = "INFO"
```
- `get_settings()` is an `@lru_cache` singleton.

**Testing:**
- `Unit: env vars set → Settings parses, SecretStr masks secrets in repr`.
- `Unit: missing required AISEARCH_DATABASE_URL → ValidationError naming the field`.
- `Unit: defaults applied when optional vars absent`.

#### 1.3 — Database schema and migrations

**What:** Implement the 14-table schema from data-model-suggestion-1 as SQLAlchemy ORM models + initial Alembic migration. Tables: `organisations`, `users`, `api_keys`, `collections`, `connectors`, `access_policies`, `documents`, `chunks`, `queries` (partitioned), `query_results`, `answers`, `evaluations`, `cost_records`, `audit_log` (partitioned).

**Design:**
- Use the DDL in data-model-suggestion-1 verbatim for column names, types, CHECK constraints, and indexes (GIN on `documents.tags`, `acl_groups`, `metadata`; partial indexes on `queries.has_results = FALSE`).
- `queries` and `audit_log` are `PARTITION BY RANGE (created_at)`; `db/partitions.py` provides `ensure_monthly_partition(table, month)` and a Celery beat job that pre-creates next month's partition.
- All `*_id` columns are UUID; ORM uses `Mapped[uuid.UUID]`.

**Testing:**
- `Integration (testcontainers Postgres): alembic upgrade head → all 14 tables exist with expected columns (introspect information_schema)`.
- `Integration: inserting a query row routes to the correct monthly partition`.
- `Integration: FK violation (query_result referencing missing chunk) → IntegrityError`.
- `Unit: ensure_monthly_partition is idempotent (second call no-ops)`.

#### 1.4 — Async DB session and base repository

**What:** Async engine/session factory and a thin repository helper.

**Design:**
- `db/engine.py`: `create_async_engine(settings.database_url, pool_size=10)`, `async_sessionmaker`.
- FastAPI dependency `get_session() -> AsyncIterator[AsyncSession]` with commit/rollback handling.

**Testing:**
- `Integration: get_session yields a working session, rolls back on exception`.

### Definition of Done
Schema migrates cleanly on a fresh Postgres; `/healthz` green; ruff/mypy/tests pass; `docker compose up postgres` works.

---

## Phase 2: Index Backends and Provider Abstractions

### Purpose
Wrap the three storage backends (object storage, keyword index, vector store) and the three model provider families (embeddings, rerankers, LLMs) behind clean interfaces. This isolates external systems so the engine in Phase 3 depends only on protocols, not SDKs. After this phase we can store a document, write a chunk to both indexes, embed text, rerank candidates, and call an LLM — each independently testable.

### Tasks

#### 2.1 — Object storage backend

**What:** Store and fetch raw document bytes in MinIO/S3.

**Design:**
```python
class ObjectStorage:
    def put(self, key: str, data: bytes, content_type: str) -> str: ...   # returns storage_path
    def get(self, key: str) -> bytes: ...
    def delete(self, key: str) -> None: ...
```
- Keys namespaced `org/{org_id}/doc/{document_id}`.

**Testing:**
- `Integration (testcontainers MinIO): put then get round-trips bytes; delete removes`.
- `Integration: get missing key → StorageNotFound`.

#### 2.2 — Embedding provider interface

**What:** Pluggable embedding generation.

**Design:**
```python
class EmbeddingProvider(Protocol):
    name: str
    dimensions: int
    async def embed_documents(self, texts: list[str]) -> list[list[float]]: ...
    async def embed_query(self, text: str) -> list[float]: ...

def get_embedding_provider(model: str, settings: Settings) -> EmbeddingProvider: ...
```
- `FastEmbedProvider` (default, local), `OpenAIProvider`, `CohereProvider`.
- Factory selects by `collections.embedding_model` string; raises `UnknownProviderError` if unmatched.

**Testing:**
- `Unit: FastEmbedProvider.embed_query returns vector of declared dimensions`.
- `Unit (mocked HTTP): OpenAIProvider posts to embeddings endpoint, parses vectors`.
- `Unit: get_embedding_provider("text-embedding-3-large") → OpenAIProvider; unknown → UnknownProviderError`.

#### 2.3 — Reranker interface

**What:** Cross-encoder reranking of (query, passage) pairs.

**Design:**
```python
@dataclass
class RerankResult:
    index: int          # position in input list
    score: float        # normalised [0,1]

class Reranker(Protocol):
    async def rerank(self, query: str, passages: list[str], top_n: int) -> list[RerankResult]: ...
```
- `CrossEncoderReranker` (local, default), `CohereReranker`.

**Testing:**
- `Unit: CrossEncoderReranker returns top_n results sorted descending by score`.
- `Unit (mocked): CohereReranker maps API response to RerankResult list`.

#### 2.4 — LLM provider interface

**What:** Answer synthesis with structured citation output.

**Design:**
```python
@dataclass
class LLMResponse:
    text: str
    input_tokens: int
    output_tokens: int

class LLMProvider(Protocol):
    async def complete(self, system: str, user: str, max_tokens: int = 1024) -> LLMResponse: ...
```
- `AnthropicProvider` (default), `OpenAIProvider`. Prompt caching applied to the static system prompt for Anthropic.

**Testing:**
- `Unit (mocked SDK): AnthropicProvider.complete returns text + token counts`.
- `Unit: provider raises LLMProviderError on API failure, surfaced not swallowed`.

#### 2.5 — Keyword index backend (OpenSearch / BM25)

**What:** Per-collection BM25 index of chunks with metadata filtering.

**Design:**
- One OpenSearch index per collection: `col_{collection_id}`. Mapping: `content` (text, BM25), `document_id`/`chunk_id` (keyword), `acl_groups` (keyword array), `metadata` (flattened/object), `tags` (keyword).
```python
class KeywordIndex:
    async def ensure_index(self, collection_id: UUID) -> None: ...
    async def upsert(self, collection_id: UUID, chunks: list[ChunkDoc]) -> None: ...
    async def search(self, collection_id: UUID, query: str, top_k: int,
                     filters: Filter | None, acl_groups: list[str]) -> list[ScoredHit]: ...
    async def delete_document(self, collection_id: UUID, document_id: UUID) -> None: ...
```
- `ScoredHit = {chunk_id, document_id, score, rank}`. ACL enforced as a mandatory `terms` filter on `acl_groups` when provided.

**Testing:**
- `Integration (testcontainers OpenSearch): upsert 3 chunks, search → hits ranked by BM25 score with rank positions`.
- `Integration: search with acl_groups=["eng"] excludes chunks lacking that group`.
- `Integration: metadata filter {"department":"sales"} restricts results`.

#### 2.6 — Vector store backend (Qdrant)

**What:** Per-collection dense-vector collection with payload filtering; sparse-vector capable for v1.1.

**Design:**
- Qdrant collection `col_{collection_id}`, HNSW (m, ef_construction from `collections`), named vector `dense`. Payload: `document_id`, `chunk_id`, `acl_groups`, `metadata`, `tags`.
```python
class VectorIndex:
    async def ensure_collection(self, collection_id: UUID, dim: int, m: int, ef: int) -> None: ...
    async def upsert(self, collection_id: UUID, points: list[VectorPoint]) -> None: ...
    async def search(self, collection_id: UUID, vector: list[float], top_k: int,
                     filters: Filter | None, acl_groups: list[str]) -> list[ScoredHit]: ...
    async def delete_document(self, collection_id: UUID, document_id: UUID) -> None: ...
```
- ACL enforced via Qdrant payload `must` filter on `acl_groups`.

**Testing:**
- `Integration (testcontainers Qdrant): upsert vectors, search returns nearest by cosine with scores`.
- `Integration: payload filter on acl_groups excludes unauthorised chunks`.
- `Integration: delete_document removes all its points`.

### Definition of Done
Each backend/provider has an integration or mocked test; factories resolve providers by config string; `docker compose up` brings up OpenSearch, Qdrant, MinIO, Redis.

---

## Phase 3: Ingestion Pipeline

### Purpose
Turn an uploaded document into searchable, embedded, dual-indexed chunks asynchronously. This is the write side of the engine and a prerequisite for any search. After this phase a document POSTed to the API transitions `pending → indexing → indexed`, with chunks written to Postgres, OpenSearch, and Qdrant.

### Tasks

#### 3.1 — Chunking

**What:** Split extracted text into overlapping chunks per the collection's strategy.

**Design:**
```python
@dataclass
class Chunk:
    index: int
    content: str
    token_count: int
    start_char: int
    end_char: int
    section_title: str | None

def chunk_text(text: str, strategy: str, size: int, overlap: int,
               tokenizer) -> list[Chunk]: ...
```
- Strategies: `recursive_character` (default), `sentence`, `fixed_token`, `paragraph`. `semantic` deferred to backlog.
- Token counting via the tokenizer matching the embedding model.

**Testing:**
- `Unit: recursive_character on 2000-char text, size=512 overlap=50 → contiguous chunks with 50-char overlap, correct start/end_char`.
- `Unit: sentence strategy never splits mid-sentence`.
- `Unit: empty text → [] (no chunks)`.
- `Unit: text shorter than chunk size → single chunk`.

#### 3.2 — Content loaders

**What:** Extract plain text from uploaded bytes by content type.

**Design:**
```python
def extract_text(data: bytes, content_type: str) -> ExtractedDoc: ...
# ExtractedDoc = {text, detected_language, page_map: list[(page_no, start_char)]}
```
- Support `text/plain`, `text/markdown`, `text/html` (strip tags), `application/pdf` (pypdf). Unknown type → `UnsupportedContentType`.

**Testing:**
- `Unit: markdown bytes → text with formatting stripped`.
- `Fixture: sample 3-page PDF → text with page_map of length 3`.
- `Unit: unsupported type → UnsupportedContentType`.

#### 3.3 — Ingestion task (Celery)

**What:** Orchestrate extract → chunk → embed → index → persist, updating document status.

**Design:**
- Task `ingest_document(document_id: UUID)`:
  1. Load document row + bytes from storage.
  2. Set status `indexing`; write `document_chunked` semantics to `audit_log`.
  3. `extract_text` → `chunk_text` → persist `chunks` rows.
  4. `embed_documents(chunk_texts)` via the collection's provider.
  5. `KeywordIndex.upsert` and `VectorIndex.upsert` (carry `acl_groups`, `metadata`, `tags`).
  6. Set status `indexed`, `indexed_at = now()`, update `collections.document_count`/`chunk_count`.
  7. On any failure: status `failed`, persist error to `documents` and an `audit_log` row; task retries 3× with backoff for transient errors.
- Idempotent: re-ingest deletes prior chunks/index points first.

**Testing:**
- `Integration (all containers): ingest a markdown doc → status indexed, chunks in Postgres, hits in OpenSearch and Qdrant`.
- `Integration: embedding provider raises → status failed, error recorded, no partial chunks left in indexes`.
- `Integration: re-ingest same document_id → old chunks/points replaced, counts not double-incremented`.

#### 3.4 — Document write API

**What:** REST endpoints to create, fetch, and delete documents.

**Design:**
- `POST /v1/collections/{cid}/documents` (multipart: file + JSON metadata) → creates document row (status `pending`), stores bytes, enqueues `ingest_document`, returns `202 {document_id, status}`.
- `GET /v1/collections/{cid}/documents/{did}` → document with status.
- `DELETE /v1/collections/{cid}/documents/{did}` → soft-delete (status `deleted`), purge from both indexes.
- Request schema validates `acl_groups`, `tags`, `metadata`, `schema_type` (Schema.org).

**Testing:**
- `Integration (mocked Celery): POST document → 202, row created, task enqueued once`.
- `Integration: GET unknown document → 404 Problem Details`.
- `Integration: DELETE → indexes purged, status deleted`.
- `Unit: metadata exceeding size limit → 422`.

### Definition of Done
A real document flows end-to-end to `indexed`; failures are recorded and indexes stay consistent; OpenAPI shows the document endpoints.

---

## Phase 4: Hybrid Retrieval, Fusion, and Reranking (Core Search)

### Purpose
The heart of the product: take a query, run BM25 and dense retrieval in parallel, fuse with RRF, rerank the top candidates, and return ranked results with full per-signal score transparency. This is the must-have MVP retrieval path and ships the core value proposition.

### Tasks

#### 4.1 — Reciprocal Rank Fusion

**What:** Merge ranked lists from keyword and vector retrieval.

**Design:**
```python
def reciprocal_rank_fusion(
    ranked_lists: dict[str, list[ScoredHit]],   # {"bm25": [...], "dense": [...]}
    k: int = 60,
    weights: dict[str, float] | None = None,
) -> list[FusedHit]: ...
# FusedHit carries chunk_id, document_id, per-source scores, fused_score, rank
```
- Score per item = `Σ_source weight_source * 1/(k + rank_source)` (Cormack et al. 2009). Items absent from a list contribute 0.

**Testing:**
- `Unit: item ranked #1 in both lists outranks item ranked #1 in only one`.
- `Unit: k larger → flatter contribution differences (monotonic)`.
- `Unit: weights {bm25:0, dense:1} reproduces dense-only ordering`.
- `Unit: empty lists → []`.

#### 4.2 — Access-policy filter compilation

**What:** Turn a caller's identity + collection access policies into index filters.

**Design:**
```python
def resolve_acl_groups(api_key: ApiKey, policies: list[AccessPolicy]) -> list[str]: ...
def compile_metadata_filter(filter_expr: dict) -> Filter: ...
```
- `filter_expr` supports `{"field": value}`, `{"field": {"$in": [...]}}`, `{"$and": [...]}`. Compiled to both OpenSearch and Qdrant filter forms. `public` policy → no ACL restriction.

**Testing:**
- `Unit: api_key scoped to group "eng" → acl_groups ["eng"] (+ any public)`.
- `Unit: {"dept": {"$in":["a","b"]}} compiles to correct OpenSearch terms and Qdrant match-any`.
- `Unit: unknown operator → FilterCompileError`.

#### 4.3 — Search pipeline orchestrator

**What:** Coordinate the full retrieve → fuse → rerank flow with timing capture.

**Design:**
```python
@dataclass
class SearchRequest:
    query: str
    query_type: Literal["hybrid","keyword","semantic"] = "hybrid"
    top_k: int = 10
    rerank_top_n: int | None = None
    filters: dict | None = None

@dataclass
class SearchResponse:
    results: list[Result]      # chunk_id, document_id, title, snippet, scores, final_rank
    timing: Timing             # retrieval_ms, rerank_ms, total_ms
    has_results: bool

async def run_search(req, collection, identity) -> SearchResponse: ...
```
- Flow: embed query (if hybrid/semantic) → `asyncio.gather(keyword.search, vector.search)` → `reciprocal_rank_fusion` → rerank top `rerank_top_n` (default 50) → truncate to `top_k`. `keyword` type skips embedding; `semantic` skips BM25. Persist `queries` + `query_results` rows (per-signal scores, `fused_score`, `reranked_score`, `final_rank`). Set `has_results=False` and log when empty.

**Testing:**
- `Integration (containers): indexed corpus, hybrid query → results ordered by reranked_score, query + query_results rows persisted with all signal scores`.
- `Integration: query_type=keyword → vector backend not called`.
- `Integration: no matches → has_results False, query logged, empty results`.
- `Unit (mocked backends): timing fields populated; rerank applied only to top_n`.

#### 4.4 — Search API endpoint

**What:** `POST /v1/collections/{cid}/search`.

**Design:**
- Request body = `SearchRequest`; response = `SearchResponse` with `_score` and `_score_details` (BM25/dense/fused/reranked) per result for transparency (Meilisearch `_rankingScoreDetails` pattern). Enforces API-key scope to the collection and rate limit.

**Testing:**
- `Integration: POST search with valid key → 200, results with score details`.
- `Integration: key not scoped to collection → 403`.
- `Integration: malformed filters → 422 Problem Details`.
- `E2E: ingest corpus then search returns expected top document`.

### Definition of Done
Hybrid search returns correctly fused, reranked, ACL-filtered results under ~1s on a small corpus; every signal score is queryable in `query_results`; endpoint appears in OpenAPI.

---

## Phase 5: RAG Answer Synthesis with Citations

### Purpose
Layer LLM answer synthesis on top of retrieval: pass top passages to an LLM and return a grounded answer with inline citations mapped back to source chunks. This is a must-have differentiator and completes the MVP user experience.

### Tasks

#### 5.1 — Citation-grounded prompt and parser

**What:** Prompt template that forces numbered citations and a parser that maps them to chunks.

**Design:**
- System prompt (cached): instruct the model to answer only from the numbered context passages, cite with `[n]` markers referencing passage numbers, and say "I don't have enough information" if the context is insufficient (zero-result recovery).
- User prompt structure:
  ```
  Question: {query}
  Context passages:
  [1] (source: {title}) {chunk_text}
  [2] (source: {title}) {chunk_text}
  ...
  Answer with inline [n] citations.
  ```
- Parser extracts `[n]` markers, maps each to the `chunk_id`/`document_id` of passage n, produces the `citations` JSON structure used by `answers.citations`, and sets `query_results.was_cited = TRUE` for cited chunks.

**Testing:**
- `Unit: answer "X [1] and Y [2]." with 2 passages → 2 citations referencing correct chunk_ids`.
- `Unit: citation [3] when only 2 passages → dropped + warning (no crash)`.
- `Unit: answer with no markers → empty citations, faithfulness flagged for review`.

#### 5.2 — Answer synthesis in the pipeline

**What:** Extend the pipeline to optionally generate an answer.

**Design:**
- `SearchRequest.include_answer: bool = False`. When true, after reranking, take top-N passages, call `LLMProvider.complete`, parse citations, persist an `answers` row (text, model, citations, token counts, `generation_ms`). If retrieval was empty, return a zero-result-recovery message and skip the LLM call (or, configurably, answer from model knowledge with a clear "not from your corpus" disclaimer).

**Testing:**
- `Integration (mocked LLM): include_answer=True → answers row persisted, citations link to retrieved chunks, was_cited set`.
- `Integration: empty retrieval → graceful "not enough information" answer, no LLM call by default`.
- `Unit: timing.answer_ms recorded`.

#### 5.3 — Answer/search-with-answer API

**What:** Expose answer synthesis.

**Design:**
- Same `POST /v1/collections/{cid}/search` with `include_answer=true` returns `answer` block: `{text, citations:[{n, chunk_id, document_id, document_title, source_url, cited_text}], model, faithfulness?}`.
- Streaming variant `POST .../search/stream` (SSE) emitting results first, then answer tokens.

**Testing:**
- `Integration: search include_answer=true → 200 with answer + citations`.
- `E2E: ingest doc, ask question whose answer is in the doc → answer cites that document`.
- `Integration (SSE): stream emits results event then answer token events then done`.

### Definition of Done
Answers are grounded, citations resolve to real chunks, zero-result recovery is graceful, and RAGAS-ready metrics fields exist on `answers`.

---

## Phase 6: Multi-Tenancy, API Keys, Auth, and Rate Limiting

### Purpose
Make the platform safe to expose: scoped API keys, document-level access control enforced at query time, OAuth 2.1 dashboard login, and per-key rate limiting. Aligns with OWASP API Security Top 10 and GDPR access requirements.

### Tasks

#### 6.1 — API key lifecycle

**What:** Create, hash, verify, and scope API keys.

**Design:**
```python
def generate_key() -> tuple[str, str, str]:  # (full_key "srch_...", key_hash, key_prefix)
def verify_key(presented: str, key_hash: str) -> bool:   # constant-time
```
- Store only `key_hash` (Argon2id) + `key_prefix`. `scopes` ⊆ {`search`,`index`,`admin`}; `collection_ids` restricts to listed collections (BOLA prevention via org_id + collection scoping). Endpoints: `POST/GET/DELETE /v1/keys`.

**Testing:**
- `Unit: generate_key → verify_key true for full key, false for tampered`.
- `Unit: only prefix + hash stored, never the raw key`.
- `Integration: search with index-only key → 403; admin endpoint with search key → 403`.

#### 6.2 — Auth dependency + access enforcement

**What:** FastAPI dependency resolving the key, org, scopes, and ACL groups; enforced on every request.

**Design:**
- `get_identity()` parses `Authorization: Bearer srch_...`, looks up active key, checks expiry/collection scope, updates `last_used_at`, returns `Identity{org_id, key_id, scopes, acl_groups}`. All data queries are filtered by `org_id` (tenant isolation). Search applies `acl_groups` to index filters (Phase 4.2).

**Testing:**
- `Integration: expired key → 401; inactive → 401; wrong collection → 403`.
- `Integration: org A key cannot read org B collection (404, not 403, to avoid existence leak)`.
- `Integration: user lacking acl_group cannot retrieve restricted document`.

#### 6.3 — Rate limiting

**What:** Per-key RPM limit backed by Redis.

**Design:**
- Sliding-window counter keyed `rl:{key_id}:{minute}`; limit from `api_keys.rate_limit_rpm`. Over limit → `429` with `Retry-After` and `RateLimit-*` headers.

**Testing:**
- `Integration: N+1 requests within a minute at limit N → last is 429 with Retry-After`.
- `Unit: window rolls over, counter resets`.

#### 6.4 — Dashboard OAuth 2.1 / OIDC login

**What:** Human login for the dashboard.

**Design:**
- OAuth 2.1 authorization-code + PKCE (RFC 9700) against a configurable OIDC provider; session cookie (HttpOnly, SameSite=Lax). Maps OIDC identity to a `users` row + role. Dashboard endpoints require a session, not an API key.

**Testing:**
- `Integration (mocked OIDC): callback with valid code+verifier → session established, user upserted`.
- `Integration: PKCE verifier mismatch → auth rejected`.

### Definition of Done
No endpoint is reachable without a valid key/session; tenant + ACL isolation verified by tests; rate limiting active; OWASP Top 10 checklist reviewed.

---

## Phase 7: Collections & Connector Framework (Bring-Your-Own-Corpus)

### Purpose
Let teams manage collections and ingest from existing systems without migration. Connectors run scheduled syncs that create/update/delete documents, reusing the Phase 3 ingestion pipeline.

### Tasks

#### 7.1 — Collection management API

**What:** CRUD for collections including embedding/rerank/llm/chunking/fusion config.

**Design:**
- `POST/GET/PATCH/DELETE /v1/collections`. On create, provision the OpenSearch index and Qdrant collection (Phase 2). Validate `embedding_dimensions` against the chosen provider; changing `embedding_model` after documents exist requires an explicit reindex flag.

**Testing:**
- `Integration: create collection → OpenSearch index + Qdrant collection provisioned`.
- `Integration: PATCH embedding_model without reindex flag on populated collection → 409`.
- `Unit: dimension mismatch → 422`.

#### 7.2 — Connector interface + sync task

**What:** Pluggable connectors and a scheduled sync.

**Design:**
```python
class Connector(Protocol):
    async def list_documents(self, since: datetime | None) -> AsyncIterator[SourceDoc]: ...
class SourceDoc:  # external_id, title, source_url, content_bytes, content_type, metadata, acl_groups
```
- `sync_connector(connector_id)` Celery task: diff source vs. existing `documents` by `external_id` → enqueue `ingest_document` for new/changed, soft-delete removed. Records `sync_started`/`sync_completed`/`sync_failed` to `audit_log`; updates `connectors.status`, `last_sync_at`. Celery beat reads `connectors.sync_schedule` (cron).

**Testing:**
- `Integration (file_upload + S3 mock): sync adds new docs, updates changed (by external_id), soft-deletes removed`.
- `Integration: sync failure → connector status error, error_message set, retried`.
- `Unit: cron schedule parsed and next-run computed`.

#### 7.3 — MVP connectors

**What:** `file_upload`, `s3`, and `confluence` connectors.

**Design:** Each implements `Connector`; config from `connectors.config_json` (e.g. S3 `{bucket, prefix}`, Confluence `{base_url, space_key, auth_ref}`). Secrets referenced indirectly (`vault://` / env), never stored raw.

**Testing:**
- `Integration (mocked S3): lists objects under prefix as SourceDocs`.
- `Integration (mocked Confluence API): paginates space pages into SourceDocs with source_url`.

### Definition of Done
A connector can be configured, runs on schedule, and keeps a collection in sync incrementally; failures are observable.

---

## Phase 8: Query Analytics & Evaluation Harness

### Purpose
Surface the differentiating analytics: zero-result and low-confidence queries, latency breakdowns, ranking-signal analysis, and a benchmark harness exposing NDCG@k, recall@k, MRR (BEIR/MTEB-aligned) and RAGAS faithfulness/relevance.

### Tasks

#### 8.1 — Analytics aggregation API

**What:** Endpoints powering the dashboard.

**Design:**
- `GET /v1/collections/{cid}/analytics/queries?from&to` → totals, zero-result rate, latency percentiles (retrieval/rerank/answer/total), query-type breakdown — SQL over the partitioned `queries` table.
- `GET .../analytics/zero-results` → top zero-result `query_text` with counts (the `idx_queries_no_results` partial index).
- `GET .../analytics/answers` → faithfulness/relevance distribution from `answers`.

**Testing:**
- `Integration: seed queries incl. zero-result rows → zero-result endpoint returns them ranked by count`.
- `Integration: latency percentiles computed correctly from seeded timings`.
- `Integration: from/to outside range → empty, 200`.

#### 8.2 — Evaluation metrics

**What:** Retrieval-quality metrics.

**Design:**
```python
def ndcg_at_k(ranked_ids: list[UUID], relevant: dict[UUID, float], k: int) -> float: ...
def recall_at_k(ranked_ids: list[UUID], relevant: set[UUID], k: int) -> float: ...
def mrr(ranked_ids: list[UUID], relevant: set[UUID]) -> float: ...
```

**Testing:**
- `Unit: perfect ranking → NDCG@10 = 1.0`.
- `Unit: recall@5 with 2 of 4 relevant in top-5 → 0.5`.
- `Unit: first relevant at rank 3 → MRR = 1/3`.
- `Unit: known textbook example matches expected NDCG to 4 dp`.

#### 8.3 — Evaluation runner + RAGAS

**What:** Run a labelled query set against a collection and persist results.

**Design:**
- `run_evaluation(collection_id, labelled_set)` executes each query through the real pipeline, computes retrieval metrics vs. labels and (for RAG) RAGAS faithfulness/context-relevance/answer-relevance, writes an `evaluations` row with `config_snapshot`. `POST /v1/collections/{cid}/evaluations`, `GET .../evaluations`.

**Testing:**
- `Integration (mocked RAGAS LLM): run eval on fixture labelled set → evaluations row with NDCG/recall/MRR + faithfulness, status completed`.
- `Integration: config_snapshot captures embedding/rerank/fusion config at run time`.
- `Fixture: small BEIR-style set produces stable metrics across runs`.

### Definition of Done
Dashboard analytics endpoints return correct aggregates; an evaluation run produces persisted, comparable metrics; metric functions match textbook values.

---

## Phase 9: SDKs, MCP Server, and OpenAPI

### Purpose
Deliver the integration surface: a frozen OpenAPI 3.1 contract, Python + JavaScript SDKs generated from it, and an MCP server so AI agents (Claude, Cursor) can call search and answer as tools.

### Tasks

#### 9.1 — OpenAPI 3.1 export + CI check

**What:** Export and snapshot the spec.

**Design:** `scripts/export_openapi.py` dumps FastAPI's schema to `openapi/openapi.json`; CI fails if the committed spec drifts from the live app. Tag operations, document auth scheme (bearer API key), and error model (Problem Details, RFC 9457).

**Testing:**
- `Unit: exported spec is OpenAPI 3.1.0, validates against the meta-schema`.
- `CI: live schema == committed openapi.json`.

#### 9.2 — Python SDK

**What:** Ergonomic Python client.

**Design:** Thin client over the REST API: `Client(base_url, api_key)`, methods `create_collection`, `upload_document`, `search(query, include_answer=...)`, `answer(...)`, returning typed Pydantic models. Sync + async variants.

**Testing:**
- `Integration (against test server): client.search returns typed results`.
- `Unit (mocked httpx): auth header set, 4xx mapped to typed exceptions`.

#### 9.3 — JavaScript/TypeScript SDK

**What:** TS client mirroring the Python SDK.

**Design:** Types generated from `openapi.json`; `fetch`-based; ESM + CJS builds. Same method surface.

**Testing:**
- `Integration: TS client search round-trips against test server`.
- `Unit: generated types compile; error responses typed`.

#### 9.4 — MCP server

**What:** Expose search + answer as MCP tools (2025-11-25 spec, JSON-RPC 2.0).

**Design:** Tools: `search_corpus(collection, query, top_k, filters)` and `answer_question(collection, question)`. Auth via API key in the MCP server config; scopes/ACL enforced exactly as the REST path. Each tool returns results with citations as MCP resources.

**Testing:**
- `Integration (MCP client harness): list_tools returns search_corpus + answer_question with JSON schemas`.
- `Integration: call_tool search_corpus → results; answer_question → answer with citations`.
- `Integration: unauthorised collection → tool error, not data leak`.

### Definition of Done
Spec is frozen and drift-checked; both SDKs pass integration tests against a live server; MCP server is callable by an MCP client with the same auth/ACL guarantees.

---

## Phase 10: Dashboard, Packaging, and Deployment

### Purpose
Ship the operator-facing UI and a one-command self-hosted deployment. After this phase a user can `docker compose up`, log in, create a collection, ingest documents, run searches in a playground, and view analytics.

### Tasks

#### 10.1 — Dashboard UI

**What:** Next.js app for collections, documents, search playground, analytics, and keys.

**Design:**
- Pages: Collections (list/create/config), Documents (upload, status, list), Search Playground (query + filters → results with score details + answer), Analytics (zero-result table, latency charts, answer-quality distribution), API Keys (create/revoke with scopes), Connectors (configure/sync status), Evaluations (runs + metric comparison). shadcn/ui + Tailwind; charts via Recharts. Auth via Phase 6.4 OIDC session.

**Testing:**
- `E2E (Playwright): log in → create collection → upload doc → wait indexed → search returns result with score details`.
- `E2E: analytics page renders zero-result table from seeded data`.
- `Component: search-result card shows per-signal score breakdown`.

#### 10.2 — Docker images + compose

**What:** Production-ish container setup.

**Design:** Multi-stage Dockerfile (api, worker share image; dashboard separate). `docker-compose.yml` wires api, worker, beat, postgres, opensearch, qdrant, redis, minio, dashboard with healthchecks and a `migrate` init step. `.env.example` documents every variable.

**Testing:**
- `E2E (compose up in CI): stack healthy, /healthz green, smoke ingest+search succeeds`.
- `CI: docker build succeeds for api and dashboard images`.

#### 10.3 — Docs and quickstart

**What:** README quickstart + API usage + self-host guide.

**Design:** `docker compose up` → seed org/key script → curl + SDK examples for ingest and search; configuration reference table; security notes (OWASP, GDPR access control).

**Testing:**
- `Manual/CI: quickstart commands run verbatim on a clean checkout and succeed`.

### Definition of Done
`docker compose up` yields a working stack; the documented quickstart succeeds end-to-end; dashboard E2E flow passes; images build in CI.

---

## Phase 11 (v1.1+): Sparse Vectors, GraphRAG, Multimodal (Backlog)

### Purpose
Differentiating extensions beyond MVP. Each is additive and gated behind the stable interfaces above.

### Tasks (design-level, to be expanded when scheduled)

#### 11.1 — Sparse vectors (SPLADE++)
Add a `sparse` named vector to Qdrant collections and a `sparse_score` into fusion. Provider `SpladeProvider` produces sparse vectors; fusion weights extend to `{bm25, dense, sparse}` (already supported by `query_results.sparse_score`). **Testing:** sparse-only retrieval recall on a fixture set; three-way RRF ordering.

#### 11.2 — GraphRAG
Build an entity/relation graph from indexed chunks; multi-hop queries traverse the graph to assemble context spanning documents. **Testing:** a multi-hop question answerable only by joining two documents returns a correct, cited answer.

#### 11.3 — Multimodal index
Image/audio-transcript chunks embedded with a multimodal model into the same collection (named vectors). **Testing:** image-caption query retrieves the matching image chunk.

#### 11.4 — Sentence-level citation grounding
Map each generated sentence to its supporting passage span, not just chunk-level. **Testing:** each answer sentence carries a span citation; uncited sentences flagged.

### Definition of Done
Each feature ships behind a collection-level flag without breaking the MVP retrieval path or schema.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Data Layer        ─── required by everything
    │
Phase 2: Index Backends & Providers     ─── requires P1
    │
Phase 3: Ingestion Pipeline             ─── requires P2
    │
Phase 4: Hybrid Retrieval & Reranking   ─── requires P3   (CORE VALUE)
    │
    ├── Phase 5: RAG Answer Synthesis    ─── requires P4
    │
    └── Phase 6: Multi-Tenancy & Auth    ─── requires P4 (can parallel with P5)
             │
             ├── Phase 7: Collections & Connectors  ─── requires P6 (can parallel with P8)
             ├── Phase 8: Analytics & Evaluation    ─── requires P4 + P5 (can parallel with P7)
             └── Phase 9: SDKs / MCP / OpenAPI       ─── requires stable P4–P6 API (can parallel with P7, P8)
                      │
                  Phase 10: Dashboard & Deployment   ─── requires P6–P9
                      │
                  Phase 11: v1.1+ Backlog            ─── requires P10
```

**Parallelism opportunities**
- After Phase 4: Phases 5 and 6 can proceed concurrently.
- After Phase 6: Phases 7, 8, and 9 can be developed concurrently by separate contributors.
- Phase 11 items are mutually independent and can each be picked up on their own.

---

## Definition of Done (per phase)

Every phase must satisfy all of the following before it is considered complete:

1. All tasks implemented.
2. All unit and integration tests pass (`pytest`); testcontainers-backed integration tests included where the phase touches Postgres/OpenSearch/Qdrant/Redis/MinIO.
3. `ruff check` and `ruff format --check` pass.
4. `mypy src` (strict) passes with zero errors.
5. `docker build` succeeds and `docker compose up` brings up the phase's dependencies healthily.
6. The feature works end-to-end (manual or E2E test demonstrating it).
7. New configuration options are added to `Settings` and documented in `.env.example`.
8. New API endpoints appear in the exported `openapi/openapi.json` (drift check passes).
9. Database changes have an Alembic migration that upgrades and downgrades cleanly.
10. Security-affecting changes are checked against the OWASP API Security Top 10; tenant + ACL isolation has explicit tests.
```
