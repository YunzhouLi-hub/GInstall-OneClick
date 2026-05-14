---
name: ginstall
description: >-
  Slash-oriented entry for “install this GitHub Node repo here”. Prefer when the user types /ginstall or asks for a one-click GitHub setup.
disable-model-invocation: false
---

# /ginstall

Use this command when the user explicitly wants **GInstall** (GitHub → clone → install deps → run dev).

## Quick action

1. Confirm repo URL / `owner/repo` / monorepo **tree** URL with correct **subfolder**.
2. If automation: append **`--yes`** and **`--env-mode scan`**.
3. Run the **`ginstall`** CLI from the upstream GInstall CLI project (see repo root [`README.md`](../../../README.md)).

```bash
ginstall "<url-or-owner/repo>" [--yes] [--mode guided|assisted|auto|manual] [--env-mode scan|plan|manual]
```

## Private GitHub

Require **`GITHUB_TOKEN`** in the environment before cloning or fetching `package.json`.

## Details

Full behaviour, pitfalls, and verification checklist: **`skills/ginstall/SKILL.md`** inside this bundle (`bundles/claude-ginstall/`).
