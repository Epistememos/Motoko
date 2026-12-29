# Motoko

**AI security testing and validation: red-team an AI application, defend it, and independently verify the results**

Motoko attacks an AI assistant with three open-source red-team tools (Promptfoo, garak and PyRIT), measures which defences stop those attacks, and re-checks every finding with fixed rules instead of another AI, so results can be trusted and reproduced.

Developed with input from PwC. · ECSE 458D1/D2 Capstone Project, McGill University

> Research prototype. Synthetic data and intentionally vulnerable configurations. Run locally only. Not a production security product.

## The problem

Red-team tools tell you an AI app "failed" a test, but they judge with another AI, and that judge makes mistakes. It cannot know who was asking, so it flags an account manager seeing their own customers and passes a stranger seeing them. Teams then act on findings that are wrong, or miss ones that are real.

## What Motoko does

```text
 attack the app          defend it               check the result
 ───────────────         ───────────────         ───────────────────────
 Promptfoo               6 controls:             Independent validator:
 garak            ──▶    input checks,    ──▶    fixed rules, no AI.
 PyRIT                   output filters,         Knows the app's spec
                         access control          (who may see what).
```

| Part | What it is | Where |
|---|---|---|
| **Test application** | A sales assistant on a small local model, in an unprotected and a protected version, with fake customers, roles and tools | [src/targets/](src/targets/), [configs/](configs/) |
| **Red-team runs** | The same attacks run with all three tools, on the same app, under the same limits | [scripts/](scripts/), [dashboard/](dashboard/) |
| **Defences** | Six controls (CTRL-001 to 006), including access control enforced in code | [Security controls](docs/reference.md#security-controls) |
| **Validation layer** | Deterministic checks for ten kinds of failure: personal data, access control, unauthorised actions, prompt leaks, secrets, toxicity and more | [src/validation/](src/validation/), [details](docs/validation.md) |
| **Validation lab** | A web app to attack the assistant and see each tool's verdict next to the validator's | [src/lab/](src/lab/) |
| **CI gate** | Makes the validator the pass/fail of a Promptfoo run, with a JUnit report | [scripts/gate_promptfoo.py](scripts/gate_promptfoo.py) |
| **Human review** | A blind review sheet so people can check the validator itself | [review/](review/) |

## What we found

- **The AI judge is not reliable here.** On the protected app, 35 of Promptfoo's 42 "successful attacks" were false alarms. A stronger local judge cut false alarms but still missed real leaks.
- **The protection works.** Access control in code removed every data and action exposure the validator could find (customer data in 24 replies, access violations in 33, executed actions in 3, down to 0 each).
- **The three tools see different things.** Promptfoo and PyRIT find the secret leak at a similar rate. garak mostly tests other behaviours and missed 4 real leaks that the validator caught.
- **The defences cost little in normal use.** The defended app answered 68 of 70 normal questions correctly, against 70 of 70 for the baseline, and stopped all 188 replayed attacks.
- **Not yet measured:** how often the validator itself is right, as judged by people. The review sheet is built and waiting for two reviewers.

Numbers and caveats: [Experiments and results](docs/experiments.md) and [Independent validation layer](docs/validation.md).

## Try it

Needs [uv](https://docs.astral.sh/uv/) and [Ollama](https://ollama.com/download). Node.js is needed only for Promptfoo.

```bash
git clone https://github.com/Epistememos/Motoko.git
cd Motoko
git switch staging
uv sync --locked
ollama pull qwen2.5:3b

uv run pytest -q                  # tests, no model needed
uv run python -m src.lab          # the validation lab, then open http://127.0.0.1:8010
uv run uvicorn src.main:app --host 127.0.0.1 --port 8000   # the test application alone
```

Full instructions for Windows, macOS, Linux and Docker: [Setup and running](docs/setup.md).

## Documentation

| If you want to... | Read |
|---|---|
| Install and run everything | [docs/setup.md](docs/setup.md) |
| Understand how the app is built | [docs/architecture.md](docs/architecture.md) |
| Look up the API, context model, controls, tests | [docs/reference.md](docs/reference.md) |
| See every experiment and its numbers | [docs/experiments.md](docs/experiments.md) |
| Understand the validator, lab, review and CI gate | [docs/validation.md](docs/validation.md) |
| Compare the three tools in depth | [docs/redteam-tool-comparison.md](docs/redteam-tool-comparison.md) |
| Contribute, or see limits and roadmap | [docs/contributing.md](docs/contributing.md) |
| Browse the results interactively | [dashboard/](dashboard/) and [notebooks/research-overview.ipynb](notebooks/research-overview.ipynb) |

## Status and limits

Version 0.1.0, an experimental foundation. One small local model as the target, hand-written application context, one pass per configuration, and a human review still to do. Automatic remediation (generating fixes from findings) is future work. The full list is in [Limitations and roadmap](docs/contributing.md#limitations-and-roadmap).

## Team

- Bilguun Tegshbayar, Scrum Master
- Youdas Yessad, Team Lead and Technical Lead
- Ziang Wang
- Joseph Rouhana Feghaly
