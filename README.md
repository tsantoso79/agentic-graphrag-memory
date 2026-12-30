# Agentic GraphRAG Memory

Long-term memory and a research knowledge base for an AI coding agent ([Claude Code](https://docs.anthropic.com/en/docs/claude-code)), built on PostgreSQL + pgvector, an entity–relationship graph, and a [LightRAG](https://github.com/HKUDS/LightRAG) knowledge graph.

This project helps a coding agent remember past decisions, retrieve fixes for recurring errors and look up supporting research. A session can contribute a reusable lesson. A later session can retrieve it when the same problem appears.

> **Scope** — This repository contains source code, example configuration and a database schema. Keep transcripts, database contents, research documents, generated indexes and logs private.

[Code guide](#code-guide) · [Architecture](#architecture) · [Setup](#setup) · [Limitations and open problems](#limitations-and-open-problems)

```mermaid
flowchart TD
    A["Session notes and errors"]
    B["Extract reusable lessons"]
    C["Store and index memories"]
    D["Research documents"]
    E["Index passages and connections"]
    F["Retrieve relevant context<br/>for a new question"]
    A --> B
    B --> C
    D --> E
    C --> F
    E --> F
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554
    class A,C,D input
    classDef action fill:#D1FAE5,stroke:#047857,color:#022C22
    class F action
    classDef paper fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    class B,E paper
```

| Starting point | What the agent can retrieve |
| --- | --- |
| A previously seen error | A relevant fix and the context in which it worked |
| A project question | Decisions and lessons recorded in earlier sessions |
| A research question | Related document passages and links between concepts |

## Windows launcher setup

This repository provides the [Streamlit dashboard](dashboard.py). A Windows batch file is optional and is maintained locally.

1. In a local wrapper, select the project folder containing `dashboard.py` and a Python environment with the dashboard dependencies. If the wrapper sits beside the script, `%~dp0` resolves that directory even when launched from a shortcut.
2. Supply `AGENT_MEMORY_DB_URI` privately to the dashboard process. Use a restricted database account for the intended environment. Keep the value out of scripts, screenshots and version control. The dashboard stops if the setting is missing.
3. With that environment active, the local command is `python -m streamlit run dashboard.py --server.address 127.0.0.1 --server.port 8501`. If the port changes, update the launcher’s availability check and the browser URL together. Verify that the intended dashboard is listening before opening any private data.

A separate convenience wrapper may start other local views. Check each helper’s path and port independently. Those extra launchers are not required for this dashboard.

## Code guide

[Source snapshot · main · 05380bca](https://github.com/tsantoso79/agentic-graphrag-memory/tree/05380bca448df1467073b3c88193fc268ccd2ca9) · 35 tracked files

<details>
<summary><strong>How session memory and research retrieval fit together</strong></summary>

The application gives Claude Code sessions persistent context, tracks earlier errors and retrieves research. PostgreSQL stores structured records and embeddings. A separate LightRAG workspace maintains relationships extracted from research material. Session data, documents, generated indexes and logs live outside the application source.

### Follow a session

1. [`claude-code/settings.example.json`](https://github.com/tsantoso79/agentic-graphrag-memory/blob/05380bca448df1467073b3c88193fc268ccd2ca9/claude-code/settings.example.json) maps startup, prompt and tool events to [`memory_helper.py`](https://github.com/tsantoso79/agentic-graphrag-memory/blob/05380bca448df1467073b3c88193fc268ccd2ca9/memory_helper.py). The example limits pre-tool recall to WebFetch while applying error capture to additional tools.
2. `cmd_startup`, `cmd_turn_recall` and `cmd_tool_recall` retrieve relevant context. `get_embed_model` loads the Potion embedding model. `_seeded_graph_walk` follows relationships to expand selected results. The memory_exposures records show what reached a session.
3. `cmd_session_end` handles transcript capture and queuing. Background processing can invoke Claude to extract memories and score earlier exposures. Check pending_transcripts if a completed session has produced no new memory records.
4. [`tracer/trace_hook.py`](https://github.com/tsantoso79/agentic-graphrag-memory/blob/05380bca448df1467073b3c88193fc268ccd2ca9/tracer/trace_hook.py) emits stop, subagent and compaction events through [`tracer/trace_relay.py`](https://github.com/tsantoso79/agentic-graphrag-memory/blob/05380bca448df1467073b3c88193fc268ccd2ca9/tracer/trace_relay.py). Review [`tracer/trace_server.py`](https://github.com/tsantoso79/agentic-graphrag-memory/blob/05380bca448df1467073b3c88193fc268ccd2ca9/tracer/trace_server.py) when investigating missing events. This diagnostic stream runs separately from memory extraction.

### Research and dashboard

[`memory_helper.py`](https://github.com/tsantoso79/agentic-graphrag-memory/blob/05380bca448df1467073b3c88193fc268ccd2ca9/memory_helper.py) handles paper ingestion and chunk retrieval. [`lightrag_kb.py`](https://github.com/tsantoso79/agentic-graphrag-memory/blob/05380bca448df1467073b3c88193fc268ccd2ca9/lightrag_kb.py) builds and queries the research graph, filters malformed entities and can call external model providers. [`tools/pdf_to_markdown.py`](https://github.com/tsantoso79/agentic-graphrag-memory/blob/05380bca448df1467073b3c88193fc268ccd2ca9/tools/pdf_to_markdown.py) supports document preparation. Review provider settings and document sensitivity before ingestion.

[`dashboard.py`](https://github.com/tsantoso79/agentic-graphrag-memory/blob/05380bca448df1467073b3c88193fc268ccd2ca9/dashboard.py) is the Streamlit database explorer. Its views include memories, sessions, pending transcripts and research records. Keep connection settings and credentials outside version control. A launcher should obtain configuration at runtime and avoid copying private documents or session material into the repository.

### Schema and validation

[`sql/schema_full.sql`](https://github.com/tsantoso79/agentic-graphrag-memory/blob/05380bca448df1467073b3c88193fc268ccd2ca9/sql/schema_full.sql) describes the 22-table schema and the vector and pg_trgm extensions. Earlier migrations alone do not cover every deployed change. Compare the installed schema before applying a migration. The README reports no automated suite. For maintenance, use synthetic transcripts, a disposable database and mocked providers. Check duplicate capture, failed queue recovery, retrieval, exposure scoring and error handling. Isolate cleanup, deletion and graph resets from routine diagnostics.

</details>

<details>
<summary><strong>File map by directory</strong></summary>

The links above point to the code revisions discussed. This index groups the default branch snapshot by top-level directory. Select a directory to inspect its contents.

- [`root`](https://github.com/tsantoso79/agentic-graphrag-memory/tree/05380bca448df1467073b3c88193fc268ccd2ca9) · 12 files (8 .py, 1 .example, 1 .gitignore, 1 .md, 1 .txt)
- [`sql/`](https://github.com/tsantoso79/agentic-graphrag-memory/tree/05380bca448df1467073b3c88193fc268ccd2ca9/sql) · 11 files (11 .sql)
- [`claude-code/`](https://github.com/tsantoso79/agentic-graphrag-memory/tree/05380bca448df1467073b3c88193fc268ccd2ca9/claude-code) · 5 files (4 .md, 1 .json)
- [`tracer/`](https://github.com/tsantoso79/agentic-graphrag-memory/tree/05380bca448df1467073b3c88193fc268ccd2ca9/tracer) · 4 files (4 .py)
- [`docs/`](https://github.com/tsantoso79/agentic-graphrag-memory/tree/05380bca448df1467073b3c88193fc268ccd2ca9/docs) · 2 files (2 .md)
- [`tools/`](https://github.com/tsantoso79/agentic-graphrag-memory/tree/05380bca448df1467073b3c88193fc268ccd2ca9/tools) · 1 file (1 .py)

</details>

## The problem

A coding agent starts every session with no memory. It repeats mistakes it has already fixed, rediscovers workarounds, forgets decisions and preferences, and can't draw on the papers and books its user has read. Pasting notes into a prompt doesn't scale, and "remember everything" quickly fills the context with noise.

This system gives the agent four things:

1. **Distilled memory.** Each session is turned into short, durable memories (facts, decisions, bug fixes, preferences, patterns) by a background LLM pass with explicit quality gates.
2. **Just-in-time recall.** Relevant memories and known error fixes are injected into the agent's context at the moment they matter: at session start, before a tool runs, and on request.
3. **A research library.** PDFs and EPUBs become a searchable RAG corpus and a knowledge graph of methods, models, datasets and concepts.
4. **Feedback.** Every injection is logged and later scored as useful or not, so retrieval quality is measured instead of assumed.

## Evaluating retrieval

Record which memories reach a session, then score whether each one helped with the task. Report the proportion of useful results together with the number reviewed. Compare retrieval settings against the same held-out questions. A larger index alone does not establish that the agent receives more useful context.

See [Limitations and open problems](#limitations-and-open-problems) for areas that still need work.

## Architecture

### Session memory

```mermaid
flowchart TD
    A["Claude Code session hooks"]
    B["memory_helper.py"]
    C["PostgreSQL and pgvector"]
    D["Queue the transcript<br/>in pending_transcripts"]
    E["Extract lessons, fixes<br/>and relationships"]
    F["Optional scoring and<br/>weekly organization"]
    A -->|Startup, prompt or tool event| B
    A -->|Session ends| D
    B -->|Read context or log errors| C
    D --> E
    E -->|Save results| C
    F -->|Update memories| C
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554
    class A,D,F input
    classDef action fill:#D1FAE5,stroke:#047857,color:#022C22
    class C action
    classDef paper fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    class B,E paper
```

### Research and retrieval

```mermaid
flowchart TD
    A["PDF or EPUB"]
    B["Convert to Markdown<br/>with pdf_to_markdown.py"]
    C["Split text into sections"]
    D["Extract entities and<br/>links with LightRAG"]
    E["Searchable passages<br/>in paper_chunks"]
    F["Knowledge graph"]
    G["Research query from<br/>recall-papers or kb-researcher"]
    A --> B
    B --> C
    B --> D
    C --> E
    D --> F
    G -->|Find passages| E
    G -->|Follow relationships| F
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554
    class A,G input
    classDef action fill:#D1FAE5,stroke:#047857,color:#022C22
    class E,F action
    classDef paper fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    class B,C,D paper
```

Everything lives in one PostgreSQL database: memories, vectors, the entity graph, the work queue and the evaluation logs. One transactional store keeps joins between memories, entities, sessions and exposures simple, and avoids running a separate vector database.

## How a memory moves through the system

### 1. Capture: Claude Code hooks

Hooks are small commands Claude Code runs at fixed points. They are kept fast and mostly write-only, so the agent never waits on an LLM call.

| Hook | Command | What it does |
|---|---|---|
| `SessionStart` | `startup` | Registers the new session (the database row is written on the first prompt), closes orphaned sessions from the same project and queues their transcripts for extraction, and records a transcript baseline for checkpointing. Works even if the database is down. |
| `PreToolUse` | `tool-recall` | Retrieves relevant notes and known fixes for a tool. The example configuration matches web fetches. |
| `PostToolUse`, `PostToolUseFailure` | `error-store` | Records errors from shell, file-edit, sub-agent, web and MCP tools into `error_solutions` so fixes can be attached later. |
| `SessionEnd` | `session-end` | Saves the session, stores the filtered transcript in `pending_transcripts`, and spawns the background extractor. |
| `UserPromptSubmit` | `turn-recall` | Retrieves context for the prompt. On the first prompt, it also supplies project context and the previous handoff. |
| `Stop`, `SubagentStart/Stop`, `PreCompact` | `tracer/trace_hook.py` | Emits trace events for the live dashboard. |

### 2. Distil: background extraction

The session-end hook queues transcripts for background extraction. The extraction prompt in `_build_sonnet_prompt` in `memory_helper.py` applies the following checks.

- **Two quality gates** for every candidate. *Discoverable?* If a fresh agent could learn it by reading the code, config or `--help`, skip it. *Novel and actionable?* If knowing it wouldn't change what an agent does, skip it.
- **Category templates**, for example a bug memory must read "When [X], expect [Y] but actually [Z]. Fix: [workaround]."
- **Banned "changelog verbs"** ("Added", "Implemented", "Fixed" …): a memory must state what is true now, not narrate what was done.

A supplementary pass extracts **entities, relationships and project artefacts** into the graph tables.

**Usefulness scoring.** `get-exposures`, `score-exposure` and `batch-score-exposures` track whether a retrieved memory helped with a session. The scoring commands update `useful_pct` when invoked separately from extraction.

### 3. Store: schema

`sql/schema_full.sql` defines the schema and the `vector` and `pg_trgm` extensions. The core tables are listed below.

| Table | Holds |
|---|---|
| `memories` | The distilled memories: category, domain, importance (1–10), 512-dim embedding, project, usefulness statistics |
| `error_solutions` | Error signatures with their fixes, recalled before tool calls |
| `reflections`, `lessons_learned` | Post-task reflections and lessons promoted from them |
| `entities`, `relationships`, `entity_mentions` | The knowledge graph over memories |
| `sessions`, `pending_transcripts` | Session records and the extraction work queue |
| `memory_exposures` | Every injection, with whether it turned out to be useful |
| `papers`, `paper_chunks` | The document library and its embedded chunks |
| `projects`, `project_artifacts`, `agents` | Scoping and provenance |

`sql/schema.sql` and `sql/migrations/` retain earlier definitions and rollback scripts. Use `schema_full.sql` as the reference for the complete schema.

### 4. Retrieve

`turn-recall` runs this pipeline (`cmd_turn_recall`). The explicit `recall` command is a simpler combined vector and full-text search.

1. **Embed** the query with model2vec `potion-base-32M` (512-dim, under 1 ms on CPU).
2. **Vector search**, scoped and filtered: HNSW cosine index, top 10, keep similarity > 0.45. Only the current project, untagged memories, or critical ones (importance ≥ 9). Skips anything already shown in this session.
3. **Seeded graph walk**: from those hits, one hop through `entities` / `relationships` to pull in connected memories.
4. **Rerank** each candidate:

   ```
   score = 0.50 · relevance
         + 0.15 · recency          (exponential decay, 30-day half-life)
         + 0.35 · importance / 10
         + 0.10 if same project
         + 0.05 if reached through the graph
   ```

   Memories with importance 8 or higher skip the recency decay.

5. **Diversify** with Maximal Marginal Relevance (λ = 0.7): pick 3 memories that are relevant but not near-duplicates of each other.
6. **Log** each injection to `memory_exposures`, with a cooldown so the same memory isn't injected again and again.

### 5. Feedback and maintenance

- **Exposure scoring** (above) gives every memory a usefulness rate.
- **`memory-organize`** is a weekly maintenance agent (Opus). It merges duplicates, flags contradictions, marks superseded memories and decays stale ones.
- **`audit-memories`**, **`cleanup`**, **`promote-lessons`** and **`backfill-embeddings`** handle housekeeping.

## Knowledge base: RAG and GraphRAG

### Ingestion

1. **Convert**: `tools/pdf_to_markdown.py` turns PDFs, EPUBs and URLs into markdown with PyMuPDF4LLM, with optional Tesseract OCR for scanned documents (`--ocr`).
2. **Chunk**: `chunk_markdown_by_section` splits on `##` headings, with at most 2,000 characters of body text per chunk. Longer sections fall back to paragraph, then sentence boundaries. Every chunk is prefixed with its paper title and section heading, so it carries context when retrieved alone.
3. **Embed and store** in `paper_chunks` with the same 512-dim model as memory recall and an HNSW cosine index (`ingest-paper`).

### Retrieval

- `recall-papers` runs semantic search over the chunks, optionally combined with a knowledge-graph query.
- The **`kb-researcher` agent** (`claude-code/agents/kb-researcher.md`) does agentic retrieval. It classifies the question, reformulates it when results are weak, follows multi-hop chains, and answers with citations.

### LightRAG knowledge graph (`lightrag_kb.py`)

A second index extracts entities and relations from the same library into a graph, so the agent can ask relationship questions ("which methods were evaluated on which datasets?") that plain vector search answers poorly.

| Component | Choice |
|---|---|
| Storage | LightRAG's Postgres KV, vector and document-status stores, plus a NetworkX graph file |
| Embeddings | EmbeddingGemma-300M (ONNX, fp32, 768-dim) |
| Extraction LLM | Gemini 2.5 Flash-Lite, with Claude Haiku as fallback |
| Entity types | 10 domain types: Method, Framework, Model, Concept, Person, Organization, Metric, Dataset, Tool, Task |
| Prompting | Replaced LightRAG's default few-shot examples (fiction, sports) with three academic-paper examples |

Bulk ingestion of the whole library surfaced failure modes in the library itself. They are fixed with targeted patches:

| Fix | Problem it solves |
|---|---|
| Atomic, XML-safe graph writes | Invalid characters crashed the graphml writer on Windows; a killed process could corrupt the file |
| Entity-name normalisation | "AI Agent" and "AI Agents" became separate nodes |
| Short or junk entity filter | Math symbols (α, μ, d) and bare numbers were extracted as entities |
| Entity-type constraint | The LLM invented types outside the 10 defined |
| Capped description lists | Merging very common entities overflowed the LLM context |
| Self-loop removal and lock-key de-duplication | Self-referencing relations and duplicate locks |
| Fault-tolerant merging (tried, then disabled) | LightRAG cancels a whole document when one entity fails. A patch replacing `asyncio.wait` globally survived that but caused deadlocks, so it is switched off |

`run_bulk_ingest.py` runs the ingestion, `ingest_watchdog.py` detects deadlocks and restarts it, and `check_ingest_status.py` reports progress. See `docs/lightrag-tuning.md` for the tuning log.

## Design decisions

**Two embedding models.** Session recall uses a small model to keep hooks responsive. Offline indexing allows more time for the research graph.

| Model | Role |
|---|---|
| model2vec potion-base-32M | Memory recall and paper chunks |
| EmbeddingGemma-300M | LightRAG knowledge graph |

**Fast hooks, slow work in the background.** Hooks only read or write the database. All LLM work (extraction, scoring, organising) runs out of band, so memory never makes the agent slower.

**Quality gates over volume.** The extraction prompt rejects memories that are neither findable nor actionable, which keeps the store small enough to stay relevant.

**Measure usefulness.** Logging every exposure and scoring it afterwards turns "is the memory helping?" into a number that can be tracked.

## Limitations and open problems

- **Retrieval precision.** Evaluate how often the right memory appears among the first few results on held-out questions. Compare embedding models and test whether incorporating `useful_pct` improves ranking.
- **Background permissions.** The background extractor can run with broader access than it needs. Treat transcripts as untrusted input. Review permissions before enabling extraction, keep approval checks active and restrict the worker to the required memory operations. This warning describes a risk in the existing implementation. It does not change its behavior.
- **Fixed while preparing this release:** the project lookup in `turn-recall` used an unescaped `%` in a parameterised SQL query. The query failed silently, so recall was never scoped to the current project and the same-project boost never applied. It now uses `%%`.
- **Monolith, no test suite.** `memory_helper.py` is about 6,200 lines and has no automated tests in this repository. It should be split into capture, extraction, retrieval and maintenance modules.
- **Windows-first.** Process handling and some defaults assume Windows.
- **Schema drift.** Migrations didn't capture every change, hence the `schema_full.sql` dump.
- **Domain tables.** `backtest_results`, `strategies` and `strategy_evolution` come from the quantitative-research work this system was built alongside. The core memory loop doesn't use them.
- **Library internals.** The LightRAG fixes patch private functions, so the version is pinned (`lightrag-hku==1.4.12`).

## Repository layout

```
memory_helper.py          CLI used by all hooks: capture, extraction queue, recall, scoring, maintenance
lightrag_kb.py            LightRAG configuration, patches and query interface
run_bulk_ingest.py        bulk LightRAG ingestion runner
ingest_watchdog.py        deadlock detection and auto-restart for bulk ingestion
check_ingest_status.py    ingestion progress report
batch_rewrite.py          batch rewrite of existing memories through the quality gates
seed_error_solutions.py   seeds error_solutions from existing bug memories
dashboard.py              Streamlit explorer for the database
tracer/                   live trace dashboard for sessions and subagents, plus knowledge-graph view
tools/pdf_to_markdown.py  PDF / EPUB / URL to markdown converter (optional OCR)
sql/schema_full.sql       database schema without user records
sql/schema.sql, migrations/   original schema and migrations with rollbacks
claude-code/              skills (ingest, recall-papers, remember), the kb-researcher agent, example hook settings
docs/                     embedding benchmarks, LightRAG tuning log
```

## Setup

The project is designed for a Windows environment. Review the example settings and use an isolated database for initial testing.

1. Install PostgreSQL 16+ with the `vector` (pgvector) and `pg_trgm` extensions. Create a database, load the schema, and register an agent identity:
   ```bash
   psql -d agent_memory -f sql/schema_full.sql
   psql -d agent_memory -c "INSERT INTO agents (agent_id, display_name, agent_type, environment) VALUES ('my-agent', 'Claude Code', 'claude-code', 'local');"
   ```
2. `pip install -r requirements.txt`
3. Set the environment variables in `.env.example`. `AGENT_MEMORY_DB_URI` and `AGENT_ID` are required; LLM keys are needed only for the knowledge graph.
4. Put this repository at `~/.claude/memory/`, which is where the hook commands expect it. Copy `claude-code/skills/*` into `~/.claude/skills/` and `claude-code/agents/*` into `~/.claude/agents/`, then merge `claude-code/settings.example.json` into `~/.claude/settings.json`.
5. Try it: `python memory_helper.py store-memory --content "..." --category fact`, then `python memory_helper.py recall --query "..."`.

## How this was built

I designed, operate and evaluate this system. Much of the code was written with Claude Code as a pair programmer, under the same review-and-verify workflow the system itself supports.
