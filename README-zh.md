[English](README.md) | **简体中文**

# GInstall OneClick — 一键安装 GitHub 项目

> **一句话介绍：** **GInstall OneClick** — 面向 Claude Code、OpenClaw 系环境、Codex、Cursor、Hermes 等宿主，提供 Markdown **Skill** 与 **插件包**，让 AI 助手一键式调用 [**GInstall**](https://github.com/YOUR_USERNAME/YOUR_GINSTALL_CLI_REPO)，完成 GitHub 上 Node 仓库的「规划 → 克隆 → 装依赖 → 跑开发脚本」。

本仓库为 [**GInstall**](https://github.com/YOUR_USERNAME/YOUR_GINSTALL_CLI_REPO) 提供 **Agent 侧封装**：实现 **一键安装 GitHub 项目**（通过 CLI + Agent / 自动化）；GInstall 是面向 GitHub **Node.js** 仓库的命令行工具，可生成安装计划、克隆代码、安装依赖并启动常见开发脚本。

**注意：** 此处**仅包含** Skill 与插件形态的资源（Markdown + 清单文件），**不包含** TypeScript CLI 源码（`src/`、安装器的 `package.json` 等）。请先在 CLI 仓库中安装或编译出 **`ginstall`**，再将本仓库中的文件拷贝到对应 Agent 的配置目录。

---

## 两种形态

| 形态 | 用途 | 在本仓库中的位置 |
|------|------|------------------|
| **Skill** | 凝练流程 — 上下文占用小、只保留要点 | [`skill/ginstall/SKILL.md`](skill/ginstall/SKILL.md) |
| **插件包** | 完整说明 + 在支持宿主上的 **`/ginstall`**（或等价斜杠命令） | [`bundles/`](bundles/) |

---

## 按宿主划分

| 宿主 | 路径 | 内容概要 |
|------|------|----------|
| **Claude Code / OpenClaw 兼容** | [`bundles/claude-ginstall/`](bundles/claude-ginstall/) | `skills/ginstall/SKILL.md`（含 OpenClaw `metadata.requires.bins`）、`commands/ginstall.md` |
| **Codex** | [`bundles/codex-ginstall/`](bundles/codex-ginstall/) | `.codex-plugin/plugin.json` + `skills/ginstall/SKILL.md` |
| **Cursor** | [`bundles/cursor-ginstall/`](bundles/cursor-ginstall/) | `.cursor-plugin/plugin.json`、`skills/`、`.cursor/commands/ginstall.md` |
| **Hermes Agent** | [`hermes/README.md`](hermes/README.md) | 拷贝到 `~/.hermes/skills/ginstall/` 的说明 |

请将上述目录映射到各产品文档中规定的 **skills / plugins / commands** 路径（以厂商最新文档为准）。

---

## 快速安装（示例）

以下路径相对于克隆后的**本仓库根目录**。

**精简 Skill**

```bash
cp skill/ginstall/SKILL.md <你的-skills-目录>/ginstall/SKILL.md
```

**Claude 风格包**

```bash
cp -r bundles/claude-ginstall/skills/ginstall <你的-claude-skills-根目录>/ginstall
cp bundles/claude-ginstall/commands/ginstall.md <你的-commands-目录>/ginstall.md
```

**Hermes** — 见 [`hermes/README.md`](hermes/README.md)。

**Codex** — 将整个 [`bundles/codex-ginstall/`](bundles/codex-ginstall/) 拷贝到 Codex 要求的本地插件目录（保留 `.codex-plugin/plugin.json`）。

**Cursor** — 将整个 [`bundles/cursor-ginstall/`](bundles/cursor-ginstall/) 拷贝到 Cursor 要求的插件目录。

---

## CLI 使用要点

- **私有仓库**：克隆或拉取 raw 前先导出 **`GITHUB_TOKEN`**。
- **Monorepo**：若包不在仓库根目录，URL 须包含 **`/tree/<分支>/<子路径>`**。
- **非交互**：使用 **`--yes`**、**`CI=true`** 或 **`GINSTALL_NON_INTERACTIVE`**。

完整参数表：[`bundles/claude-ginstall/skills/ginstall/SKILL.md`](bundles/claude-ginstall/skills/ginstall/SKILL.md)（Codex/Cursor 包内同名 Skill 中表格一致）。

---

## 路线图

本地安装器 + **9527** 端口的极简浏览器界面：[`ROADMAP-LOCAL-UI.md`](ROADMAP-LOCAL-UI.md)（目前仅为规划）。

---

## 许可证

MIT — 见 [`LICENSE`](LICENSE)。

---

## 安全说明

本仓库仅为文档与清单；实际执行依赖独立的 **GInstall CLI** 与 Agent 权限，存在令牌泄露、不可信仓库与恶意脚本等风险。请参阅 [`SECURITY.md`](SECURITY.md)（内含中文摘要）。

---

## 发布前检查

推送至 GitHub 前请参阅 [`GITHUB-UPLOAD.md`](GITHUB-UPLOAD.md)。
