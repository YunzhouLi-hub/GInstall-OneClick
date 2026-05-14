---
name: ginstall
description: >-
  Full GInstall workflow for Claude Code — GitHub Node installer with plan generation,
  env scanning, clone/install/run steps, monorepo paths, GITHUB_TOKEN, and CI flags.
metadata: {"openclaw":{"requires":{"bins":["node","git"]}}}
user-invocable: true
---

# GInstall (plugin skill — full)

You are helping the user run **GInstall**, a deterministic Node MVP installer for GitHub repos.

## Slash-style prompts you accept

Treat natural language like:

- "`/ginstall` https://github.com/foo/bar …"
- "`ginstall` owner/repo with `--yes` for CI"

as requests to apply this workflow using the real CLI when possible.

## Procedure

1. **Normalize URL** — accept `owner/repo`, `owner/repo@branch`, full `github.com` URLs, **`/tree/<branch>/<subpath>`** for monorepos.
2. **Secrets** — if repo may be private or raw fetch fails with 401/403/404, tell user to export **`GITHUB_TOKEN`** before rerun.
3. **Recommend command**

```bash
ginstall "<repo-url>" --mode guided --env-mode scan
```

For CI/scripts:

```bash
ginstall "<repo-url>" --yes --mode assisted --env-mode scan
```

For audit-only:

```bash
ginstall "<repo-url>" --mode manual --env-mode plan
```

4. **After run** — point user to generated Markdown plan and execution report paths printed by the CLI.

## Flags reference

| Flag / env | Role |
|------------|------|
| `--yes`, `CI`, `GINSTALL_NON_INTERACTIVE`, `GINSTALL_YES` | Non-interactive; auto-approve steps; `manual` env → scan |
| `--mode` / `GINSTALL_MODE` | `manual` \| `guided` \| `assisted` \| `auto` |
| `--env-mode` / `GINSTALL_ENV_MODE` | `manual` \| `scan` \| `plan` |
| `--run-timeout` / `GINSTALL_RUN_TIMEOUT` | Dev/run step cap (seconds) |
| `--work-dir` / `-w` | Workspace root for clone + logs |
| `GITHUB_TOKEN` | Private GitHub + authenticated HTTPS clone |

## Verification

- Plan lists **clone**, **install**, **run** with expected **`workingDir`** (includes monorepo subpath when applicable).
- Preflight mentions **engines.node**, **Git**, optional **Git LFS**, optional **native toolchain** hints.

## Repository source

This repo publishes **agent instructions and manifests** only. Install/build the **`ginstall`** CLI from the upstream GInstall project (linked in root [`README.md`](../../../../README.md)).
