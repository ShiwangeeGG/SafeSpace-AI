<div align="center">

# SafeSpace AI

### Retrieval-Augmented Intelligence for Fire & Life Safety Compliance

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![RAG](https://img.shields.io/badge/Architecture-RAG-6750A4?style=flat-square)
![ChromaDB](https://img.shields.io/badge/Vector_DB-ChromaDB-orange?style=flat-square)
![Ollama](https://img.shields.io/badge/LLM-Ollama-black?style=flat-square)
![YAML](https://img.shields.io/badge/Knowledge_Base-YAML-CB171E?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active_Development-blue?style=flat-square)

*Structured regulatory knowledge. Semantic retrieval. Source-aware AI.*

</div>

## Overview

SafeSpace AI is a domain-specific Retrieval-Augmented Generation (RAG) project designed to support fire and life safety compliance assessment for Indian buildings.

Fire-safety requirements are distributed across national codes, state legislation and local guidelines, with applicability depending on building occupancy, location and design. SafeSpace AI addresses this challenge by retrieving relevant evidence from a curated, structured YAML knowledge base before LLM generation. The system distinguishes legal provisions from explanatory guidance and retains source metadata to support traceability.

> **Project status — Active development:** Knowledge ingestion, validation, embedding and semantic retrieval have been implemented and tested locally. Index reconciliation, section-aware chunking and end-to-end generation verification are in progress. API integration and the web interface are planned.

## Key features

- **Structured knowledge engineering:** Regulatory provisions, occupancy profiles, compliance checklists, incident case studies, risk patterns and recommendations organized into domain-specific YAML documents.
- **Data validation and auditing:** Utilities for detecting YAML parsing errors, duplicate identifiers, null values and structural inconsistencies. The latest reported validation run found zero YAML parsing failures.
- **Semantic retrieval:** Ollama's `nomic-embed-text` embedding model and ChromaDB with cosine distance for retrieving relevant knowledge chunks.
- **Source-aware metadata:** Relative source paths, knowledge layers and document types retained during ingestion to support traceability.
- **Modular RAG pipeline:** Separate components for chunking, embedding, vector storage, context construction, prompt building and LLM generation.
- **Local-first architecture:** Ollama-based inference and local vector storage, with Qwen3 4B as the intended default generation model.

## System architecture

```mermaid
flowchart TD
    A[Structured YAML knowledge base] --> B[Validation and auditing]
    B --> C[Chunking and metadata]
    C --> D[Ollama embeddings]
    D --> E[(ChromaDB)]
    Q[User question] --> F[Query embedding]
    F --> R[Semantic retrieval]
    E --> R
    R --> G[Context builder]
    G --> H[Prompt builder]
    H --> I[Qwen3 via Ollama]
    I --> J[Response with source references]
    classDef pending stroke-dasharray: 5 5;
    class I,J pending;
```

Dashed stages represent the generation and response workflow undergoing end-to-end verification.

## Knowledge base

| Layer | Purpose |
| --- | --- |
| Regulations | National, state and local fire-safety provisions |
| Occupancies | Building-use-specific requirements and risk profiles |
| Compliance rules | Hospital, mall and residential high-rise inspection checklists |
| Case studies | Historical fire incidents and lessons learned |
| Incident insights | Evacuation, response, maintenance and fire-spread insights |
| Risk patterns | Recurring hazards and compliance deficiencies |
| Recommendations | Guidance by risk, occupancy and compliance gap |
| Glossary | Fire-safety and regulatory terminology |
| Local context | India, Maharashtra and Mumbai-specific context |

### Regulatory sources

- National Building Code of India 2016 — Part 4: Fire and Life Safety
- Maharashtra Fire Prevention and Life Safety Measures Act, associated rules and amendments
- Mumbai Chief Fire Officer (CFO) guidelines

The knowledge base includes three structured compliance checklists covering **29 inspection sections and 112 inspection items**. Legal provisions and explanatory guidance are represented separately. Original source PDFs are maintained locally rather than distributed in the repository.

## Technology stack

| Component | Technology |
| --- | --- |
| Programming language | Python |
| Knowledge representation | YAML, JSON, PyYAML |
| Embedding model | nomic-embed-text |
| Vector database | ChromaDB |
| Local model runtime | Ollama |
| Intended generation model | Qwen3 4B |
| Version control | Git, GitHub |

## Repository structure

```text
SafeSpace-AI/
├── developer_console/       # Developer utilities and launcher modules
├── info_docs/               # Project documentation
├── knowledge_base/          # Structured domain knowledge
├── rag_implement/
│   ├── audit_kb.py
│   ├── validate_kb.py
│   ├── chunk_loader.py
│   ├── embedding_generator.py
│   ├── vector_store.py
│   ├── context_builder.py
│   ├── prompt_builder.py
│   ├── generator.py
│   ├── chat.py
│   ├── check_db.py
│   ├── find_missing.py
│   ├── test_retriever.py
│   ├── test_context_builder.py
│   └── chunks/
├── developer_launcher.sh
├── start_project.sh
├── requirements.txt
├── LICENSE
└── README.md
```

## Local development

Prerequisites: Python 3.12, Git and [Ollama](https://ollama.com/).

```bash
git clone https://github.com/ShiwangeeGG/SafeSpace-AI.git
cd SafeSpace-AI
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Start Ollama locally and download the models:

```bash
ollama pull nomic-embed-text
ollama pull qwen3:4b
```

Validate and prepare the knowledge base:

```bash
cd rag_implement
python validate_kb.py
python audit_kb.py
python chunk_loader.py
```

For a fresh local vector database, generate embeddings and test retrieval:

```bash
python embedding_generator.py
python test_retriever.py
```

The current indexing workflow is intended for a fresh index; safe re-indexing of existing collections is in development. The setup has not yet been verified on a clean external environment.

## Example use cases

The following are intended retrieval queries, rather than benchmark results or verified generated answers:

- What evidence is required to assess fire compartmentation in a hospital?
- What building information is needed for a residential high-rise fire-safety assessment?
- What inspection items apply to mixed-use areas in a shopping complex?
- What regulatory provisions should be consulted for commercial kitchen fire protection?

## Evaluation strategy

A labelled question set with expected source identifiers will be used to evaluate retrieval and generation separately.

| Metric | Evaluation objective |
| --- | --- |
| Recall@k | Coverage of relevant sources among the top-k results |
| Precision@k | Proportion of retrieved results that are relevant |
| Mean reciprocal rank (MRR) | Rank of the first relevant result |
| Faithfulness | Support for generated claims in retrieved evidence |
| Citation accuracy | Correct attribution of regulatory claims |
| Abstention | Appropriate handling of insufficient evidence |
| Latency | Retrieval and generation response times |

## Development roadmap

- [x] Structured regulatory knowledge base
- [x] YAML validation and audit utilities
- [x] Document-level chunking and source metadata
- [x] Embedding generation and ChromaDB retrieval
- [x] Context and prompt builder modules
- [ ] Validate section-aware checklist chunking
- [ ] Implement stable chunk IDs and safe re-indexing
- [ ] Reconcile and validate the vector index
- [ ] Evaluate retrieval on labelled questions
- [ ] Verify end-to-end generation and source citations
- [ ] Integrate FastAPI and Next.js
- [ ] Deploy a public demonstration

## Project documentation

[Problem statement](info_docs/problem_statement.md) · [Project proposal](info_docs/project_proposal.md) · [User personas](info_docs/user_persona.md) · [SDG mapping](info_docs/sdg_mapping.md) · [Future scope](info_docs/future_scope.md)

## Disclaimer

SafeSpace AI is an experimental research and decision-support prototype. Its output may be incomplete, incorrect or outdated. It does not certify building compliance, replace qualified fire-safety professionals or provide authoritative legal interpretation. Verify applicable requirements against official documents and competent authorities. Do not rely on the system for emergency decisions.

## License

See [LICENSE](LICENSE) for repository licensing terms. Third-party regulatory materials remain subject to their respective terms.
