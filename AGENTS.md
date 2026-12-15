# RAG-High-Availability (RHA) Repository Instructions

## Architecture & Invariants

- This repository is **RAG-High-Availability (RHA)**. Do not introduce legacy branding in code, APIs, or documentation.
- Keep the Go API boundary (auth, upload, hybrid retrieval, reranking, persistence, pipeline orchestration) separate from the Python `ai-orchestrator` (11-node LangGraph graph, prompt assembly, memory tasks, structured ingestion).
- Keep the 11-node LangGraph graph contract intact unless explicitly redesigned and re-verified with tests.
- Separate deterministic fixture acceptance evidence from genuine Docker runtime E2E evidence in reports and summaries.

## Verification & Delivery

- Run Go unit tests (`go test ./...`) and Python unit tests (`PYTHONPATH=ai-orchestrator python -m unittest discover -s ai-orchestrator/tests -v`) for changes touching code or contracts.
- Stage only files changed by the active task and preserve unrelated working-tree changes or generated runtime artifacts.
- Keep credentials and API keys in environment variables or local git-ignored files. Never commit secrets into tracked files, logs, reports, or commits.
