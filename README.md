![Awesome Enterprise Search Extensions Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔍 Awesome Enterprise Search Extensions

## Curated Ecosystem of Enterprise Search Plugins, Vector Search, LTR & RAG Connectors

**Curated List of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Enterprise Search Engine Plugins, Neural & Vector Search Extensions, Learning-to-Rank (LTR), Document Parsers, Crawlers & ACL-Aware Connectors*  
**Last updated: January 2027**

This repository tracks the leading **SaaS platforms** and **open-source GitHub projects** for **Enterprise Search Extensions**. These tools extend core search engines—such as OpenSearch, Elasticsearch, Apache Solr, and PostgreSQL—with neural/semantic retrieval, Learning-to-Rank (LTR) relevance models, phonetic and morphological analyzers, enterprise SaaS/document connectors, and RBAC/ACL security plugins.



**Examples** include Elastic X-Pack, Algolia, Coveo, Glean, Lucidworks, Sinequa, Typesense Cloud, Swiftype, Bloomreach Discovery, and Search.io (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, OpenSearch/Elasticsearch/Solr plugins, PostgreSQL full-text/vector search extensions, document ingestion parsers, and workplace search connectors — ideal for search engineers, relevance architects, and platform developers building extensible enterprise search infrastructure.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global enterprise search market is estimated at **$6.5B–$8.0B** in 2026–2027, driven by rapid adoption of neural/vector retrieval, RAG pipelines, and AI-powered workplace assistants. The market is **moderately fragmented**: while Elastic, Glean, and Algolia lead across developer, workplace, and site-search segments, specialized vendors (Coveo, Bloomreach, Lucidworks, Sinequa) and open-source extensions continue to capture significant vertical and self-hosted share.

## ☁️ SaaS/Hosted Platforms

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



## 🛠️ Open-Source GitHub Projects

- **[Crawl4AI](https://github.com/unclecode/crawl4ai)** [![GitHub stars](https://img.shields.io/github/stars/unclecode/crawl4ai?style=social&color=white)](https://github.com/unclecode/crawl4ai/stargazers)  
  Open-source LLM-friendly web crawling and clean Markdown extraction engine designed to feed enterprise search indices and RAG pipelines.

- **[Onyx (formerly Danswer)](https://github.com/onyx-dot-app/onyx)** [![GitHub stars](https://img.shields.io/github/stars/onyx-dot-app/onyx?style=social&color=white)](https://github.com/onyx-dot-app/onyx/stargazers)  
  Leading open-source enterprise workplace search platform featuring 40+ connectors (Slack, Google Drive, Confluence, Jira, GitHub, SharePoint) and permission-aware hybrid retrieval.

- **[pgvector](https://github.com/pgvector/pgvector)** [![GitHub stars](https://img.shields.io/github/stars/pgvector/pgvector?style=social&color=white)](https://github.com/pgvector/pgvector/stargazers)  
  Popular open-source vector similarity search extension for PostgreSQL enabling exact and approximate nearest neighbor (HNSW/IVFFlat) search alongside relational queries.

- **[Airbyte](https://github.com/airbytehq/airbyte)** [![GitHub stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Extensible open-source data integration platform providing hundreds of pre-built connectors to sync SaaS apps, APIs, and databases into search engines and vector stores.

- **[Unstructured](https://github.com/Unstructured-IO/unstructured)** [![GitHub stars](https://img.shields.io/github/stars/Unstructured-IO/unstructured?style=social&color=white)](https://github.com/Unstructured-IO/unstructured/stargazers)  
  Open-source preprocessing and ingestion library transforming complex PDFs, Word documents, HTML, and images into clean, chunked JSON elements for search and RAG pipelines.

- **[ParadeDB (`pg_search`)](https://github.com/paradedb/paradedb)** [![GitHub stars](https://img.shields.io/github/stars/paradedb/paradedb?style=social&color=white)](https://github.com/paradedb/paradedb/stargazers)  
  Open-source PostgreSQL extension powered by Rust's Tantivy library adding BM25 full-text search, custom tokenizers, faceted aggregations, and hybrid ranking to Postgres.

- **[Vespa Ranking & Tensor Extensions](https://github.com/vespa-engine/vespa)** [![GitHub stars](https://img.shields.io/github/stars/vespa-engine/vespa?style=social&color=white)](https://github.com/vespa-engine/vespa/stargazers)  
  Open-source search engine framework allowing custom ONNX/XGBoost/LightGBM models and tensor expressions to execute natively during multi-phase document ranking.

- **[Marqo](https://github.com/marqo-ai/marqo)** [![GitHub stars](https://img.shields.io/github/stars/marqo-ai/marqo?style=social&color=white)](https://github.com/marqo-ai/marqo/stargazers)  
  Open-source end-to-end multimodal (text + image) tensor search engine extending OpenSearch with integrated embedding inference.

- **[ZomboDB](https://github.com/zombodb/zombodb)** [![GitHub stars](https://img.shields.io/github/stars/zombodb/zombodb?style=social&color=white)](https://github.com/zombodb/zombodb/stargazers)  
  Open-source PostgreSQL extension that transparently creates and maintains real-time Elasticsearch or OpenSearch indices for Postgres tables using native SQL syntax.

- **[Apache Tika](https://github.com/apache/tika)** [![GitHub stars](https://img.shields.io/github/stars/apache/tika?style=social&color=white)](https://github.com/apache/tika/stargazers)  
  Foundational open-source content analysis toolkit that detects and extracts metadata and structured text from over a thousand file formats (PDF, Office, HTML) for search indexing.

- **[Rerankers (AnswerDotAI)](https://github.com/AnswerDotAI/rerankers)** [![GitHub stars](https://img.shields.io/github/stars/AnswerDotAI/rerankers?style=social&color=white)](https://github.com/AnswerDotAI/rerankers/stargazers)  
  Unified open-source cross-encoder, ColBERT, and FlashRank re-ranking extensions on top of first-stage search results.

- **[Fess](https://github.com/codelibs/fess)** [![GitHub stars](https://img.shields.io/github/stars/codelibs/fess?style=social&color=white)](https://github.com/codelibs/fess/stargazers)  
  Comprehensive open-source enterprise search server extending OpenSearch/Elasticsearch with built-in web, file system, SMB, database, and office document crawlers.

- **[Quepid](https://github.com/o19s/quepid)** [![GitHub stars](https://img.shields.io/github/stars/o19s/quepid?style=social&color=white)](https://github.com/o19s/quepid/stargazers)  
  Open-source search relevance engineering workbench enabling teams to score query results, run NDCG/MRR evaluations, and tune Elasticsearch, OpenSearch, and Solr rankings.

- **[Search Array](https://github.com/softwaredoug/searcharray)** [![GitHub stars](https://img.shields.io/github/stars/softwaredoug/searcharray?style=social&color=white)](https://github.com/softwaredoug/searcharray/stargazers)  
  Lightweight open-source Python library bringing Lucene-style BM25 scoring, phrase matching, and relevance prototyping directly into pandas DataFrames.

- **[OpenSearch Security Plugin](https://github.com/opensearch-project/security)** [![GitHub stars](https://img.shields.io/github/stars/opensearch-project/security?style=social&color=white)](https://github.com/opensearch-project/security/stargazers)  
  Enterprise-grade open-source security extension providing TLS encryption, RBAC, document-level and field-level security, audit logging, and OIDC/SAML/LDAP auth.

- **[OpenSearch k-NN Plugin](https://github.com/opensearch-project/k-NN)** [![GitHub stars](https://img.shields.io/github/stars/opensearch-project/k-NN?style=social&color=white)](https://github.com/opensearch-project/k-NN/stargazers)  
  High-performance open-source vector similarity extension for OpenSearch powered by FAISS, NMSLIB, and Lucene HNSW engines for billion-scale semantic search.

- **[OpenSearch Neural Search Plugin](https://github.com/opensearch-project/neural-search)** [![GitHub stars](https://img.shields.io/github/stars/opensearch-project/neural-search?style=social&color=white)](https://github.com/opensearch-project/neural-search/stargazers)  
  Official open-source plugin extending OpenSearch with semantic k-NN search, sparse neural retrieval, hybrid score normalization, and automated ingestion-time text embeddings.

- **[Apache ManifoldCF](https://github.com/apache/manifoldcf)** [![GitHub stars](https://img.shields.io/github/stars/apache/manifoldcf?style=social&color=white)](https://github.com/apache/manifoldcf/stargazers)  
  Open-source framework for connecting enterprise content repositories (SharePoint, CMIS, FileNet, JDBC) to target search engines while preserving document-level ACL permissions.

- **Ecosystem Extensions**: **OpenSearch/Elasticsearch Learning-to-Rank (LTR)** plugins, **Elasticsearch Ingest Attachment & Analysis Plugins** (ICU, Kuromoji, SmartCN, Phonetic), **Apache Solr LTR & Vector Modules**, and **Phonetic & ICU Analyzer Plugins (CodeLibs)**.



**Frameworks for building custom systems**: Combine **OpenSearch** (with Neural Search, k-NN, LTR, and Security plugins) with **Onyx** or **Apache ManifoldCF** (ACL-aware enterprise connectors), **Apache Tika / Unstructured** (document parsing), and **Quepid** (relevance testing) for a complete open-source enterprise search suite.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Enterprise search connectors aggregate data from sensitive internal repositories (Google Drive, Slack, SharePoint, Jira); always preserve source-system Access Control Lists (ACLs) and enforce document-level security so users cannot retrieve unauthorized records.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Search-Extensions&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Search-Extensions&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Enterprise Search Extensions**! If you find this curated list helpful, please **star**, **fork**, and **share** this repository with your team and the search engineering community.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
