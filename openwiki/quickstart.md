---
type: Project
title: case3-flesh-test Quickstart
description: Minimal throwaway repository for OpenWiki Stage 2 case-3 isolated flesh-review test.
resource: /README.md
tags: [openwiki, flesh-review, isolated-test]
verified:
  - by: openwiki/0.10.1
    at: 2026-12-19T13:41:11.456Z
sources:
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-a2371d6362e5db4bc834ad03
    resource: repo://CLAUDE.md
  - id: openwiki-source-5ab8e3d9302bf393b6f368ce
    resource: repo://pkg/greet.py
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.10.1", at: "2026-12-19T13:41:11.456Z" }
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

Per [README](../README.md), this is a throwaway repo for the OpenWiki Stage 2 case-3 "细节补全隔离真跑" exercise — not a teaching demo. The README frames it as confirm-1 (从零接线 / wiring from scratch) combined with confirm-9 (免 token 可见对照 / token-free visible comparison). The CI workflow ([`.github/workflows/openwiki-update.yml`](../.github/workflows/openwiki-update.yml)) exercises the full `openwiki code --update --print` cycle end-to-end, from checkout through documentation generation to a pull request.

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
- **Provider/model**: `OPENWIKI_PROVIDER=openrouter` with `OPENWIKI_MODEL_ID=z-ai/glm-5.2`.
- **Secrets required**: `OPENROUTER_API_KEY` (model access), `LANGSMITH_API_KEY` (LangSmith tracing, with `LANGCHAIN_PROJECT=openwiki` and `LANGCHAIN_TRACING_V2=true`).
- **PR paths**: The workflow commits changes under `openwiki/`, `AGENTS.md`, `CLAUDE.md`, and `.github/workflows/openwiki-update.yml` via `peter-evans/create-pull-request@v7` (pinned to commit `22a9089034f40e5a961c8808d113e2c98fb63676`) on branch `openwiki/update`.

## macOS AppleDouble Files

The repository contains `._*` prefixed files (e.g. `._README.md`, `._greet.py`, `._.github`). These are macOS AppleDouble resource-fork artifacts created by the external SSD filesystem. They are **not source code** and should be ignored for all documentation and analysis purposes. Ideally they should be added to `.gitignore` or removed.

## Backlog

No deferred areas — the repository is fully documented above.
