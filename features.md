# AI-Powered Search Engine — Feature & Functionality Survey

> Candidate #353 · Researched: 2026-05-04

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Algolia NeuralSearch | SaaS / Managed | Commercial (Elevate tier, $50K+/yr) | https://www.algolia.com/products/features/neuralsearch |
| Elasticsearch | Self-hosted / Managed Cloud | Elastic Licence 2 / SSPL | https://www.elastic.co |
| OpenSearch | Self-hosted / Managed Cloud | Apache 2.0 | https://opensearch.org |
| Meilisearch | Self-hosted / Managed Cloud | SSPL v1 (self-host free) | https://www.meilisearch.com |
| Typesense | Self-hosted / Managed Cloud | GPL-3.0 (self-host free) | https://typesense.org |
| Weaviate | Self-hosted / Managed Cloud | BSD-3-Clause | https://weaviate.io |
| Qdrant | Self-hosted / Managed Cloud | Apache 2.0 | https://qdrant.tech |
| Pinecone | SaaS | Commercial (serverless billing) | https://www.pinecone.io |
| Perplexity Sonar / Search API | SaaS | Commercial ($5/1K requests) | https://www.perplexity.ai/api-platform |
| Azure AI Search | Managed Cloud | Commercial | https://learn.microsoft.com/azure/search |
| Cohere Embed + Rerank | SaaS (AI models) | Commercial | https://cohere.com |
| OpenAI Responses API (file search) | SaaS | Commercial | https://platform.openai.com/docs/guides/retrieval |

---

## Feature Analysis by Solution

### Algolia NeuralSearch

**Core features**
- Hybrid search combining keyword (inverted index) and neural vector search in a single API call
- Neural hashing engine compresses search vectors to 1/10th RAM footprint
- Custom ranking rules and query-level merchandising actions
- Typo tolerance and synonym management
- Faceted navigation and filtering
- AI-powered personalisation based on user behaviour signals
- Smart Groups and AI Collections for catalogue merchandising

**Differentiating features**
- NeuralSearch runs both keyword and vector paths in parallel on every query with sub-millisecond latency
- Neural hashing instead of raw HNSW — extremely efficient RAM utilisation
- Mature merchandising and A/B testing toolset (>10 years in production)

**UX patterns**
- InstantSearch UI component libraries for React, Vue, Angular, vanilla JS
- Query-rules dashboard for non-technical merchandisers
- Onboarding wizard + guided index configuration

**Integration points**
- REST and GraphQL APIs; official SDKs for JS, Python, PHP, Ruby, Go, Swift, Kotlin, .NET
- Shopify, Magento, Salesforce Commerce Cloud connectors
- AWS Marketplace listing

**Known gaps**
- NeuralSearch locked to the Elevate tier ($50K+/yr) — inaccessible to SMBs
- Limited self-hosting option (managed-only)
- Vector search not accessible on free or Grow plans
- Complex pricing model with many add-ons

**Licence / IP notes**
- Fully proprietary; NeuralSearch is a patented neural hashing technique

---

### Elasticsearch

**Core features**
- Full-text search on Apache Lucene with BM25 scoring
- Dense vector search via HNSW (native Lucene)
- Sparse vector retrieval with built-in ELSER and E5 models
- Better Binary Quantization (BBQ) reduces vector memory by 95%+
- Aggregations, analytics, and log search (ELK stack)
- Role-based access control (RBAC) — Platinum tier required for most security features
- Semantic reranking via Elastic Learned Sparse EncodeR (ELSER)

**Differentiating features**
- BBQ quantization (default for ≥384-dimension vectors in ES 9.1) — memory efficiency leader
- Deep analytics and anomaly detection via ML nodes
- Cross-cluster replication for geo-distributed deployments

**UX patterns**
- Kibana dashboard for index management and query testing
- Dev Tools console with autocomplete for REST calls
- Progressive disclosure: basic queries simple; advanced ML features require configuration

**Integration points**
- REST API with official OpenAPI 3.x spec (github.com/elastic/elasticsearch-specification)
- Official SDKs: Java, Python, Go, .NET, Ruby, PHP, JavaScript
- Logstash, Beats, and OpenTelemetry data ingestion pipelines
- LangChain, LlamaIndex native integrations

**Known gaps**
- Security features gated behind paid Platinum/Enterprise tiers
- Managed-only on Elastic Cloud (no AWS/GCP native managed option)
- Licensing complexity (SSPL/Elastic Licence split) deters enterprise legal teams
- Higher operational complexity versus purpose-built vector databases

**Licence / IP notes**
- Elastic Licence 2.0 and SSPL for server code; Elasticsearch clients are Apache 2.0
- SSPL restricts hosting-as-a-service without Elastic licence

---

### OpenSearch

**Core features**
- Fork of Elasticsearch 7.10, Apache 2.0 licensed
- Full-text BM25 search on Lucene
- Vector search with HNSW via k-NN plugin
- Neural search pipeline for semantic and hybrid search
- Multimodal embedding support (text, image) added in OpenSearch 3.2
- Agentic AI flows in 3.2+
- All security features included at no extra cost (RBAC, field-level security, audit logging, encryption at rest)

**Differentiating features**
- Apache 2.0 licence enables full commercial self-hosting without restrictions
- 400+ member OpenSearch Software Foundation (AWS, SAP, Capital One, Bloomberg, Uber)
- Multiple competing managed providers (AWS, Aiven, Instaclustr) driving lower prices

**UX patterns**
- OpenSearch Dashboards (Kibana fork) for index and query management
- REST API identical to Elasticsearch for easy migration

**Integration points**
- REST API with OpenAPI 3.1.0 spec (github.com/opensearch-project/opensearch-api-specification)
- SDKs: Java, Python, Go, .NET, Ruby, PHP, JavaScript
- AWS native managed service with IAM integration

**Known gaps**
- Lags Elasticsearch on some cutting-edge ML/quantization features
- Smaller ecosystem of commercial integrations vs. Elasticsearch

**Licence / IP notes**
- Apache 2.0 — fully open, no hosting restrictions; no patent concerns flagged

---

### Meilisearch

**Core features**
- Hybrid search combining full-text BM25 and semantic vector search from a single API
- Conversational / natural language search powered by LLM integration
- Typo tolerance and language-agnostic tokenisation
- Faceted filtering, sorting, geo-search
- Semantic reranking
- Multi-tenancy with per-tenant API key scoping
- Fine-grained API key permissions
- Real-time indexing

**Differentiating features**
- Single binary deployment — trivial to self-host or embed
- Conversational search as a first-class feature (LLM answer synthesis)
- `_rankingScore` and `_rankingScoreDetails` fields expose relevance internals per result
- Placeholder search (returns all documents on empty query)

**UX patterns**
- InstantMeilisearch UI library for fast frontend integration
- Clear, well-structured REST specification (specs.meilisearch.dev)
- Simple index-and-go onboarding with sensible defaults

**Integration points**
- REST API; official SDKs: JavaScript, Python, Ruby, Go, PHP, Rust, Java, Swift, Dart, C#
- LangChain, LlamaIndex, and Haystack integrations
- Meilisearch Cloud (managed) or self-hosted binary

**Known gaps**
- SSPL licence restricts SaaS re-hosting
- Less mature enterprise security vs. Elasticsearch
- No built-in access control at document/field level

**Licence / IP notes**
- SSPL v1 — free for self-hosting; cannot offer Meilisearch-as-a-service without licence

---

### Typesense

**Core features**
- In-memory search engine written in C++ (extremely fast, low latency)
- Hybrid search combining keyword and semantic search with Rank Fusion
- Automatic embedding generation via built-in S-BERT, E5 models or OpenAI/PaLM API
- Configurable fusion weight (default: 0.7 keyword / 0.3 vector)
- Typo-tolerant fuzzy search
- Facets, filters, and custom sorting
- Geosearch

**Differentiating features**
- C++ memory-mapped architecture: fastest raw query latency benchmark among open-source engines
- Auto-embedding removes need for external embedding pipeline
- Predictable Typesense Cloud pricing (cluster-based, not usage-based)

**UX patterns**
- Instant-search UI via typesense-instantsearch-adapter
- Simple CRUD JSON API with clear defaults
- Typesense Cloud dashboard for cluster management

**Integration points**
- REST API; SDKs: JavaScript, Python, PHP, Ruby, Go, Java, Dart, C#, Swift
- Docusaurus, Gatsby, Hugo, Jekyll static-site search plugins
- LangChain and LlamaIndex integrations

**Known gaps**
- GPL-3.0 licence may require copyleft compliance in some enterprise contexts
- Not designed for log analytics or complex aggregation use cases
- Less mature than Elasticsearch for large-scale distributed deployments

**Licence / IP notes**
- GPL-3.0 for server code; client SDKs are Apache 2.0 / MIT
- GPL obligations apply if distributing modified server binaries

---

### Weaviate

**Core features**
- Vector database with built-in keyword (BM25), vector, and hybrid search
- Parallel execution model for simultaneous BM25 + vector search
- `relativeScoreFusion` preserving original score distributions (vs. rank-only fusion)
- Module system for pluggable vectorizers (OpenAI, Cohere, HuggingFace, etc.)
- Multimodal embeddings (text, image, audio) in the same collection
- Generative search (RAG) built in — retrieves and generates in one API call
- Knowledge graph / object relationships between collections

**Differentiating features**
- `relativeScoreFusion` — retains distance/score nuance, not just rank order
- Modular vectorizer architecture: swap embedding models without schema change
- 92% recall at 150ms for 500M vectors (2026 benchmark)
- GraphQL + gRPC + REST API trio with gRPC default for performance in v4 clients

**UX patterns**
- Weaviate Console (cloud dashboard) for collection management and query testing
- GraphQL explorer for ad-hoc queries
- Python v4+ and TypeScript v3+ clients auto-select gRPC for performance

**Integration points**
- GraphQL, REST, and gRPC APIs; SDKs: Python, TypeScript/JS, Go, Java
- Official integrations: OpenAI, Cohere, HuggingFace, Anthropic, Google Vertex AI
- Weaviate Cloud Services (WCS) managed deployment

**Known gaps**
- GraphQL query syntax has a steeper learning curve than REST-only engines
- Modular architecture adds configuration overhead vs. simpler engines
- Relatively expensive managed tier for large datasets

**Licence / IP notes**
- BSD-3-Clause — permissive, no hosting restrictions; no patent concerns flagged

---

### Qdrant

**Core features**
- Vector database optimised for fast filtering and ANN search
- Hybrid search with dense + sparse vectors (BM25, SPLADE++, miniCOIL)
- Query API with nested prefetch and fusion (RRF and custom)
- Advanced quantization (scalar, product, binary) for memory efficiency
- Payload-based filtering with structured metadata
- Snapshot backups and distributed sharding
- On-disk indexing option for large collections

**Differentiating features**
- Best-in-class filtering performance — predicate pushdown into HNSW graph
- Nested prefetch: multi-stage retrieval pipelines defined server-side
- Support for multiple named vectors per data point (e.g., title + body + image)

**UX patterns**
- Qdrant Web UI for collection browsing and query inspection
- Intuitive REST JSON API with comprehensive OpenAPI spec
- FastEmbed library for zero-config embedding generation

**Integration points**
- REST and gRPC APIs; SDKs: Python, JavaScript/TypeScript, Rust, Go, Java
- LangChain, LlamaIndex, Haystack native vector store integrations
- Qdrant Cloud managed service; on-premise Docker/Kubernetes deployment

**Known gaps**
- Not a full-text search engine — BM25 via sparse vectors is functional but less mature than Lucene
- Fewer UI tooling options vs. Elasticsearch/Kibana
- Smaller managed cloud footprint vs. Pinecone

**Licence / IP notes**
- Apache 2.0 — fully permissive; no hosting restrictions; no patent concerns flagged

---

### Pinecone

**Core features**
- Serverless vector database (no pod management as of 2026)
- Dense and sparse vector support for hybrid search
- Integrated inference: embedding and reranking models built in
- Metadata filtering with structured predicates
- Namespaces for multi-tenant data isolation
- Async Python SDK and gRPC support

**Differentiating features**
- Fully managed serverless — zero infrastructure management
- Native embedding generation removes external embedding pipeline dependency
- Billing on read/write units and storage — no idle compute charge

**UX patterns**
- Pinecone Console for index management and query testing
- Quick-start notebooks and guided tutorials
- Minimal configuration to get vector search running

**Integration points**
- REST API; SDKs: Python, JavaScript/TypeScript, Java, Go
- LangChain, LlamaIndex, Haystack integrations
- Cohere Embed + Rerank native integration

**Known gaps**
- Fully proprietary — no self-hosting option
- Less flexible for complex retrieval pipeline customisation vs. Qdrant or Weaviate
- Cost can escalate significantly at high query volumes

**Licence / IP notes**
- Proprietary SaaS; no open-source release; API client SDKs are MIT licensed

---

### Perplexity Sonar / Search API

**Core features**
- Real-time web search over 200B+ indexed URLs
- Sonar model family: Sonar, Sonar Pro, Sonar Reasoning, Sonar Deep Research
- Answer synthesis with inline citations on every response
- Domain allow/deny list filtering (up to 20 domains per request)
- Date range filtering and regional ISO country code filtering
- Multi-query bundling (up to 5 queries per API call)
- OpenAI-compatible chat completion interface

**Differentiating features**
- Live web grounding — not a static index; results reflect the current web
- Chain-of-thought answer synthesis (Sonar Reasoning tier)
- Deep Research tier for multi-step, multi-source report generation
- Search SDK + open-source search_evals evaluation framework

**UX patterns**
- Perplexity.ai consumer product as reference implementation
- Minimal API surface (drop-in for OpenAI chat completions)
- Copilot-style conversational search UX

**Integration points**
- REST API (OpenAI-compatible); Python and JS SDKs
- $5/1K search requests pricing
- Developer console at docs.perplexity.ai

**Known gaps**
- No private corpus indexing — web-only search
- No self-hosting option
- Limited structured output / faceted filtering for enterprise use cases

**Licence / IP notes**
- Proprietary SaaS; client SDKs are open-source MIT

---

### Azure AI Search

**Core features**
- Hybrid search combining dense vector and BM25 full-text in a single query
- Semantic reranking layer (cross-encoder models) on top of hybrid retrieval
- AI enrichment pipelines (OCR, entity extraction, key phrase extraction)
- Knowledge store for persisting enriched data
- Integrated role-based access control via Azure AD
- Skillsets for document cracking and chunking

**Differentiating features**
- Deep Azure ecosystem integration (Azure OpenAI, Azure Blob, Azure Cosmos DB)
- Semantic ranker: Microsoft-trained cross-encoder re-scores top-k results
- Enterprise compliance: SOC 2, ISO 27001, GDPR, HIPAA-aligned

**UX patterns**
- Azure Portal for index management and search explorer
- Import Data wizard for guided pipeline setup
- Azure AI Studio integration for RAG chat-over-documents patterns

**Integration points**
- REST API with OpenAPI spec; SDKs: Python, .NET, Java, JavaScript
- Azure OpenAI, Azure Cognitive Services integrations
- LangChain, LlamaIndex, Semantic Kernel integrations

**Known gaps**
- Azure-only deployment — no portability to other clouds
- Costs can be significant at scale for semantic ranker usage
- Less flexibility for custom ranking vs. Elasticsearch

**Licence / IP notes**
- Proprietary Microsoft managed service; client SDKs are MIT licensed

---

### Cohere Embed + Rerank

**Core features**
- Embed: multilingual text embedding API (100+ languages)
- Rerank 4.0 (Pro and Fast variants): cross-encoder reranking for any retrieved result set
- Relevance scores normalised [0, 1] per document
- Up to 1,000 documents per rerank request
- Compression embeddings (int8, binary) for cost-efficient vector storage
- Command R+ and Command A models for RAG answer generation

**Differentiating features**
- Model-agnostic reranker — works on top of any retrieval system (BM25, vector, hybrid)
- One API call to improve relevance of results from any source
- Rerank 3.5 available in Amazon Bedrock for AWS-native deployment

**UX patterns**
- Simple two-step pattern: embed → retrieve → rerank
- Cohere Playground for interactive model testing
- LangChain and LlamaIndex retriever integrations

**Integration points**
- REST API; SDKs: Python, TypeScript, Go, Java
- Integrations: Elasticsearch, Weaviate, Pinecone, Qdrant, LangChain, LlamaIndex, Amazon Bedrock
- docs.cohere.com for full API reference

**Known gaps**
- Not a search engine — must pair with a retrieval system
- Pricing can add up when reranking large result sets at high query volume

**Licence / IP notes**
- Proprietary SaaS; client SDKs are Apache 2.0 / MIT

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Hybrid retrieval: BM25 keyword + dense vector search, merged via Reciprocal Rank Fusion (RRF)
- Typo tolerance and query normalisation
- Faceted filtering with structured metadata predicates
- REST API with JSON request/response and OpenAPI specification
- SDKs for Python and JavaScript at minimum
- Multi-tenant API key scoping for data isolation
- Real-time or near-real-time indexing
- Relevance score exposure per result

### Differentiating Features
- Semantic reranking (cross-encoder or LLM-based) on top of retrieval
- Sparse vector support (SPLADE++, BM25-in-vector-form) alongside dense vectors
- Built-in embedding generation (removing external pipeline dependency)
- Modular vectorizer architecture (swap embedding model without schema change)
- Conversational search / RAG answer synthesis with inline citations
- Advanced quantization (BBQ, int8, binary) for memory efficiency
- Multi-stage server-side retrieval pipelines (nested prefetch pattern)
- GraphQL or gRPC high-performance query interfaces

### Underserved Areas / Opportunities
- GraphRAG (knowledge-graph-augmented retrieval) for multi-hop question answering
- Document-level citation grounding (sentence-level provenance, not just chunk-level)
- Query analytics dashboards showing zero-result and low-relevance queries
- Bring-your-own-corpus without migration lock-in (connector-based indexing)
- Multimodal search in a single index (text, images, audio, tables)
- Access-control-aware retrieval (results filtered by user permissions at query time)
- Evaluation-in-the-loop (RAGAS-style metrics surfaced in developer UI)
- Lightweight embeddable binary for edge / on-device deployment

### AI-Augmentation Candidates
- Query rewriting and expansion — currently manual synonym lists; LLMs can auto-generate
- Chunking strategy selection — rule-based today; can be automated by understanding document structure
- Index quality scoring — identifying which documents degrade retrieval quality
- Automatic relevance tuning — replacing manual ranking rule configuration
- Zero-result recovery — generating answers from LLM knowledge when retrieval fails
- Personalisation signals — LLMs can infer intent from session context without explicit rules

---

## Legal & IP Summary

No patent issues were identified for the Apache 2.0 or BSD-3-Clause licensed components (OpenSearch, Qdrant, Weaviate). Meilisearch and Typesense use SSPL/GPL licences that restrict SaaS redistribution of the server binary but permit self-hosted and internal use. Elasticsearch's Elastic Licence 2.0 similarly restricts SaaS hosting. Algolia's NeuralSearch neural hashing is described as a proprietary technique and may be subject to trade-secret or patent protection; no public patent filing was confirmed during research. Cohere, Pinecone, Azure AI Search, and Perplexity are fully proprietary SaaS offerings. For an open-source AI-native search engine project, building on Apache 2.0 components (OpenSearch, Qdrant, FAISS) and Lucene-derived indexing avoids licence complications. Reciprocal Rank Fusion is an algorithm in the public domain (published in academic literature). The HNSW algorithm is published in IEEE Transactions on Pattern Analysis and Machine Intelligence and is not known to be patented.

---

## Recommended Feature Scope

**Must-have (MVP)**
- Hybrid retrieval combining BM25 full-text and dense vector search, merged with RRF
- Semantic reranking via cross-encoder model on top-k candidates
- RAG answer synthesis: pass top results to LLM and return cited answer
- Real-time document ingestion with chunking and embedding pipeline
- REST API with OpenAPI 3.1 spec and Python + JavaScript SDKs
- Multi-tenant API key scoping

**Should-have (v1.1)**
- Sparse vector support (SPLADE++ or BM25-as-sparse-vector) for hybrid precision
- Query analytics dashboard: zero-result queries, low-confidence answers
- Connector framework for ingesting from wikis, databases, and cloud storage
- Access-control-aware retrieval (document-level permission filtering)
- Evaluation suite exposing NDCG@k, recall@k, and answer faithfulness scores

**Nice-to-have (backlog)**
- GraphRAG: knowledge graph layer for multi-hop question answering
- Multimodal index (text + images + audio transcripts in unified search)
- Sentence-level citation grounding in generated answers
- Auto-tuned ranking using implicit feedback signals
- Embeddable binary mode for edge / on-device deployment
