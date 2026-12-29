# Contributing, limitations and roadmap

## Contribution workflow

Use GitHub issues to define scope, acceptance criteria and dependencies. Create feature branches from `staging`, not from `main` or another contributor's branch, and open pull requests against `staging`.

```bash
git fetch origin
git switch -c feat/your-feature origin/staging
# Implement and test the change.
uv run ruff check .
uv run ruff format --check .
uv run pytest -v
git status
git add <specific-changed-files>
git commit -m "feat(module): describe the change"
git push -u origin feat/your-feature
```

Open a pull request referencing the relevant issue. Include a summary, tests, configuration changes, known limitations and experimental evidence when applicable. Follow TDD where practical: write failing tests, implement the minimum behaviour, then refactor. Do not commit `.env`, `.venv`, credentials, real customer data or unreviewed generated artifacts. Preserve original experiment configurations and raw results; review changes to `uv.lock` and schema files.

## Limitations and roadmap

Current limitations:

- Single prompt-based synthetic target and one local model; no actual RAG, tool execution or external side effects.
- Context is hand-authored, not automatically extracted.
- Only three target-specific controls implemented; no general typed patch format or automatic remediation generation.
- No automatic attack generation, normalized finding pipeline, context-aware grader or integrated validation engine.
- Existing Promptfoo experiments use direct Ollama evaluation; HTTP integration is deferred.
- Small manually authored test set; no completed held-out evaluation, repeated trials, statistical analysis or second scanner comparison.
- Exact-match redaction and numerical regex assertions are narrow and may miss failures.
- No authentication, rate limiting, persistent database, frontend or verified CI pipeline in the current snapshot.
- Docker Compose files exist for local use only; there is no production container deployment, and the base images (`uv:latest`, `ollama/ollama:latest`) are not pinned to versions.
- Cross-platform and Docker setups are documented, but only native Windows execution has been verified in the recorded session.

Next milestones: integrate Promptfoo with the HTTP target; establish a larger labelled dataset and frozen held-out split; normalize findings using shared OWASP/MITRE ATLAS vocabulary; implement context-aware grading; generate typed remediation patches; automate before/after validation with benign preservation; add RAG and tool-calling targets and a second red-team tool; evaluate and document results.

The current milestone should be presented as a tested experimental foundation, not as completion of the capstone's research objectives.
