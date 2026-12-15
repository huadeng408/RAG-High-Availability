# RAG-High-Availability (RHA)

**English** · [简体中文](README_zh.md)

[Architecture](#architecture) · [Quick Start](#quick-start) · [Verification & Evaluation](#verification-and-offline-evaluation)

[![CI](https://github.com/huadeng408/RAG-High-Availability/actions/workflows/ci.yml/badge.svg)](https://github.com/huadeng408/RAG-High-Availability/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

RAG-High-Availability (RHA) is a high-availability multimodal RAG platform built for private enterprise knowledge bases. It combines document ingestion, structured parsing, asynchronous indexing, hybrid retrieval, and multi-turn LangGraph QA into an observable private pipeline with permission filtering, recoverable jobs, and page-level evidence citations.

Typical use cases include enterprise policy and workflow QA, technical documentation assistants, internal knowledge retrieval, and private deployments that require document versioning and strict access boundaries.

## Core Capabilities

### Multimodal Document Parsing

RHA supports five structured modalities—PDF, Word, PowerPoint, Excel, and images—plus plain TXT/Markdown ingestion. Parsed units carry `documentVersion`, parser version, source path, and modality-specific locators:

| Modality | Structured Parsing Strategy | Citation Locator |
| --- | --- | --- |
| PDF | MinerU + OCR with page and layout-element evidence | Page number, `bbox` |
| Word | Heading-hierarchy `headingPath` tracking with paragraph evidence | Heading path |
| PowerPoint | Slide-level structured extraction | Slide number |
| Excel | Sheet and header parsing with row-window chunking | Sheet, header, row range |
| Image | Real MIME/byte/pixel validation, EXIF orientation normalization, OCR, optional VLM summary | Pixel `bbox`, dimensions, canonical asset SHA-256 |
| TXT / Markdown | Text chunking | Source file |

The production PDF route requires MinerU to emit a JSON receipt with OCR confirmation and page `bbox` coordinates; if MinerU is unavailable, the job fails explicitly rather than silently falling back to Tika. Images undergo true MIME, size, and pixel validation before orientation normalization and deterministic hashing; OCR regions and optional VLM summaries are stored as separate versioned evidence units. All structured segments and evidence IDs propagate end to end through indexing and QA citations.

### Recoverable Document Ingestion

- Chunked upload, resumable upload, instant deduplication, per-chunk MD5 verification, and merged integrity validation
- Redis tracks upload progress; MinIO stores chunks and merged objects
- Four-stage Kafka pipeline: `parse -> chunk -> embed -> index`
- Version- and window-scoped recoverable stage jobs with idempotent processing, exponential-backoff retries, and a `file-dlq` dead-letter queue
- Admin replay by failed stage; atomic Elasticsearch cutover using physical indices + read aliases

### Hybrid Retrieval and Graceful Degradation

- Parallel BM25, vector KNN, and phrase recall
- Reciprocal Rank Fusion (RRF) with optional Cross-Encoder reranking
- `user_id`, organization tags, and `is_public` enforced directly inside Elasticsearch queries so unauthorized chunks never enter the prompt context
- Falls back to BM25 when embedding or vector recall fails; returns fused results and records `rerank_skipped` if the reranker times out or errors
- Retrieval logs capture recall candidates, rerank status, latency, and optional offline evaluation metrics

### LangGraph Multi-Turn QA and Long-Term Memory

The Python `ai-orchestrator` executes online QA across an 11-node LangGraph workflow:

```text
load_history
-> classify_intent
-> rewrite_query
-> prepare_prompt_context
-> retrieve_knowledge
-> retrieve_memory
-> fuse_context
-> rerank_context
-> build_messages
-> generate_answer
-> persist_memory
```

Go owns authentication, sessions, retrieval, reranking, and persistence; Python owns graph orchestration, prompt assembly, model invocation, and memory tasks. Answers stream over WebSocket with tokens, traces, and completion events, supporting conversation history, working memory, user profiles, and long-term memory.

### Traceability and Observability

- `X-Trace-ID` propagates across Go-to-Python internal HTTP calls, WebSocket chat streams, and Kafka pipeline jobs
- Trace/span boundaries wrap ingestion stages, retrieval, reranking, and generation
- OpenTelemetry span hooks and structured logs with trace IDs are wired in both Go and Python; production deployments can attach their chosen collector SDK/exporter
- Completion citations include `evidenceId`, document version, source path, and locators such as page, slide, sheet, or `bbox`

## Architecture

```mermaid
flowchart LR
    UI[Vue Frontend] -->|HTTP / WebSocket| GO[Go + Gin API]
    GO --> AUTH[JWT & Permission Filter]
    GO --> UP[Chunked Upload & Document Service]
    UP --> OBJ[MinIO]
    UP --> MQ[Kafka]
    MQ --> PIPE[parse -> chunk -> embed -> index]
    PIPE --> PY[Python Ingestion Worker]
    PY --> ES[(Elasticsearch)]
    GO -->|Internal HTTP + X-Trace-ID| ORCH[LangGraph Orchestrator]
    ORCH -->|Retrieve / Memory / Rerank| GO
    ORCH --> LLM[LLM]
    GO --> MYSQL[(MySQL)]
    GO --> REDIS[(Redis)]
```

## Tech Stack

| Layer | Components |
| --- | --- |
| API & Core Services | Go 1.23, Gin, GORM, JWT, WebSocket |
| AI Orchestration | Python, FastAPI, LangGraph, LangChain |
| Data & Messaging | MySQL 8, Redis 7, Kafka, Elasticsearch 8, MinIO |
| Model Services | OpenAI-compatible LLM / Embedding, Cross-Encoder Reranker |
| Document Processing | MinerU + OCR, Office Open XML structured parsers, Pillow, pluggable OCR/VLM |
| Frontend | Vue 3, TypeScript, Vite, Naive UI, Pinia |
| Observability | OpenTelemetry API hooks, structured logging, Trace ID propagation |

## Repository Structure

```text
cmd/server/                 Go API server entry point
internal/handler/           HTTP, WebSocket, and admin handlers
internal/service/           User, document, upload, retrieval, chat, and memory services
internal/pipeline/          Kafka four-stage document pipeline processors
internal/repository/        MySQL and Redis repositories
pkg/kafka/                  Kafka producer, consumer, retry, and DLQ helpers
pkg/es/                     Elasticsearch indices, hybrid queries, and alias cutover
pkg/orchestrator/           Go client for the Python orchestrator
pkg/observability/          Trace ID and OpenTelemetry span helpers
ai-orchestrator/app/        LangGraph workflow, retrievers, memory, and structured ingestion
frontend/                   Vue admin and chat UI
deployments/                Docker Compose, Embedding, and Reranker services
configs/                    Go service configuration templates
docs/                       DDL, architecture docs, and local runbooks
scripts/                    Smoke checks, fixture verifiers, and benchmark scripts
benchmarks/                 Offline eval schemas, deterministic samples, and sanitized baselines
```

## Quick Start

### 1. Start Local Infrastructure

Requires Docker Desktop, Go 1.23+, Python 3.11+, Node 18+, and pnpm 8+.

```bash
docker compose -f deployments/docker-compose.yaml up -d
```

This starts local MySQL, Redis, MinIO, Kafka, Zookeeper, Elasticsearch, Embedding, and Reranker services. Default ports are documented in [docs/local-dev-runbook.md](docs/local-dev-runbook.md). Default credentials are for local development only and must be replaced before deployment.

### 2. Initialize and Run the Go API

```bash
go mod download
go run ./cmd/server
```

The server listens on `http://127.0.0.1:8081` by default. Health check:

```text
GET /healthz
```

Update [configs/config.yaml](configs/config.yaml) for your environment (MySQL, Redis, MinIO, Kafka, Elasticsearch, Embedding, Reranker, and `ai.orchestrator`).

### 3. Start the Python Orchestrator

```powershell
python -m venv ai-orchestrator\.venv
ai-orchestrator\.venv\Scripts\python.exe -m pip install -r ai-orchestrator\requirements.txt
$env:RHA_INTERNAL_TOKEN="replace-with-a-private-token"
$env:RHA_GO_BASE_URL="http://127.0.0.1:8081"
$env:RHA_LLM_API_KEY="replace-with-your-llm-key"
ai-orchestrator\.venv\Scripts\python.exe -m uvicorn app.main:app --app-dir ai-orchestrator --host 0.0.0.0 --port 8090
```

Enable it in the Go configuration:

```yaml
ai:
  orchestrator:
    enabled: true
    ingestion_enabled: true
    base_url: "http://127.0.0.1:8090"
```

See [ai-orchestrator/.env.example](ai-orchestrator/.env.example) and [docs/local-dev-runbook.md](docs/local-dev-runbook.md) for all environment variables.

### 4. Start the Frontend

```bash
cd frontend
pnpm install
pnpm dev
```

The development UI typically runs at `http://127.0.0.1:5173`.

## Key API Endpoints

Authenticated business APIs live under `/api/v1`:

| Domain | Endpoints |
| --- | --- |
| Auth | `POST /users/login`, `POST /users/register` |
| Upload | `POST /upload/check`, `POST /upload/chunk`, `POST /upload/merge`, `GET /upload/status` |
| Documents | `GET /documents/accessible`, `GET /documents/preview`, `GET /documents/download` |
| Retrieval | `GET /search/hybrid` |
| Chat | `GET /chat/websocket-token`, then connect to `GET /chat/:token` |
| Admin | `POST /admin/pipeline/replay`, user/org-tag/session management APIs |

Internal Go-to-Python endpoints are authenticated via `X-Internal-Token` and must not be exposed publicly. See [ai-orchestrator/README.md](ai-orchestrator/README.md) for internal API and ingestion contracts.

## Verification and Offline Evaluation

Run Go and Python unit tests:

```bash
go test ./...
PYTHONPATH=ai-orchestrator python -m unittest discover -s ai-orchestrator/tests -v
```

Verify multimodal structured ingestion contracts:

```bash
python scripts/verify_rha_fixture.py
```

Verify connectivity across the Go gateway, Python orchestrator, internal search, and ingestion routes:

```bash
python scripts/verify_langgraph_stack.py \
  --go-base-url http://127.0.0.1:8081 \
  --orchestrator-base-url http://127.0.0.1:8090 \
  --internal-token "$RHA_INTERNAL_TOKEN" \
  --user-id 1 \
  --username admin \
  --out benchmarks/results/langgraph-stack-smoke.json
```

Offline evaluation schemas, denominator rules, and reproduction commands are documented in [docs/benchmark-guide.md](docs/benchmark-guide.md). The sanitized historical summary covers 120/120 upload success and 2444.6 ms merge P95 only—not retrieval quality or production throughput; deterministic fixtures verify metric recomputation contracts.

Run isolated Docker end-to-end acceptance (real Go API, Kafka, Python parsers, MySQL, Elasticsearch, and WebSocket, with deterministic local stubs for model/OCR):

```bash
bash scripts/run_rha_e2e.sh
```

The report is written to `benchmarks/results/rha-e2e.json` alongside a SHA-256 integrity sidecar binding the runner and report bytes. Schema-v4 verifies two-stage upload recovery, four-stage ingestion, 57 versioned EvidenceUnits with locators across PDF/Word/PPT/Excel/images, atomic alias cutover (`v2 -> v3`) and rollback, cited streaming answers, real Kafka DLQ replay, BM25/reranker degradation, permission isolation, persistent memory, per-request/WebSocket trace continuity, and the exact 11-node graph.

Run the full release gate (offline Recall@K, MRR, nDCG@K recomputation, runtime E2E verification, and tracked-secret / artifact checks):

```powershell
python scripts/verify_rha_release.py --e2e-report $env:RHA_E2E_REPORT
```

## Design Documentation

- [Project Architecture](docs/project-architecture.md)
- [Local Development Runbook](docs/local-dev-runbook.md)
- [Kafka Pipeline](docs/kafka.md)
- [RHA E2E Runbook](docs/rha-e2e-runbook.md)
- [Database DDL](docs/ddl.sql)

## License

RAG-High-Availability (RHA) is licensed under the [Apache License 2.0](LICENSE).
