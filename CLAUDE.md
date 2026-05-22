# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Odoo 18 MCP (Model Context Protocol) integration server. Exposes Odoo 18 CRUD, search, export/import, RAG-based documentation lookup, and Odoo module code generation to LLM clients (Claude Desktop) via the MCP SDK, plus an HTTP shim for non-MCP callers and a Streamlit UI. Targets Python 3.10+ but `.python-version` pins 3.12.

## Common commands

Setup (uv recommended; `pip install -e .` also works):
```bash
uv venv && source .venv/bin/activate
uv pip install -e .
cp .env.example .env   # then edit ODOO_*, GEMINI_API_KEY, BRAVE_API_KEY
```

Run the servers:
```bash
python mcp_server.py            # FastMCP server for Claude Desktop (stdio transport)
python standalone_mcp_server.py # HTTP shim on :8001 wrapping the same tools (FastAPI)
python main.py                  # FastAPI MCP client on the port from settings
python main.py --test-connection
python main.py --standalone
streamlit run app.py            # Streamlit UI
```

Tests (entrypoint-style scripts, not pytest collections — invoke as scripts with their own flags; see `tests/README.md`):
```bash
uv run tests/test_mcp_server_consolidated.py --all
uv run tests/test_mcp_server_consolidated.py --crud --export-import
uv run tests/test_export_import_agent.py --cycle --model res.partner --limit 10
uv run tests/test_enhanced_rag.py
# Requires the standalone server on :8001 (MCP_SERVER_URL) for tool tests.
```

Pytest is configured (`[tool.pytest.ini_options]` with `pythonpath=["src"]`, `asyncio_mode=auto`) and can run individual files:
```bash
pytest tests/test_export_import_agent.py -k cycle
```

Docker (preferred for full stack — `mcp-server`, `standalone-server`, `test-runner`):
```bash
make setup           # create logs/ exports/ tmp/ data/ generated_modules/
make build && make dev
make test            # runs all four consolidated test files via test-runner
make test-mcp | test-agent | test-utils | test-export-import
make prod            # docker-compose.yml + docker-compose.prod.yml
```

Lint/format (dev extras: `uv pip install -e ".[dev]"`):
```bash
black .              # line-length 88, py310/311/312
isort .              # black profile
mypy src             # strict on src/, relaxed on tests/
```

## Architecture

### Two coexisting layers

The repo holds **two parallel MCP/Odoo implementations** that share configuration but not code paths. Be deliberate about which one you touch.

1. **Top-level legacy/monolithic layer** — `mcp_server.py` (~3200 lines), `mcp_server_master.py`, `advanced_search.py`, `query_parser.py`, `relationship_handler.py`, `direct_export_import.py`, `field_converter.py`, `export_import_tools.py`. This is the layer Claude Desktop actually loads. All `@mcp.tool()`, `@mcp.resource()`, and `@mcp.prompt()` decorators live in `mcp_server.py`. `standalone_mcp_server.py` imports the tool functions out of `mcp_server.py` by name and re-exposes them over HTTP at `POST /call_tool`.
2. **Packaged `src/` layer** — `src/mcp/`, `src/odoo/`, `src/core/`, `src/agents/`, `src/odoo_docs_rag/`, `src/simple_odoo_code_agent/`, `src/streamlit_client/`, `src/odoo_tools/`. This is the cleaner Pydantic-typed implementation that `main.py` and `app.py` build on. `mcp_server.py` imports from `src/odoo_docs_rag` and `src/simple_odoo_code_agent` but otherwise reimplements its own Odoo XML-RPC handling.

When in doubt, follow the call chain from the entrypoint you’re modifying — don’t assume changes in `src/odoo/client.py` affect tools served to Claude Desktop (they don’t).

### Dual export/import implementation

Two implementations exist intentionally (documented in `MCP_OVERVIEW.md`):
- **Direct/procedural** — `direct_export_import.py`, `export_import_tools.py`, and the CLI `scripts/dynamic_data_tool.py`. The LangGraph agent in `src/agents/export_import/main.py` actually delegates here for stability (`run_export_flow_direct`, `run_import_flow_direct`).
- **LangGraph agent** — `src/agents/export_import/` with `state.py` (`AgentState`, `FlowMode`) and `nodes/{export_nodes,import_nodes}.py`. Graph wiring imports `langgraph` lazily and falls back to the direct implementation if missing.

`main.py` exposes thin `mdt_export` / `mdt_import` wrappers that shell out to `scripts/dynamic_data_tool.py` — that script is the canonical CLI for ad-hoc CSV work and supports `export`, `import`, `export-rel`, `import-rel`, `info` subcommands (see `docs/EXPORT_IMPORT_TOOLS.md`).

### Configuration

`src/core/config.py::get_settings()` is `lru_cache`d and reads from env / `.env` via `python-dotenv`. Required: `ODOO_URL`, `ODOO_DB`, `ODOO_USERNAME`, `ODOO_PASSWORD`. Optional but enables features: `GEMINI_API_KEY` + `GEMINI_MODEL` (code generation, RAG summarization), `BRAVE_API_KEY` (online search in RAG), `ODOO_DOCS_DIR` / `ODOO_INDEX_DIR` / `ODOO_DB_PATH` (RAG corpus + FAISS index + sqlite store). `mcp_server.py` reads env directly via `os.getenv` rather than going through `get_settings`.

### RAG pipeline (`src/odoo_docs_rag/`)

`OdooDocsRetriever` orchestrates: `OdooDocsProcessor` (chunking, default `chunk_size=1500`, `chunk_overlap=300`) → `EmbeddingEngine` (sentence-transformers `all-mpnet-base-v2`) → `EmbeddingDatabase` (sqlite at `odoo_docs_index/embeddings.db`, kept in git via `.gitignore` `!odoo_docs_index/embeddings.db` exception) → optional `GeminiSummarizer` and `OnlineSearch` (Brave). Set `force_rebuild=True` to rebuild the FAISS index.

### Code generation agent (`src/simple_odoo_code_agent/`)

`odoo_code_generator.py` is the active, non-LangGraph generator (Gemini-backed) exposed as the `improved_generate_odoo_module` MCP tool. Output lands in `generated_modules/`. Per `PLANNING.md`, generated modules must use Odoo 18 conventions: `list` view (not `tree`), single `<chatter/>` tag, no deprecated attributes.

### Streamlit UI (`src/streamlit_client/`)

`app.py` → `src/streamlit_client/main.py` (`main()`). Pages: `crud_test`, `documentation`, `export_import`, `deepwiki`, `graph_visualization`, `improved_odoo_generator`. The UI talks to MCP tools via `utils/mcp_connector.py::MCPConnector`, which by default hits the standalone server on port 8001.

### Odoo connection model

All XML-RPC goes through `/xmlrpc/2/common` (auth) and `/xmlrpc/2/object` (`execute_kw`). `src/odoo/client.py::OdooClient` is the typed wrapper; the legacy layer instantiates `xmlrpc.client.ServerProxy` directly. Model/field discovery uses `ir.model` and `ir.model.fields` (`store=True`, not `readonly`) and is the basis for the dynamic CRUD/export tools — there are no hardcoded model schemas.

## Repository conventions

- Generated/runtime dirs (`logs/`, `exports/`, `tmp/`, `data/`, `generated_modules/`, `odoo_docs/`) are gitignored; `make setup` creates them. `odoo_docs_index/embeddings.db` is the one tracked DB file (see `.gitignore` exception).
- Tests are mostly **script-style with `argparse`**, not pytest collections. They hit a live Odoo (`ODOO_*` env) and, for tool tests, a running standalone server (`MCP_SERVER_URL`, default `http://127.0.0.1:8001`). Test models assumed available: `res.partner`, `res.partner.bank`, `sale.order(+line)`, `account.move(+line)`, `project.project`/`project.task`.
- Python pinning: `pandas<2`, `numpy<2`, `torch>=2.2,<=2.2.2` (macOS compatibility) — don’t casually bump these.
- The `mcp` package version in `pyproject.toml` (`mcp>=0.1.0`) is intentionally loose; the `cli` extra installs `mcp[cli]>=1.7.0` which is what Claude Desktop registration uses (`mcp install mcp_server.py ...`).
- `update_claude_config.sh` rewrites the Claude Desktop config from your local `.env`; prefer it over hand-editing `claude_config.json`.
- Reference docs to consult before deep changes: `PLANNING.md` (architecture + design principles), `TASK.md` (in-flight work), `MCP_OVERVIEW.md` (MCP concepts + tool catalog), `docs/EXPORT_IMPORT_TOOLS.md` (CSV tool flags), `tests/README.md` (test invocation matrix).
