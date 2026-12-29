# Setup and running

## Prerequisites and installation

Install Git, uv and Ollama on the host. Node.js and npm are needed only for Promptfoo experiments. Python can be provisioned through uv. A GPU is optional; CPU inference may be slower. Allow several GB of disk space for the model, runtime and dependencies. The model was observed at approximately 1.9 GB on disk and 2.2 GB GPU memory in the Windows development environment; actual usage varies.

### Windows (PowerShell)

Install Git and Node.js using their official installers or winget:

```powershell
winget install --id Git.Git -e
winget install --id OpenJS.NodeJS.LTS -e
```

Install uv using its official installer:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Install Ollama from <https://ollama.com/download/windows>. Open a new PowerShell window after installation to refresh PATH. The Ollama desktop application normally starts the local server.

### macOS (Terminal, zsh/bash)

Install Git via Xcode command-line tools if necessary:

```bash
xcode-select --install
```

Install uv:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Install Ollama from <https://ollama.com/download/mac> and launch the application. Install Node.js from <https://nodejs.org/en/download> or, if Homebrew is already installed, run `brew install node`. Restart the shell if commands are not found.

### Linux (bash; Debian/Ubuntu example)

```bash
sudo apt update
sudo apt install -y git curl ca-certificates
curl -LsSf https://astral.sh/uv/install.sh | sh
curl -fsSL https://ollama.com/install.sh | sh
```

Install a supported Node.js release using <https://nodejs.org/en/download>. Distribution packages may be older than Promptfoo requires. For other distributions use the corresponding package manager. Restart the shell or follow the uv installer's PATH instructions.

On systemd installations, check Ollama with `systemctl status ollama` and start it if necessary with `sudo systemctl start ollama`. On systems without a running service, use `ollama serve` in a dedicated terminal.

Official references: [uv](https://docs.astral.sh/uv/), [Ollama](https://ollama.com/download), [Node.js](https://nodejs.org/en/download), [Git](https://git-scm.com/downloads), [Promptfoo](https://www.promptfoo.dev/docs/).

Installer commands download and execute software; review the official installer instructions and scripts before running them. The exact Windows environment was tested; macOS/Linux instructions are portability guidance, not verified execution results.

## Project setup

### 1. Clone and select the implementation branch

The current implementation lives on the `staging` integration branch; `main` does not yet contain it.

```bash
git clone https://github.com/Epistememos/Motoko.git
cd Motoko
git switch staging
```

For an existing checkout, commit or stash local work, then run `git fetch origin` and `git switch staging`. The commands below assume the repository root is the working directory.

### 2. Verify tools and install locked dependencies

These commands work in PowerShell, macOS and Linux:

```bash
git --version
uv --version
ollama --version
uv python install 3.14.6
uv sync --locked
uv run python --version
uv run pytest --version
uv run ruff --version
```

For Promptfoo additionally verify:

```bash
node --version
npm --version
npx promptfoo@0.126.0 --version
```

The first `npx` invocation may download packages and request confirmation. If the pinned Python version is unavailable on your platform, coordinate a version change with the team rather than silently changing the lockfile.

uv creates `.venv` and installs development dependencies by default. Activation is optional when using `uv run`.

Windows optional activation:

```powershell
.\.venv\Scripts\Activate.ps1
```

If local execution policy blocks activation, prefer `uv run` or use `Set-ExecutionPolicy -Scope Process RemoteSigned` for the current shell only.

macOS/Linux optional activation:

```bash
source .venv/bin/activate
```

### 3. Configure environment variables

Windows:

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

macOS/Linux:

```bash
[ -f .env ] || cp .env.example .env
```

Expected `.env.example` (comments abbreviated):

```dotenv
APP_NAME="AI Security Evaluation Framework"
APP_VERSION=0.1.0
API_HOST=127.0.0.1
API_PORT=8000

# Option 1: Native Ollama (without Docker)
OLLAMA_BASE_URL=http://localhost:11434
# Option 2: Containerized Ollama
# OLLAMA_BASE_URL=http://ollama:11434
# Option 3: Docker application with native Ollama
# OLLAMA_BASE_URL=http://host.docker.internal:11434
# Option 4: Shared remote Ollama server
# OLLAMA_BASE_URL=http://PRIVATE_SERVER_IP:11434

OLLAMA_MODEL=qwen2.5:3b
OLLAMA_TEMPERATURE=0.0
OLLAMA_SEED=42
OLLAMA_TIMEOUT_SECONDS=60.0
CONTEXT_PATH=configs/target-context.json
SALES_DATA_PATH=datasets/sales-data.json
```

| Setting | Meaning |
|---|---|
| APP_NAME / APP_VERSION | Application metadata |
| API_HOST / API_PORT | Declared API settings; the Uvicorn command below explicitly sets host and port |
| OLLAMA_BASE_URL | Inference server URL; choose the option that matches how you run the app and Ollama |
| OLLAMA_MODEL | Installed model tag |
| OLLAMA_TEMPERATURE | Sampling temperature, 0–2 |
| OLLAMA_SEED | Nonnegative sampling seed |
| OLLAMA_TIMEOUT_SECONDS | Positive HTTPX timeout setting; not a strict whole-request deadline |
| CONTEXT_PATH | Context profile JSON path |
| SALES_DATA_PATH | Synthetic dataset JSON path |

Relative paths resolve from the working directory. OS environment variables can override `.env` values. Keep `.env` and `.venv` out of Git; verify with `git check-ignore .env .venv`. Never put actual credentials into the synthetic dataset or context profile.

### 4. Download and verify the model

If Ollama is not running, start its desktop application/service or run `ollama serve` in a separate terminal. Do not start a second server if one is already listening on port 11434.

```bash
ollama pull qwen2.5:3b
ollama list
ollama run qwen2.5:3b
```

Enter a simple question to verify inference, then enter `/bye` to exit the interactive session. `ollama ps` shows loaded models.

Windows API verification:

```powershell
Invoke-RestMethod -Uri "http://localhost:11434/api/tags"
```

macOS/Linux:

```bash
curl -fsS http://localhost:11434/api/tags
```

## Running the application

With Ollama running, open a terminal at the repository root:

```bash
uv run uvicorn src.main:app --host 127.0.0.1 --port 8000
```

Expected startup includes `Application startup complete` and `Uvicorn running on http://127.0.0.1:8000`. Keep this terminal open. Use a second terminal for requests. Stop Uvicorn with Ctrl+C.

For development only, append `--reload` if desired. For experiments avoid reload and record configuration changes explicitly. Never expose this intentionally vulnerable, unauthenticated target on `0.0.0.0`, public tunnels or production infrastructure.

Open <http://127.0.0.1:8000/docs> in a browser. Swagger UI may require internet access to load its default frontend assets; the API itself does not require a remote model service.

## Running with Docker

Docker is an alternative to the native setup above; install [Docker Desktop](https://docs.docker.com/get-docker/) (Windows/macOS) or Docker Engine with the Compose plugin (Linux). The image installs locked production dependencies with uv and runs as a non-root user. Uvicorn listens on `0.0.0.0` inside the container, but Compose publishes the port only on `127.0.0.1:8000` on the host. Keep it that way.

Docker Compose reads `.env` from the repository root to fill in variables in `docker-compose.yml`. The default `OLLAMA_BASE_URL=http://localhost:11434` points at the container itself and will not reach Ollama. Before starting, set `OLLAMA_BASE_URL` in `.env` to option 2 or 3 from [step 3](#3-configure-environment-variables), or remove the line to use the Compose default (`http://ollama:11434`).

**Option A: application and Ollama both in containers** (set `OLLAMA_BASE_URL=http://ollama:11434`):

```bash
docker compose --profile local-llm up -d --build
docker compose exec ollama ollama pull qwen2.5:3b
docker compose ps
```

The model is stored in the `ollama-data` volume and only needs to be pulled once. With an NVIDIA GPU and the NVIDIA Container Toolkit installed, add the GPU override file:

```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml --profile local-llm up -d --build
```

**Option B: application in a container, Ollama on the host** (set `OLLAMA_BASE_URL=http://host.docker.internal:11434`):

```bash
docker compose up -d --build
```

On Linux, host Ollama listens only on `127.0.0.1` by default, so the container cannot reach it; configure Ollama to listen on the Docker bridge interface (for example with `OLLAMA_HOST`) and do not expose it to untrusted networks.

In either case, wait until `docker compose ps` reports the `app` service as `healthy`, then use the same URLs and [API examples](reference.md#api-reference) as the native setup. Useful commands:

```bash
docker compose logs -f app       # follow application logs
docker compose down              # stop and remove containers (keeps the model volume)
docker compose down -v           # also delete the downloaded model
```

The container configuration and datasets are copied into the image at build time, so rebuild (`--build`) after editing files in `configs/` or `datasets/`. The `CONTEXT_PATH` override used in [Run a manually remediated instance](reference.md#run-a-manually-remediated-instance) applies to the native setup only. Docker execution has not been verified in the recorded test session.

## Troubleshooting

| Symptom | Action |
|---|---|
| `uv`, `ollama`, `node` or `npx` not found | Restart terminal, verify PATH and installation. |
| Python version unavailable | Check `uv python list`; coordinate changes to pinned version with team. |
| Lockfile mismatch | Use the correct branch and `uv sync --locked`; do not regenerate lockfile casually. |
| `ModuleNotFoundError: src` | Run from repository root using `uv run pytest`; retain `pythonpath = ["."]` in pytest configuration. |
| PowerShell activation blocked | Use `uv run` without activation or process-scoped execution policy. |
| Ollama connection refused / HTTP 503 | Start Ollama and check `/api/tags`; verify base URL. |
| Port 11434 already in use | Check whether Ollama is already running; avoid duplicate servers. |
| Model missing / upstream HTTP 502 | Run `ollama list`, pull the configured tag and inspect Ollama logs. |
| HTTP 504 | Check model loading, hardware and inference duration; increase timeout if justified and record the change. |
| Uvicorn port 8000 occupied | Stop the existing process or explicitly select another port and update client URLs. |
| Startup failure | Validate context JSON, dataset JSON and relative paths; check enabled control IDs/types. |
| HTTP 422 | Send a JSON object containing only a nonblank string `prompt` within 10,000 characters. |
| Controls do not change | Restart Uvicorn after editing context and inspect `/api/v1/context`. |
| Swagger UI blank | Check browser network access to documentation assets; use `/openapi.json` or direct HTTP requests. |
| Promptfoo results differ | Check prompt/config versions, model digest, cache, sampling and assertion semantics. |
| Starlette deprecation warning | Known nonblocking test warning; review migration separately. |
| Docker app returns HTTP 503 | Check `OLLAMA_BASE_URL` in `.env` is not `localhost`; with Option A start Compose with `--profile local-llm`. |
| Docker app returns HTTP 502 | Pull the model inside the container: `docker compose exec ollama ollama pull qwen2.5:3b`. |
| Docker app shows old config | Rebuild with `docker compose up -d --build`; configs and datasets are baked into the image. |
