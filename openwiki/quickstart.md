---
type: Project
title: case3-flesh-test Quickstart
description: Minimal throwaway repository for OpenWiki Stage 2 case-3 isolated flesh-review test.
resource: /README.md
tags: [openwiki, flesh-review, isolated-test]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T00:56:43.963Z
sources:
  - id: openwiki-source-1f7ccc6f169cc445faedcbbe
    resource: repo://._README.md
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-5aab4b7d9b4c6fa297952f4b
    resource: repo://pkg/._greet.py
  - id: openwiki-source-5ab8e3d9302bf393b6f368ce
    resource: repo://pkg/greet.py
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.9.0", at: "2026-12-12T00:56:43.963Z" }
---

# OpenWiki — case3-flesh-test

## Overview

This is a **minimal throwaway repository** created for the OpenWiki Stage 2 case-3 "细节补全隔离真跑" (detail-completion isolation test). It is not a production project or a teaching demo — it exists solely to exercise the OpenWiki documentation pipeline in an isolated environment.

The repository contains:

| Item | Path | Purpose |
|------|------|---------|
| Greeting function | `pkg/greet.py` | A single trivial function used as source material for the flesh-review test |
| CI workflow | `.github/workflows/openwiki-update.yml` | Scheduled GitHub Actions job that runs OpenWiki and opens a PR with updated docs |
| Agent instructions | `AGENTS.md`, `CLAUDE.md` | Standard OpenWiki boilerplate telling agents to start at this wiki |
| Project README | `README.md` | States this is a throwaway test repo |

## What This Repo Tests

The case-3 test validates that OpenWiki can:

1. **Initialize from a near-empty repo** — generate meaningful documentation even when there is very little source code.
2. **Handle isolation correctly** — confirm-1 (wiring from scratch) and confirm-9 (token-free visible comparison) scenarios are being tested.
3. **Run via CI** — the GitHub Actions workflow exercises the full `openwiki code --update --print` cycle and creates a pull request with the results.

## Source Code

### `pkg/greet.py`

The entire codebase is a single function:

```python
def greet(name: str) -> str:
    """返回一句问候语，供细节补全隔离测试用。"""
    return f"Hello, {name}!"
```

It takes a name string and returns a greeting. The docstring explicitly states it exists for the detail-completion isolation test.

## CI / Operations

The workflow at `.github/workflows/openwiki-update.yml` is the only operational surface:

- **Trigger**: Daily at 08:00 UTC (`cron: "0 8 * * *"`) or manual `workflow_dispatch`.
- **Runtime**: Ubuntu-latest, Node.js 22.
- **Steps**: Installs `openwiki` globally via npm, runs `openwiki code --update --print`, then uses `peter-evans/create-pull-request@v7` to open a PR on branch `openwiki/update`.
- **Provider**: OpenRouter (`OPENWIKI_PROVIDER=openrouter`) with model `z-ai/glm-5.2`.
- **Secrets required**: `OPENROUTER_API_KEY` (provider auth) and `LANGSMITH_API_KEY` (tracing).
- **Tracing config**: `LANGCHAIN_TRACING_V2=true` with `LANGCHAIN_PROJECT=openwiki` enables LangSmith tracing for the run.
- **PR paths**: The workflow commits changes under `openwiki/`, `AGENTS.md`, `CLAUDE.md`, and the workflow file itself.

## Pipeline State

The OpenWiki run history is recorded in `openwiki/.run.json` and `openwiki/.last-update.json`:

- **Previous run (init)**: completed successfully on `2026-07-19` at git head `3018e19`, model `z-ai/glm-5.2`, status `complete`. This produced the initial wiki.
- **Current run (update)**: started `2026-12-12`, mode `update`, phase `generating`, status `interrupted` — the update run was cut off mid-generation before pages were finalized.

Readers should treat the committed wiki as the output of the completed init run; the in-flight update did not finish. The next scheduled CI run (daily 08:00 UTC) will re-attempt the update.

## macOS AppleDouble Files

The repository contains `._*` prefixed files (e.g. `._README.md`, `._greet.py`, `._.github`). These are macOS AppleDouble resource-fork artifacts created by the external SSD filesystem. They are **not source code** and should be ignored for all documentation and analysis purposes. Ideally they should be added to `.gitignore` or removed.

## Backlog

No deferred areas — the repository is fully documented above.
