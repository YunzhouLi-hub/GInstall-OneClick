# Roadmap — local install + browser UI (port 9527)

**Status:** planned only — not implemented in this integrations repo.

## Goals

1. **Local installer** — one command (or script) that installs the GInstall CLI and optionally drops agent bundles into known config paths, without requiring manual copy steps from [`README.md`](README.md) / [`README-zh.md`](README-zh.md).
2. **Minimal web UI** — serve on **`http://127.0.0.1:9527`** only (localhost binding by default). Interface stays small: paste repo URL, pick mode/env flags, show plan preview links or streamed log summary.

## Non-goals (for first iteration)

- Remote exposure beyond localhost (no public bind without explicit opt-in).
- Full IDE replacement or persistent cloud dashboard.

## Suggested milestones

| Milestone | Outcome |
|-----------|---------|
| M1 | Packaged CLI install (`npm i -g` or bundled single binary) documented; optional `--print-bundles` listing integration paths. |
| M2 | Tiny static or server-rendered page: form → spawn `ginstall` child process → stream stdout/stderr; read-only file links to generated Markdown if paths are under a known work dir. |
| M3 | Optional “install bundle to X” checkboxes (Claude / Cursor / Codex paths) behind a `--dry-run` default. |
| M4 | Hardening: CSRF/session N/A on localhost; validate URLs; cap process runtime; redact token-like env in logs. |

## Open decisions

- Framework: plain Node `http` + static files vs minimal existing UI stack.
- Whether the UI ships inside the same npm package as the CLI or a separate package.
- Hermes/OpenClaw path detection vs always user-configured targets.

Update this file when any milestone lands; keep **[`README.md`](README.md)** / **[`README-zh.md`](README-zh.md)** in sync with real install steps once M1/M3 exist.
