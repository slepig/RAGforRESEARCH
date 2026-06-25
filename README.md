# RAG for Research

RAG for Research is a modular Retrieval-Augmented Generation system for scientific literature. It is designed to ingest large collections of papers, technical reports, project notes, and research materials, then provide offline indexing, online retrieval, evidence-grounded question answering, and visual debugging.

## Purpose

The project focuses on research workflows:

- Manage and search large PDF, Markdown, and note collections.
- Retrieve semantically related evidence across papers and projects.
- Preserve source paths, page numbers, chunk ids, and image references.
- Capture useful information from figures, tables, diagrams, and rendered PDF pages.
- Keep ingestion and retrieval observable so researchers can tune chunking, retrieval, reranking, and generation.

## Core Features

| Feature | Description |
| --- | --- |
| Offline ingestion | Parse, chunk, embed, and store files or directories into local indexes. |
| Hybrid retrieval | Combine vector retrieval, BM25 keyword search, and optional reranking. |
| Multimodal PDF handling | Extract embedded PDF images or render pages as fallback, then caption them with a vision model. |
| Traceable answers | Keep source file, page, chunk, and image references for evidence checking. |
| Observable pipeline | Log intermediate states, failures, and trace events for debugging. |
| MCP interface | Expose retrieval tools through Model Context Protocol. |
| Dashboard | Use a Streamlit UI to inspect retrieval, answers, context, and configuration. |

## Quick Start

### 1. Install

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
```

### 2. Configure Models

Edit `config/settings.yaml` and fill in your own API key. Example for DashScope / Qwen through the OpenAI-compatible endpoint:

```yaml
llm:
  provider: openai
  model: qwen-plus
  base_url: https://dashscope.aliyuncs.com/compatible-mode/v1
  api_key: "YOUR_API_KEY"

embedding:
  provider: openai
  model: text-embedding-v3
  base_url: https://dashscope.aliyuncs.com/compatible-mode/v1
  api_key: "YOUR_API_KEY"
  dimensions: 1024
  batch_size: 10

vision_llm:
  enabled: true
  provider: openai
  model: qwen-vl-plus
  base_url: https://dashscope.aliyuncs.com/compatible-mode/v1
  api_key: "YOUR_API_KEY"
```

Keep `embedding.batch_size` conservative at first. For Qwen / DashScope, start with `10`, verify ingestion, then increase only if the provider accepts larger batches reliably.

### 3. Ingest Literature

Ingest one PDF:

```powershell
.\.venv\Scripts\python.exe scripts\ingest.py --path "D:\path\to\paper.pdf" --collection literature
```

Force re-ingestion:

```powershell
.\.venv\Scripts\python.exe scripts\ingest.py --path "D:\path\to\paper.pdf" --collection literature --force
```

Ingest a directory:

```powershell
.\.venv\Scripts\python.exe scripts\ingest.py --path "D:\path\to\papers" --collection literature --force
```

### 4. Query

```powershell
.\.venv\Scripts\python.exe scripts\query.py --query "What is the main research question of this paper?" --collection literature
```

Start the MCP server:

```powershell
.\.venv\Scripts\python.exe -m src.mcp_server.server
```

### 5. Dashboard

```powershell
.\.venv\Scripts\python.exe scripts\start_dashboard.py --port 8501
```

Open:

```text
http://localhost:8501
```

## Research Workflow

1. Create collections by research topic or project, such as `ultrasound_papers`, `rag_survey`, or `midterm_report`.
2. Ingest papers, reports, meeting notes, experiment logs, and reading notes.
3. Ask cross-document questions, such as method differences, datasets, metrics, assumptions, and limitations.
4. Check answers against cited chunks, pages, and images.
5. Convert high-value answers into research notes, review outlines, or experiment plans.

## Project Layout

```text
config/                 Configuration files
scripts/                Ingestion, query, and dashboard scripts
src/ingestion/          Parsing, chunking, embedding, and storage pipeline
src/retrieval/          Retrieval, reranking, and context building
src/generation/         LLM answer generation
src/libs/loader/        PDF, Markdown, and document loaders
src/libs/llm/           Text, vision, and embedding provider adapters
data/                   Local vector DB, keyword index, images, and cache
tests/                  Unit and integration tests
```

## FAQ

**PDF images are not understood after ingestion.**

Check that `vision_llm.enabled` is `true`, and that `vision_llm.api_key`, `vision_llm.base_url`, and `vision_llm.model` match your provider. The PDF loader extracts embedded images first and renders pages as fallback when no extractable images exist.

**DashScope returns 401 invalid_api_key.**

The key may belong to another provider, include extra whitespace, lack model access, or be paired with the wrong `base_url`. Keep real API keys local and do not commit them.

**How should collections be organized?**

Use one collection per research topic or project. This keeps retrieval noise lower and makes evaluation easier.

## Roadmap

- Better PDF layout analysis for tables, formulas, captions, and references.
- Cross-paper comparison, evidence matrices, and related-work support.
- Research-oriented evaluation sets with questions, expected evidence, and citation checks.
- Support for more local models, private deployments, and institutional knowledge bases.
- Stronger MCP tools for retrieval, evidence checking, and research note generation.