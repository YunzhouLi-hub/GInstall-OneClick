# Before you push to GitHub

Use this checklist once when publishing **`ginstall-agent-integrations`** (or your chosen repo name).

## 1. Repository layout

- [ ] Decide: publish **only** the contents of this `github/` folder as the Git repo root (`git init` inside `github/` after copy), **or** keep a monorepo and push this subtree via [`git subtree split`](https://stackoverflow.com/questions/17879475/git-subtree-split-pull-push-cherry-pick) / separate remote.
- [ ] Root contains at minimum: [`README.md`](README.md), [`README-zh.md`](README-zh.md) (Chinese mirror), [`SECURITY.md`](SECURITY.md), [`LICENSE`](LICENSE), [`skill/`](skill/), [`bundles/`](bundles/), [`hermes/README.md`](hermes/README.md).

## 2. Required edits

- [ ] In **[`README.md`](README.md)** and **[`README-zh.md`](README-zh.md)**, replace **`YOUR_USERNAME/YOUR_GINSTALL_CLI_REPO`** with the real GitHub URL of the **GInstall CLI** repository (this integrations repo does **not** ship `src/` or `ginstall` binary).
- [ ] In **[`LICENSE`](LICENSE)**, set the copyright line to your legal name or org if you do not want the generic “GInstall contributors” wording.

## 3. Secrets and hygiene

- [ ] Search the tree for accidental tokens:  
  `rg -i "ghp_|github_pat_|Bearer |sk-|BEGIN RSA PRIVATE"`  
  (expect **no** matches).
- [ ] Confirm **[`.gitignore`](.gitignore)** covers any local scratch files you might add later.

## 4. GitHub.com settings (after first push)

- [ ] **Description** — short line, e.g. *Skills & plugin bundles for GInstall (Claude, Codex, Cursor, Hermes, OpenClaw-compatible)*.
- [ ] **Topics** — e.g. `ginstall`, `claude-code`, `cursor`, `codex`, `openclaw`, `hermes`, `skill`, `github`, `nodejs`.
- [ ] **Default branch** — usually `main`.
- [ ] Enable **Issues** / **Discussions** if you want community feedback.

## 5. First push commands (example)

From this folder as repo root:

```bash
git init
git add .
git commit -m "Initial commit: GInstall agent integrations"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

Using [GitHub CLI](https://cli.github.com/):

```bash
gh repo create YOUR_REPO --public --source=. --remote=origin --push
```

## 6. Optional version tags

When you bump **`bundles/*/plugin.json`** versions:

```bash
git tag -a v0.1.0 -m "Integrations bundle v0.1.0"
git push origin v0.1.0
```

## 7. Stay in sync with the monorepo (if applicable)

If the authoritative copies live under another project’s `integrations/` tree, document your merge flow here or in **`README.md`** / **`README-zh.md`** so updates are copied into this publish folder before tagging.
