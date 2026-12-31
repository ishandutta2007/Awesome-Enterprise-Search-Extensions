# Awesome-Enterprise-Search-Extensions

## Top Enterprise Search Extensions Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Search Engine Plugins, Neural & Vector Search Extensions, Learning-to-Rank (LTR), Crawlers & Enterprise Connectors*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Enterprise Search Extensions**. These tools extend core search engines with neural/semantic retrieval, Learning-to-Rank (LTR) relevance models, phonetic and morphological analyzers, enterprise SaaS/document connectors, and security/governance plugins.



**Examples** include Elastic X-Pack, Algolia, Coveo, Glean, Lucidworks, Sinequa, Typesense Cloud, Swiftype, Bloomreach Discovery, and Search.io (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, OpenSearch/Elasticsearch/Solr plugins, PostgreSQL full-text/vector search extensions, document ingestion parsers, and workplace search connectors — ideal for search engineers, relevance architects, and platform developers building extensible enterprise search infrastructure.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global enterprise search market is estimated at **$6.5B–$8.0B** in 2026–2027, driven by rapid adoption of neural/vector retrieval, RAG pipelines, and AI-powered workplace assistants. The market is **moderately fragmented**: while Elastic, Glean, and Algolia lead across developer, workplace, and site-search segments, specialized vendors (Coveo, Bloomreach, Lucidworks, Sinequa) and open-source extensions continue to capture significant vertical and self-hosted share.

## SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Elastic X-Pack (Elastic Stack Extensions)](https://elastic.co)** | Suite of integrated extensions for Elasticsearch and Kibana adding security (RBAC/TLS), alerting, ML anomaly detection, graph analytics, and ESRE vector search. | Starts at **$99/mo** (Elastic Cloud Standard) | **14-day free trial**, full Elastic Cloud features, no credit card required | **~$1.4B+ ARR** (NYSE: ESTC, ~$10B+ market cap) |
| **[Glean](https://glean.com)** | AI-powered enterprise work assistant and workplace search platform connecting across 100+ SaaS tools with permission-aware knowledge graph indexing. | Starts at **$50–$75/user/mo** (~$60,000/yr min) | **Guided enterprise POC** via sales (no self-serve free tier) | **$4.6B valuation** (~$100M+ ARR) |
| **[Algolia (NeuralSearch & Recommend)](https://algolia.com)** | Cloud search platform offering AI-powered vector-keyword hybrid hashing, dynamic re-ranking, query categorization, and personalized recommendation extensions. | Starts at **$0/mo** (Grow PAYG: $0.50/1k searches) | **Free forever (Build)**: 10,000 searches/mo, 50,000 records, 1 GB index | **$2.25B valuation** (~$100M+ ARR) |
| **[Bloomreach Discovery](https://bloomreach.com)** | E-commerce search and merchandising extension suite delivering semantic query understanding, multi-armed bandit ranking, and faceted navigation intelligence. | Starts at **$60,000/yr** (baseline) | **Guided enterprise demo** via sales (no self-serve free tier) | **$900M+ valuation** (~$150M+ est. rev) |
| **[Coveo](https://coveo.com)** | Enterprise AI relevance and search platform featuring native connectors for Salesforce, ServiceNow, SharePoint, and generative answering extensions. | Starts at **$600/mo** (basic) / ~$30,000/yr | **Guided demo / trial** via sales (no self-serve free tier) | **~$130M+ ARR** (TSX: CVO, ~$400M+ market cap) |
| **[Lucidworks (Fusion)](https://lucidworks.com)** | Enterprise search extension suite built on Apache Solr providing neural hybrid search, query pipelines, signal-based boosting, and enterprise data connectors. | Starts at **~$28,000/yr** (enterprise quote) | **Guided enterprise trial** via sales (no self-serve free tier) | **~$50M–$100M est. rev** |
| **[Sinequa](https://sinequa.com)** | Enterprise search and neural information retrieval platform combining NLP, deep learning, and 200+ connectors for complex organizations. | Starts at **~$50,000+/yr** (custom enterprise) | **Guided enterprise POC** via sales (no self-serve free tier) | **~$35M+ est. rev** (ChapsVision) |
| **[Swiftype (Elastic Site Search)](https://swiftype.com)** | Cloud-hosted search extension offering automated web crawlers, visual drag-and-drop relevance tuning, custom synonyms, and instant embeddable search widgets. | Starts at **$79/mo** (Standard plan) | **14-day free trial**, full site search features, no credit card required | **~$20M est. rev** (part of Elastic) |
| **[Search.io (Sajari / Coveo)](https://coveo.com)** | Neural vector-first site search and discovery platform featuring real-time reinforcement learning pipelines and instant website indexing extensions. | Starts at **$99/mo** (legacy) / **$600/mo** (Coveo) | **14-day free trial** / guided demo via Coveo | **~$10M est. rev** (acquired by Coveo) |
| **[Typesense Cloud](https://typesense.org)** | Managed cloud service extending Typesense with built-in auto-embedding generation, conversational RAG search, hybrid ranking, and global multi-region clusters. | Starts at **$0.03/hr** (~$21.60/mo) | **720 free cluster hours** + 10 GB outbound bandwidth (one-time credit) | **~$5M–$10M est. rev** |



## Open-Source GitHub Projects



- **[OpenSearch Neural Search Plugin](https://github.com)**  

  Official open-source plugin extending OpenSearch with semantic k-NN search, sparse neural retrieval, hybrid score normalization, and automated ingestion-time text embeddings.



- **[OpenSearch Learning to Rank (LTR)](https://github.com)**  

  Open-source search relevance plugin enabling teams to train and deploy XGBoost/RankLib machine learning models directly inside OpenSearch and Elasticsearch.



- **[OpenSearch k-NN Plugin](https://github.com)**  

  High-performance open-source vector similarity extension for OpenSearch powered by FAISS, NMSLIB, and Lucene HNSW engines for billion-scale semantic search.



- **[OpenSearch Security Plugin](https://github.com)**  

  Enterprise-grade open-source security extension providing TLS encryption, RBAC, document-level and field-level security, audit logging, and OIDC/SAML/LDAP auth.



- **[Onyx (formerly Danswer)](https://github.com)**  

  Leading open-source enterprise workplace search platform featuring 40+ connectors (Slack, Google Drive, Confluence, Jira, GitHub, SharePoint) and permission-aware hybrid retrieval.



- **[Fess](https://github.com)**  

  Comprehensive open-source enterprise search server extending OpenSearch/Elasticsearch with built-in web, file system, SMB, database, and office document crawlers.



- **[ParadeDB (`pg_search`)](https://github.com)**  

  Open-source PostgreSQL extension powered by Rust's Tantivy library adding BM25 full-text search, custom tokenizers, faceted aggregations, and hybrid ranking to Postgres.



- **[pgvector](https://github.com)**  

  Popular open-source vector similarity search extension for PostgreSQL enabling exact and approximate nearest neighbor (HNSW/IVFFlat) search alongside relational queries.



- **[ZomboDB](https://github.com)**  

  Open-source PostgreSQL extension that transparently creates and maintains real-time Elasticsearch or OpenSearch indices for Postgres tables using native SQL syntax.



- **[Apache Tika](https://github.com)**  

  Foundational open-source content analysis toolkit that detects and extracts metadata and structured text from over a thousand file formats (PDF, Office, HTML) for search indexing.



- **[Unstructured](https://github.com)**  

  Open-source preprocessing and ingestion library transforming complex PDFs, Word documents, HTML, and images into clean, chunked JSON elements for search and RAG pipelines.



- **[Airbyte](https://github.com)**  

  Extensible open-source data integration platform providing hundreds of pre-built connectors to sync SaaS apps, APIs, and databases into search engines and vector stores.



- **[Apache ManifoldCF](https://github.com)**  

  Open-source framework for connecting enterprise content repositories (SharePoint, CMIS, FileNet, JDBC) to target search engines while preserving document-level ACL permissions.



- **[Elasticsearch Ingest Attachment & Analysis Plugins](https://github.com)**  

  Official open-source language and format extensions (ICU, Kuromoji, SmartCN, Phonetic, Ingest GeoIP) enriching text tokenization and document parsing inside search pipelines.



- **[Apache Solr Learning-to-Rank & Vector Modules](https://github.com)**  

  Built-in open-source extensions for Apache Solr enabling dense HNSW vector search, machine-learned re-ranking models, and streaming expressions.



- **[Vespa Ranking & Tensor Extensions](https://github.com)**  

  Open-source search engine framework allowing custom ONNX/XGBoost/LightGBM models and tensor expressions to execute natively during multi-phase document ranking.



- **[Quepid](https://github.com)**  

  Open-source search relevance engineering workbench enabling teams to score query results, run NDCG/MRR evaluations, and tune Elasticsearch, OpenSearch, and Solr rankings.



- **[Search Array](https://github.com)**  

  Lightweight open-source Python library bringing Lucene-style BM25 scoring, phrase matching, and relevance prototyping directly into pandas DataFrames.



### Additional Strong Open-Source Options



- **[Rerankers (AnswerDotAI)](https://github.com)** for unified open-source cross-encoder, ColBERT, and FlashRank re-ranking extensions on top of first-stage search results.

- **[Marqo](https://github.com)** for open-source end-to-end multimodal (text + image) tensor search engine extending OpenSearch with integrated embedding inference.

- **[Crawl4AI](https://github.com)** for open-source LLM-friendly web crawling and clean Markdown extraction to feed enterprise search indices.

- **[Phonetic & ICU Analyzer Plugins (CodeLibs)](https://github.com)** for extended multilingual stemming, synonyms, and phonetic matching in OpenSearch and Elasticsearch.

- Many community **OpenSearch/Elasticsearch Helm plugin installers** and **hybrid BM25 + dense vector reciprocal rank fusion (RRF) pipelines**.



**Frameworks for building custom systems**: Combine **OpenSearch** (with Neural Search, k-NN, LTR, and Security plugins) with **Onyx** or **Apache ManifoldCF** (ACL-aware enterprise connectors), **Apache Tika / Unstructured** (document parsing), and **Quepid** (relevance testing) for a complete open-source enterprise search suite.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Enterprise search connectors aggregate data from sensitive internal repositories (Google Drive, Slack, SharePoint, Jira); always preserve source-system Access Control Lists (ACLs) and enforce document-level security so users cannot retrieve unauthorized records.
