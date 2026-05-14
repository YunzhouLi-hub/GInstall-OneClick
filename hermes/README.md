# Hermes Agent — GInstall skill

Hermes loads skills from **`~/.hermes/skills/<skill-name>/SKILL.md`** and exposes each as a **`/<skill-name>`** slash command.

## Install (skill — condensed)

Copy the standalone skill file from **this repository**:

```bash
mkdir -p ~/.hermes/skills/ginstall
cp path/to/ginstall-agent-integrations/skill/ginstall/SKILL.md ~/.hermes/skills/ginstall/SKILL.md
```

Restart Hermes / reload skills. Invoke:

```text
/ginstall https://github.com/org/repo
```

## Install (plugin — fuller behaviour)

Copy the plugin-grade skill body (same markdown as Codex/Claude bundle):

```bash
mkdir -p ~/.hermes/skills/ginstall
cp path/to/ginstall-agent-integrations/bundles/codex-ginstall/skills/ginstall/SKILL.md ~/.hermes/skills/ginstall/SKILL.md
```

Hermes progressive disclosure (`skill_view`) will load the full instructions when needed.
