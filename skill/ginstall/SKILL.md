---
name: ginstall
description: >-
  Install a GitHub Node.js repo locally via GInstall — parse URL, analyze package.json,
  produce install/run plan; use when the user wants clone + deps + dev server without manual glue.
---

# GInstall (skill — condensed)

## When to use

- User pastes `owner/repo`, full `github.com` URL, or **tree URL** with monorepo subpath (`.../tree/main/apps/web`).
- Goal is **working checkout + dependencies + typical dev script**, not production deploy.

## Preconditions

- **Node.js ≥18**, **git** on PATH.
- Registry/GitHub reachable (proxy/VPN may be needed).

## Invocation pattern

Prefer running the **GInstall CLI** after installing/building it from the upstream CLI repository (see root [`README.md`](../../README.md)).

```bash
ginstall <repo-url> [--mode guided|manual|assisted|auto] [--env-mode manual|scan|plan] [--yes] [--work-dir DIR]
```

If the CLI is not installed globally, run `node dist/index.js <repo-url>` after `npm run build` in that CLI repo.

## Behaviour you must preserve

1. **Private repos**: instruct setting **`GITHUB_TOKEN`** (classic PAT or fine‑grained with repo contents read); clone uses it at runtime only (not embedded in saved plans).
2. **Monorepo**: GitHub URL must include the package folder in the tree path; install/run **`workingDir`** targets that subfolder inside the clone.
3. **Non‑interactive / CI**: `--yes` or **`CI=true`** / **`GINSTALL_NON_INTERACTIVE`** — skips prompts; **`manual` env mode becomes targeted scan**.
4. **Modes**: `manual` = plan only, no exec; `guided`/`assisted`/`auto` execute with differing approval defaults.

## Outputs

- Machine-readable plan JSON + Markdown summary under work dir (`ginstall-workspace` by default).
- On execution: clone → `npm|pnpm|yarn install --ignore-scripts` (per detector) → run script (`dev`/`start`/`serve` priority).

## Escalate / pitfalls

- Missing **`package.json`** at resolved path → fix URL/subpath or token for private repos.
- **`engines.node`** mismatch → upgrade Node or use `fnm`/`nvm`.
- Native addons (**sharp**, **sqlite3**, …) → warn user about MSVC / Xcode CLT / `build-essential` + Python.

For **slash workflows** and extended troubleshooting, use a **plugin bundle** under [`bundles/`](../../bundles/) in this repo.
