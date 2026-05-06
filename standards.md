# Standards & API Reference

> Project: AI-Powered Search Engine · Generated: 2026-05-04

---

## Industry Standards & Specifications

### Algorithms & Information Retrieval

**BM25 (Best Matching 25)**
- No formal standards body publication; defined in academic literature by Robertson & Walker (1994), refined through TREC evaluations
- The de-facto industry standard scoring function for keyword/full-text retrieval; implemented in Apache Lucene (underpinning Elasticsearch, OpenSearch, and Solr)
- All production hybrid search systems pair BM25 with dense vector search; understanding BM25's term frequency and inverse document frequency parameters is foundational
- Reference: Robertson, S. & Walker, S. (1994). *Some simple effective approximations to the 2-Poisson model for probabilistic weighted retrieval.* SIGIR '94.

**HNSW (Hierarchical Navigable Small Worlds)**
- Published by Malkov & Yashunin in *IEEE Transactions on Pattern Analysis and Machine Intelligence* (2020); not patented
- The dominant approximate nearest-neighbour (ANN) graph algorithm for dense vector search; default index type in Qdrant, Weaviate, Elasticsearch, OpenSearch, and Milvus
- Reference: https://arxiv.org/abs/1603.09320

**Reciprocal Rank Fusion (RRF)**
- Defined by Cormack, Clarke & Buettcher (2009); public domain algorithm
- The standard method for merging ranked lists from BM25 and vector search without score normalisation; adopted by Azure AI Search, OpenSearch, Qdrant, and most hybrid retrieval systems
- Reference: Cormack, G.V., Clarke, C.L.A. & Buettcher, S. (2009). *Reciprocal rank fusion outperforms condorcet and individual rank learning methods.* SIGIR '09.

**SPLADE (Sparse Lexical and Expansion Model)**
- Proposed by Formal et al. (2021); open research; models published on HuggingFace
- Sparse vector representation enabling keyword-level interpretability alongside dense vectors; supported natively in Qdrant and as a pattern in other engines
- Reference: https://arxiv.org/abs/2107.05720

---

### Evaluation Benchmarks

**BEIR (Benchmarking Information Retrieval)**
- Open benchmark covering 18 heterogeneous IR datasets including MS MARCO, Natural Questions, TREC-COVID, and domain-specific corpora
- Zero-shot evaluation standard for retrieval models; nDCG@10 is the primary reported metric
- GitHub: https://github.com/beir-cellar/beir

**MTEB (Massive Text Embedding Benchmark)**
- HuggingFace hosted leaderboard covering 56+ tasks across retrieval, classification, clustering, and more; BEIR datasets are a subset
- The authoritative 2026 leaderboard for comparing embedding models (Gemini Embedding 2 leads retrieval as of April 2026)
- Leaderboard: https://huggingface.co/spaces/mteb/leaderboard

**TREC (Text REtrieval Conference)**
- Annual US NIST-organised evaluation initiative for information retrieval; the longest-running IR benchmark programme
- Establishes canonical test collections and evaluation methodology (MAP, NDCG, recall) still used by BEIR and MTEB
- Reference: https://trec.nist.gov

**RAGAS (Retrieval-Augmented Generation Assessment)**
- Open-source evaluation framework for RAG pipelines; measures answer faithfulness, context relevance, and answer relevance using LLM-as-judge
- GitHub: https://github.com/explodinggradients/ragas

---

### Data Model & API Specifications

**OpenAPI 3.1.0**
- IETF-aligned standard for describing HTTP REST APIs (JSON Schema vocabulary); maintained by the OpenAPI Initiative (Linux Foundation)
- Used by Elasticsearch (github.com/elastic/elasticsearch-specification), OpenSearch (github.com/opensearch-project/opensearch-api-specification), and Qdrant for their official API contracts
- Reference: https://spec.openapis.org/oas/v3.1.0

**JSON Schema (draft-2020-12)**
- IETF Internet-Draft; defines the vocabulary for annotating and validating JSON documents
- Underpins OpenAPI 3.1.0 request/response schema definitions and is used in Elasticsearch/OpenSearch index mapping validation
- Reference: https://json-schema.org/draft/2020-12

**JSON-LD (Linked Data)**
- W3C Recommendation; method of encoding linked data in JSON using an `@context`
- Relevant for search result enrichment and Schema.org structured metadata in indexed documents; used in OpenSearch (OGC) geo-search extensions
- Reference: https://www.w3.org/TR/json-ld11/

**Schema.org Structured Data**
- Community vocabulary for structured data on the web; supported by Google, Bing, and major search engines
- Relevant for enriching indexed content with semantic type annotations (`schema:Article`, `schema:Product`, `schema:Event`) to improve ranking signals
- Reference: https://schema.org

**OpenSearch (A9 / syndication standard)**
- XML-based search result syndication specification (distinct from the Apache OpenSearch project)
- Defines a standard format for publishing search results as Atom/RSS feeds; used in OGC spatial search APIs
- Reference: https://github.com/dewitt/opensearch

**Protocol Buffers (proto3) / gRPC**
- Google-maintained binary serialisation format and RPC framework
- Used by Weaviate (v4 client default), Qdrant, and Pinecone for high-performance query interfaces; substantially lower latency than JSON/REST at scale
- Reference: https://protobuf.dev / https://grpc.io

**JSON-RPC 2.0**
- Lightweight remote procedure call protocol encoded in JSON
- Underlies the Model Context Protocol (MCP) transport layer, enabling AI agents to call search tools over a standardised wire format
- Reference: https://www.jsonrpc.org/specification

---

### Model Context Protocol (MCP)

**Model Context Protocol (MCP) — 2025-11-25 Specification**
- Open standard introduced by Anthropic (November 2024); re-uses Language Server Protocol message-flow patterns over JSON-RPC 2.0 transport
- Standardises how LLM agents connect to external tools and data sources, including vector databases and search APIs as callable tools
- An AI-powered search engine exposing an MCP server allows AI agents and Claude to call its retrieval and answer-synthesis capabilities directly without custom integration code
- Specification: https://modelcontextprotocol.io/specification/2025-11-25
- Supported by: Claude (Anthropic), Cursor, OpenAI Agents SDK, Cloudflare Agents, Databricks, Red Hat

---

### Security & Authentication Standards

**OAuth 2.1 / RFC 9700**
- Consolidation of OAuth 2.0 (RFC 6749) security best-current-practices; mandates PKCE for all client types
- Standard for API authorisation; OWASP recommends OAuth 2.1 for all new API implementations
- Reference: https://oauth.net/2.1/ · https://datatracker.ietf.org/doc/rfc9700/

**OpenID Connect 1.0 (OIDC)**
- Identity layer on top of OAuth 2.0; standard for federated authentication in multi-tenant search APIs
- Reference: https://openid.net/connect/

**OWASP API Security Top 10 (2023 / 2026 update)**
- De-facto industry checklist for API security vulnerabilities; covers broken authentication, authorisation bypass, excessive data exposure, and rate limiting
- Critical for any search API exposed to external consumers
- Reference: https://owasp.org/API-Security/ · https://www.appsecmaster.net/blog/owasp-api-security-top-10-every-risk-explained/

**RFC 7617 — The Basic HTTP Authentication Scheme**
- Baseline HTTP auth standard; relevant for simple API key bearer token patterns used by Algolia, Meilisearch, and Typesense
- Reference: https://datatracker.ietf.org/doc/rfc7617/

**RFC 8288 — Web Linking**
- IETF standard for `Link` header relationships; relevant for HATEOAS-style pagination in search result APIs
- Reference: https://datatracker.ietf.org/doc/rfc8288/

**GDPR (EU Regulation 2016/679)**
- Mandates lawful processing of personal data; relevant when search indexes contain user-generated content or PII
- Access-control-aware retrieval must ensure users cannot retrieve documents beyond their data permissions
- Reference: https://gdpr-info.eu

**NIST AI Risk Management Framework (AI RMF 1.0)**
- US NIST framework for identifying and managing risk in AI systems including RAG pipelines
- Relevant for grounding answer faithfulness, hallucination management, and audit logging in AI search
- Reference: https://airc.nist.gov/RMF

---

## Similar Products — Developer Documentation & APIs

### Elasticsearch

- **Description:** Distributed search and analytics engine built on Apache Lucene; supports full-text BM25, dense/sparse vector search (HNSW, ELSER), aggregations, and ML node integration.
- **API Documentation:** https://www.elastic.co/docs/api/doc/elasticsearch/
- **OpenAPI Spec:** https://github.com/elastic/elasticsearch-specification
- **SDKs/Libraries:** Python (`elasticsearch`), JavaScript/TypeScript (`@elastic/elasticsearch`), Java, Go, .NET, Ruby, PHP
- **Developer Guide:** https://www.elastic.co/docs/reference/elasticsearch/rest-apis
- **Standards:** REST/JSON; OpenAPI 3.x; Lucene-based index format
- **Authentication:** API Key, Basic Auth, PKI certificates, Azure AD (via Elastic Cloud)

---

### OpenSearch

- **Description:** Apache 2.0 fork of Elasticsearch 7.10; full-text + vector search with agentic AI flows added in 3.2; all security features included at no cost.
- **API Documentation:** https://docs.opensearch.org/latest/
- **OpenAPI Spec:** https://opensearch-project.github.io/opensearch-api-specification/
- **SDKs/Libraries:** Python (`opensearch-py`), JavaScript (`@opensearch-project/opensearch`), Java, Go, Ruby, PHP
- **Developer Guide:** https://docs.opensearch.org/latest/tutorials/vector-search/neural-search-tutorial/
- **Standards:** REST/JSON; OpenAPI 3.1.0; Lucene-based index format
- **Authentication:** HTTP Basic, API Key, SAML, OpenID Connect, OAuth 2.0 (all features free)

---

### Meilisearch

- **Description:** Open-source, single-binary search engine with hybrid BM25 + semantic search and conversational LLM search; designed for developer simplicity.
- **API Documentation:** https://www.meilisearch.com/docs/getting_started/overview
- **API Specification:** https://specs.meilisearch.dev/specifications/text/0118-search-api.html
- **SDKs/Libraries:** JavaScript, Python, Ruby, Go, PHP, Rust, Java, Swift, Dart, C#
- **Developer Guide:** https://github.com/meilisearch/meilisearch (README and docs)
- **Standards:** REST/JSON
- **Authentication:** API Key (master key + scoped per-index keys)

---

### Typesense

- **Description:** C++ in-memory search engine; open-source alternative to Algolia with hybrid keyword + vector search and automatic embedding generation.
- **API Documentation:** https://typesense.org/docs/30.1/api/vector-search.html
- **Comparison Reference:** https://typesense.org/typesense-vs-algolia-vs-elasticsearch-vs-meilisearch/
- **SDKs/Libraries:** JavaScript, Python, PHP, Ruby, Go, Java, Dart, C#, Swift
- **Developer Guide:** https://typesense.org/docs/guide/semantic-search.html
- **Standards:** REST/JSON
- **Authentication:** API Key (`X-TYPESENSE-API-KEY` header)

---

### Weaviate

- **Description:** Open-source vector database with modular vectorizer architecture; supports BM25, vector, and hybrid search; generative search (RAG) built in; GraphQL + gRPC + REST APIs.
- **API Documentation:** https://docs.weaviate.io/weaviate/api
- **GraphQL Reference:** https://docs.weaviate.io/weaviate/api/graphql
- **SDKs/Libraries:** Python v4+, TypeScript/JavaScript v3+, Go, Java
- **Developer Guide:** https://weaviate.io/developers/weaviate/tutorials/query
- **Standards:** GraphQL; gRPC (proto3); REST/JSON; OpenAPI for REST admin endpoints
- **Authentication:** API Key, OIDC (OpenID Connect), Anonymous (development)

---

### Qdrant

- **Description:** Apache 2.0 vector database optimised for filtering and ANN search; supports dense + sparse vectors, nested prefetch pipelines, and multiple quantization formats.
- **API Documentation:** https://qdrant.tech/documentation/
- **Hybrid Search Guide:** https://qdrant.tech/documentation/search/hybrid-queries/
- **SDKs/Libraries:** Python, JavaScript/TypeScript, Rust, Go, Java
- **Developer Guide:** https://qdrant.tech/documentation/beginner-tutorials/hybrid-search-fastembed/
- **Standards:** REST/JSON (OpenAPI spec included); gRPC (proto3)
- **Authentication:** API Key; mTLS for on-premise deployments

---

### Pinecone

- **Description:** Fully managed serverless vector database; supports dense + sparse hybrid search with integrated embedding and reranking inference.
- **API Documentation:** https://docs.pinecone.io/reference/sdks/python/overview
- **SDKs/Libraries:** Python (`pinecone`), JavaScript/TypeScript, Java, Go
- **Developer Guide:** https://www.pinecone.io/ (getting started)
- **Standards:** REST/JSON; gRPC (optional via `pinecone[grpc]` extra)
- **Authentication:** API Key

---

### Perplexity Sonar / Search API

- **Description:** Real-time web search API over 200B+ URLs; returns LLM-synthesised answers with citations; OpenAI-compatible interface.
- **API Documentation:** https://docs.perplexity.ai/guides/search-quickstart
- **API Platform Overview:** https://www.perplexity.ai/api-platform
- **SDKs/Libraries:** OpenAI-compatible — any OpenAI SDK works; dedicated Search SDK also available
- **Developer Guide:** https://www.perplexity.ai/hub/blog/introducing-the-perplexity-search-api
- **Standards:** REST/JSON (OpenAI chat completion schema)
- **Authentication:** API Key (Bearer token)

---

### Azure AI Search

- **Description:** Microsoft managed search service with hybrid retrieval, semantic reranking, AI enrichment pipelines, and deep Azure ecosystem integration.
- **API Documentation:** https://learn.microsoft.com/en-us/azure/search/hybrid-search-overview
- **Semantic Ranking:** https://learn.microsoft.com/en-us/azure/search/semantic-search-overview
- **SDKs/Libraries:** Python (`azure-search-documents`), .NET, Java, JavaScript
- **Developer Guide:** https://learn.microsoft.com/en-us/azure/search/
- **Standards:** REST/JSON; OpenAPI spec available in Azure SDK GitHub
- **Authentication:** Azure AD (RBAC), API Key

---

### Cohere Embed + Rerank APIs

- **Description:** Embedding API (multilingual, 100+ languages) and cross-encoder reranking API; model-agnostic — plugs into any retrieval system.
- **API Documentation:** https://docs.cohere.com/reference/rerank · https://docs.cohere.com/docs/rerank-overview
- **Rerank Overview:** https://cohere.com/rerank
- **SDKs/Libraries:** Python (`cohere`), TypeScript, Go, Java
- **Developer Guide:** https://docs.cohere.com/docs/rag-with-cohere
- **Standards:** REST/JSON
- **Authentication:** API Key (Bearer token)

---

## Notes

- **MCP as search interface:** The Model Context Protocol (2025-11-25 spec) is rapidly becoming the standard integration layer for AI agents calling external search tools. Implementing an MCP server interface for an AI-powered search engine would enable drop-in compatibility with Claude, Cursor, and the growing ecosystem of MCP-aware agents.
- **gRPC adoption:** Weaviate (v4 clients), Qdrant, and Pinecone all default to gRPC for high-throughput query paths. New projects should design a gRPC interface alongside REST from the start rather than retrofitting it.
- **Sparse vectors:** There is no universal sparse vector format standard. SPLADE++ model weights are published on HuggingFace but the sparse vector encoding is engine-specific (Qdrant uses a float-map; Elasticsearch uses `sparse_vector` field type). This is an area of active convergence with no settled standard as of mid-2026.
- **Evaluation standards:** MTEB/BEIR NDCG@10 is the community-accepted benchmark for retrieval quality. RAGAS is the dominant open-source framework for evaluating RAG answer quality. Both should inform the evaluation harness built into any AI search engine.
- **OAuth 2.1:** Supersedes OAuth 2.0 for new implementations. PKCE is mandatory for all client types per RFC 9700. OWASP API Security Top 10 (2023 edition, with 2026 supplement) should govern API security design.
