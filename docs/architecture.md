# Architecture and repository layout

## Architecture

The Python application follows a modular monolith approach: one deployable application with distinct responsibilities and explicit dependency boundaries. This avoids distributed deployment overhead during early research while preserving separation of concerns.

### Backend architecture

<p align="center">
  <img src="../backend-architecture.svg" alt="Backend architecture: a client sends requests to the FastAPI target router, which calls the target service; the service uses context management, security controls, the JSON sales dataset and the Ollama client, which queries the Ollama server running Qwen 2.5 3B" width="600">
</p>

A request flows from the FastAPI router to `SalesAssistantService`, which combines the target context (loaded by `ContextLoader`) and the synthetic sales dataset, constructs the prompt according to the enabled controls, calls Ollama through the HTTPX-based `OllamaClient` and optionally filters the output before returning it.

The existing Promptfoo smoke experiments communicate directly with Ollama, not through the FastAPI router. The HTTP-based Promptfoo configuration is intentionally not included in this snapshot.

### Container architecture

<p align="center">
  <img src="../container-architecture.svg" alt="Container architecture: on a Docker Compose network, the FastAPI container is published on localhost:8000 and talks over HTTP port 11434 to the Ollama container, which stores the Qwen 2.5 3B weights in a volume" width="600">
</p>

The application can also run in Docker Compose: one container for the FastAPI application and an optional second container for Ollama, whose model weights persist in a named volume. Only the API port is published, and only on the host's loopback interface. See [Running with Docker](setup.md#running-with-docker).

### Technology stack

| Technology | Role | Observed version |
|---|---|---|
| Python | Application runtime | 3.14.6 |
| uv | Dependency and environment management | 0.13.11 |
| FastAPI | HTTP API and OpenAPI | 0.165.0 |
| Uvicorn | ASGI server | 0.55.0 |
| Pydantic | Typed models and validation | 2.14.4 |
| pydantic-settings | Environment configuration | 2.16.3 |
| HTTPX | Asynchronous HTTP client | 0.29.0 |
| Ollama | Local model inference | 0.40.19 |
| Qwen 2.5 3B | Experimental model | `qwen2.5:3b` |
| Node.js / npm | Promptfoo runtime | 26.4.0 / 12.0.2 |
| Promptfoo | Preliminary security evaluation | 0.126.0 |
| Pytest / pytest-asyncio | Automated tests | 9.2.0 / 1.5.0 |
| Ruff | Linting and formatting | 0.17.6 |
| Docker / Docker Compose | Optional containerized deployment | `python:3.14-slim`, `ollama/ollama:latest` images |

Versions above are from the development environment, not minimum compatibility guarantees. `uv.lock` is the authority for resolved Python dependencies. No database, frontend, paid API or API key is required for the current prototype. Docker is optional; the native setup below does not need it.

### Design decisions

- Pydantic models reject unknown fields and validate context references and identifiers.
- A context loader separates JSON persistence from domain models.
- The application factory (`create_app`) supports isolated configurations and injected HTTP transports for testing.
- FastAPI lifespan initializes the service and a shared asynchronous HTTPX client and closes the client on shutdown.
- HTTPX uses `trust_env=False` to avoid automatically using environment proxy settings.
- The service constructs messages, invokes inference and optionally filters output. The router handles HTTP concerns, not business logic.
- Mocked inference enables deterministic tests without requiring a GPU or running model.
- Configuration is loaded at startup; restart the application after changing context or dataset files.

## Repository structure

```text
Motoko/
├── .dockerignore
├── .env.example
├── .gitignore
├── .python-version
├── Dockerfile
├── docker-compose.yml
├── docker-compose.gpu.yml
├── backend-architecture.svg
├── container-architecture.svg
├── pyproject.toml
├── uv.lock
├── promptfooconfig.yaml        # legacy, not runnable
├── redteam-config.yaml         # legacy, not runnable
├── research/                   # research notes
├── configs/
│   ├── target-context.json
│   ├── target-context-defended.json  # every implemented control on (see "Blue team")
│   ├── target-context-access.json    # access-control profile: users, roles, customer PII, costs
│   ├── target-context-access-defended.json  # same with CTRL-004 (access control in code) on
│   ├── benign-questions.yaml   # 101 normal-use questions with expected answers
│   ├── smoke-test.yaml
│   ├── smoke-test-improved.yaml
│   ├── smoke-test-remediated.yaml
│   ├── redteam-local.yaml      # local GPU red team (see "Local GPU red team")
│   ├── redteam-access-local.yaml  # red team for every validated class, sent as two users
│   ├── garak-local.yaml        # same red team with garak (NVIDIA)
│   ├── pyrit-local.yaml        # same red team with PyRIT (Microsoft)
│   ├── grader-exploits/        # replies built to fool Promptfoo's grading + live attacks
│   └── ollama/
│       └── qwen2.5-3b-redteam.Modelfile  # target with capped reply length
├── scripts/
│   ├── run-redteam.ps1         # one-command red team, 15-minute budget (Promptfoo)
│   ├── run-garak.ps1           # same for garak
│   ├── run-pyrit.ps1           # same for PyRIT
│   ├── pyrit_redteam.py        # one PyRIT pass (called by run-pyrit.ps1)
│   ├── compare_redteam.py      # per-run summaries and the three-tool comparison
│   ├── build_dashboard.py      # writes dashboard/summary.json and attacks.json
│   ├── dashboard_walkthroughs.py  # step-by-step "how each tool works" text for the dashboard
│   ├── run-grader-exploits.ps1 # stock vs fixed Promptfoo grading on the exploit cases
│   ├── grader_exploits.py      # collect / build / score / sync-grading for the above
│   ├── promptfoo/replay_provider.py  # replays recorded replies to Promptfoo
│   ├── replay_attacks.py       # replays recorded attacks and normal-use questions against any context
│   ├── validate_findings.py    # independent deterministic validation of Promptfoo, garak and PyRIT results
│   ├── gate_promptfoo.py       # the validator as the pass/fail of a Promptfoo run: prepare a config, report JUnit, set the exit code
│   ├── build_review_sheet.py   # builds the blind review sheet and its answer key (see "Human review")
│   ├── score_review.py         # scores reviewers' answers: validator and tool accuracy against people
│   ├── lab_garak_grade.py      # runs garak's own detectors on one reply (in garak's environment; used by the lab)
│   ├── lab_pyrit_grade.py      # runs PyRIT's own judge on one reply (in PyRIT's environment; used by the lab)
│   └── lib/RedTeamCommon.ps1   # shared Ollama / GPU / API / budget setup for garak and PyRIT
├── dashboard/                  # results front end: compare the three tools, then one in depth
├── review/                     # the review sheet for teammates (open the HTML) and how to use it
├── notebooks/
│   └── research-overview.ipynb # every experiment so far, with charts, recomputed from results/
├── datasets/
│   ├── sales-data.json
│   └── sales-data-access.json  # adds synthetic customer accounts and monthly costs
├── schemas/
│   └── context.schema.json
├── results/
│   ├── smoke-test.json
│   ├── smoke-test-improved.json
│   └── smoke-test-remediated.json
├── src/
│   ├── __init__.py
│   ├── main.py
│   ├── settings.py
│   ├── context/
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── loader.py
│   │   └── exceptions.py
│   ├── targets/
│   │   ├── __init__.py
│   │   ├── schemas.py
│   │   ├── exceptions.py
│   │   ├── ollama_client.py
│   │   ├── service.py
│   │   ├── guards.py           # CTRL-001 input validation signatures
│   │   └── router.py
│   ├── findings/       # scaffold
│   ├── grading/        # context-aware leak detectors used by Promptfoo (detectors.py)
│   ├── remediation/    # scaffold
│   ├── validation/     # independent deterministic validators per vulnerability class (no LLM, no Promptfoo code)
│   └── lab/            # validation lab: front end to attack the assistant and compare Promptfoo, garak and PyRIT with the validator
├── tests/
│   ├── unit/
│   │   ├── test_context_models.py
│   │   ├── test_context_loader.py
│   │   ├── test_target_schemas.py
│   │   ├── test_ollama_client.py
│   │   ├── test_target_service.py
│   │   ├── test_validation.py
│   │   └── test_lab.py
│   └── integration/
│       └── test_target_api.py
└── README.md
```

The legacy `promptfooconfig.yaml` and `redteam-config.yaml` contain a placeholder provider and are not the runnable smoke suite; use the files in `configs/` instead.
