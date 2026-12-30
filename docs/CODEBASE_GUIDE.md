# agentic-graphrag-memory · Code and pull request guide

[Source snapshot · main · 05380bca](https://github.com/tsantoso79/agentic-graphrag-memory/tree/05380bca448df1467073b3c88193fc268ccd2ca9) · 35 tracked files · [File map](#file-map) · [Pull requests](#pull-requests)

## How session memory and research retrieval fit together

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

## File map

The links above point to the code revisions discussed. This index groups the default branch snapshot by top-level directory. Select a directory to inspect its contents.

- [`root`](https://github.com/tsantoso79/agentic-graphrag-memory/tree/05380bca448df1467073b3c88193fc268ccd2ca9) · 12 files (8 .py, 1 .example, 1 .gitignore, 1 .md, 1 .txt)
- [`sql/`](https://github.com/tsantoso79/agentic-graphrag-memory/tree/05380bca448df1467073b3c88193fc268ccd2ca9/sql) · 11 files (11 .sql)
- [`claude-code/`](https://github.com/tsantoso79/agentic-graphrag-memory/tree/05380bca448df1467073b3c88193fc268ccd2ca9/claude-code) · 5 files (4 .md, 1 .json)
- [`tracer/`](https://github.com/tsantoso79/agentic-graphrag-memory/tree/05380bca448df1467073b3c88193fc268ccd2ca9/tracer) · 4 files (4 .py)
- [`docs/`](https://github.com/tsantoso79/agentic-graphrag-memory/tree/05380bca448df1467073b3c88193fc268ccd2ca9/docs) · 2 files (2 .md)
- [`tools/`](https://github.com/tsantoso79/agentic-graphrag-memory/tree/05380bca448df1467073b3c88193fc268ccd2ca9/tools) · 1 file (1 .py)

## Pull requests

GitHub returned no pull requests targeting this repository as of 30 December 2026. Direct commits and branches can still contain work. This inventory covers this repository only.

---

This guide describes the reviewed source and GitHub history. It does not certify a running deployment or a passing test suite.
