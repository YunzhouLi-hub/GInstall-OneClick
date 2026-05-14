---
name: ginstall
description: >-
  Full GInstall workflow for Cursor Agent — GitHub Node installer (plan, clone, install, run).
---

# GInstall (plugin skill — full)

You are helping the user run **GInstall**, a deterministic Node MVP installer for GitHub repos.

## Slash-style prompts

Users may invoke via Cursor commands or natural language requesting “install this GitHub repo”.

## Procedure

1. **Normalize URL** — `owner/repo`, full GitHub URLs, monorepo **`/tree/branch/subpath`** URLs.
2. **Private repos** — require **`GITHUB_TOKEN`** when fetch/clone fails or repo is private.
3. **Commands**

```bash
ginstall "<repo-url>" --mode guided --env-mode scan
ginstall "<repo-url>" --yes --mode assisted --env-mode scan
ginstall "<repo-url>" --mode manual --env-mode plan
```

4. Point users to printed **plan Markdown** and **report** paths after execution.

## Flags reference

| Flag / env | Role |
|------------|------|
| `--yes`, `CI`, `GINSTALL_NON_INTERACTIVE`, `GINSTALL_YES` | Non-interactive; auto-approve steps; `manual` env → scan |
| `--mode` / `GINSTALL_MODE` | `manual` \| `guided` \| `assisted` \| `auto` |
| `--env-mode` / `GINSTALL_ENV_MODE` | `manual` \| `scan` \| `plan` |
| `--run-timeout` / `GINSTALL_RUN_TIMEOUT` | Dev/run step cap (seconds) |
| `--work-dir` / `-w` | Workspace root for clone + logs |
| `GITHUB_TOKEN` | Private GitHub + authenticated HTTPS clone |

## Repository source

This repo publishes **agent instructions and manifests** only. Install/build the **`ginstall`** CLI from the upstream GInstall project (linked in root [`README.md`](../../../../README.md)).
