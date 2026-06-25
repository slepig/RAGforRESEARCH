# Developer Specification: RAG for Research

This document defines the development goals, system boundaries, module architecture, and roadmap for RAG for Research. The project targets large-scale scientific literature ingestion, retrieval, question answering, and evidence tracing.

## 1. Project Goals

RAG for Research is a pluggable, observable, and evaluable RAG system for scientific literature. It parses PDFs, Markdown files, reports, and notes into searchable knowledge units, then uses vector retrieval, keyword retrieval, reranking, multimodal image understanding, and LLM generation to produce evidence-grounded answers.

Core goals:

- Ingest large collections of research papers and project materials offline.
- Support cross-document semantic retrieval, keyword retrieval, and hybrid recall.
- Generate searchable descriptions for PDF images, figures, diagrams, and rendered pages.
- Return traceable answers with source paths, page numbers, chunk ids, and image ids.
- Provide logs, traces, tests, and evaluation hooks for iterative tuning.
- Expose capabilities through CLI, dashboard, MCP tools, and Python APIs.

## 2. Design Principles

### 2.1 Research Trustworthiness

Answers should be grounded in retrieved context whenever possible. The system should preserve citations and should clearly state when evidence is insufficient.

### 2.2 Replaceable Modules

Loaders, chunkers, embedding providers, vector stores, BM25 indexes, rerankers, vision models, and generation models must be decoupled behind clear interfaces.

### 2.3 Multimodal Literature Support

Scientific documents often encode important evidence in figures, tables, formulas, and diagrams. The ingestion pipeline must preserve image references, page numbers, image captions, and nearby textual context.

### 2.4 Observability and Evaluation

Ingestion and retrieval should record intermediate states, including parsed documents, chunk counts, embedding batches, failure reasons, recalled results, reranked results, and final context. Evaluation should support fixed question sets, expected evidence, and metric tracking.

## 3. Architecture

```text
Documents
  -> Loader
  -> Chunker
  -> Vision Captioner
  -> Embedding Batch Processor
  -> Vector Store / Keyword Index / Image Store
  -> Retriever
  -> Reranker
  -> Context Builder
  -> LLM Generator
  -> Answer with Sources
```

### 3.1 Ingestion Pipeline

The ingestion pipeline converts raw research materials into searchable units:

1. File discovery for single files and recursive directories.
2. Document parsing through PDF, Markdown, or other loaders.
3. Image handling by extracting embedded PDF images or rendering pages as fallback.
4. Text chunking by token, paragraph, or structural boundaries.
5. Vision captioning for images and rendered pages.
6. Batched embedding with explicit failure tracking.
7. Storage into vector DB, keyword index, image store, and metadata store.

### 3.2 Retrieval Pipeline

The retrieval pipeline gathers evidence for a query:

1. Parse and embed the query.
2. Retrieve semantic candidates from the vector store.
3. Retrieve exact lexical candidates from BM25.
4. Merge, deduplicate, and normalize scores.
5. Optionally rerank candidates.
6. Build context with sources, pages, and image references.
7. Generate an answer with the LLM.

### 3.3 Interfaces

- CLI for ingestion, querying, debugging, and batch operations.
- Streamlit dashboard for retrieval inspection and interactive QA.
- MCP server for AI assistants that support Model Context Protocol.
- Python API for tests, scripts, and research automation.

## 4. Configuration

Primary configuration lives in `config/settings.yaml`.

### 4.1 LLM

```yaml
llm:
  provider: openai
  model: qwen-plus
  base_url: https://dashscope.aliyuncs.com/compatible-mode/v1
  api_key: "${YOUR_API_KEY}"
  temperature: 0.1
```

### 4.2 Embedding

```yaml
embedding:
  provider: openai
  model: text-embedding-v3
  base_url: https://dashscope.aliyuncs.com/compatible-mode/v1
  api_key: "${YOUR_API_KEY}"
  dimensions: 1024
  batch_size: 10
```

Embedding batch size must stay compatible with provider limits. Defaults should be conservative so one oversized request does not fail an entire ingestion run.

### 4.3 Vision LLM

```yaml
vision_llm:
  enabled: true
  provider: openai
  model: qwen-vl-plus
  base_url: https://dashscope.aliyuncs.com/compatible-mode/v1
  api_key: "${YOUR_API_KEY}"
```

When `vision_llm.enabled` is `false`, the system may still store image metadata, but it should not generate semantic image captions.

### 4.4 Storage

```yaml
storage:
  vector_store: chroma
  persist_directory: data/chroma
  keyword_index_directory: data/keyword_index
  image_directory: data/images
```

Storage paths should stay inside the project or a user-approved data directory. Large literature collections should be backed up regularly.

## 5. Data Model

### 5.1 Chunk Metadata

Each chunk should include:

- `chunk_id`
- `source_path`
- `collection`
- `page_number`
- `text`
- `created_at`
- `image_refs` when available
- `section_title` when available

### 5.2 Image Metadata

Each extracted image or rendered page should include:

- `image_id`
- `source_path`
- `page_number`
- `image_path`
- `caption`
- `extraction_method`
- `nearby_text`

### 5.3 Trace Events

Important stages should emit trace events:

- `load_started` / `load_completed`
- `chunk_started` / `chunk_completed`
- `vision_started` / `vision_completed`
- `embedding_started` / `embedding_completed`
- `storage_started` / `storage_completed`
- `retrieval_started` / `retrieval_completed`
- `generation_started` / `generation_completed`

## 6. Error Handling

### 6.1 Ingestion Failures

Ingestion failures should report clear causes:

- Missing file or unsupported format.
- PDF parsing failure.
- Vision LLM call failure.
- All embedding batches failed.
- Chunk count and vector count mismatch.
- Vector store write failure.

If all embedding batches fail, the pipeline should stop before storage and report the first concrete batch error.

### 6.2 Retrieval Failures

Retrieval failures should distinguish:

- Missing collection.
- Empty collection.
- Query embedding failure.
- Vector store unavailable.
- Reranker unavailable.
- LLM generation failure.

## 7. Evaluation

Evaluation should focus on research tasks, not only answer fluency. Recommended golden set shape:

```json
{
  "question": "Which datasets are used in paper A?",
  "expected_answer_points": ["dataset name", "sample size", "task"],
  "required_sources": [
    {"source_path": "papers/a.pdf", "page_number": 5}
  ]
}
```

Suggested metrics:

- Context Precision: how much retrieved context is useful evidence.
- Context Recall: whether required evidence was retrieved.
- Answer Faithfulness: whether the answer is supported by context.
- Citation Accuracy: whether cited pages and chunks are correct.
- Latency: retrieval and generation time.
- Failure Rate: ingestion and query failure rates.

## 8. Testing Strategy

### 8.1 Unit Tests

Cover:

- Configuration loading and defaults.
- LLM, embedding, and vision provider initialization.
- PDF loader text extraction, image extraction, and page-render fallback.
- Chunker boundaries and metadata preservation.
- Embedding batch processor failure recording.
- Vector upserter consistency checks.

### 8.2 Integration Tests

Cover:

- End-to-end ingestion for a small PDF.
- Querying a single collection.
- Image caption storage and retrieval.
- Dashboard startup path.
- MCP tool registration and invocation.

### 8.3 Manual QA

For real research documents:

1. Ingest one PDF.
2. Ingest a directory of related papers.
3. Query contributions, methods, datasets, metrics, and limitations.
4. Verify that cited chunks and pages match the original document.
5. Verify that figure or table questions can retrieve captions or rendered page evidence.

## 9. CLI Contract

Ingest:

```powershell
.\.venv\Scripts\python.exe scripts\ingest.py --path "D:\path\to\paper.pdf" --collection literature --force
```

Query:

```powershell
.\.venv\Scripts\python.exe scripts\query.py --query "Compare the methods used by these papers" --collection literature
```

Dashboard:

```powershell
.\.venv\Scripts\python.exe scripts\start_dashboard.py --port 8501
```

## 10. Milestones

- M1: Text PDF ingestion, chunking, embedding, and vector retrieval.
- M2: BM25, hybrid retrieval, reranking, and source tracing.
- M3: PDF image extraction, page-render fallback, and vision captioning.
- M4: Dashboard for retrieval debugging and QA.
- M5: MCP server tools.
- M6: Research evaluation sets, end-to-end tests, and real literature collection validation.

## 11. Future Extensions

- Structured table extraction and table QA.
- Formula recognition and formula-aware retrieval.
- Reference parsing, citation graph construction, and related-work clustering.
- Cross-collection retrieval and topic-level research maps.
- Local model deployment and institutional knowledge-base integration.
- Evidence matrices, research-gap analysis, and experiment-design assistance.