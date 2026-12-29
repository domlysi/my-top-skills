# Six skills for Codex

These are the six skills I selected most often from November 30 through December 29, 2026. I counted each explicit skill selection once per message, excluding automatic activations and subagent runs.

| Rank | Skill | Selections | What it does |
| --- | --- | ---: | --- |
| 1 | [matt-grilling](skills/matt-grilling/SKILL.md) | 11 | Challenges a plan in rounds of questions, starting with the decisions that other choices depend on. |
| 1 | [test-audit](skills/test-audit/SKILL.md) | 11 | Finds redundant tests and checks that the remaining suite still catches the same failures. |
| 3 | [agent-swarm](skills/agent-swarm/SKILL.md) | 9 | Splits independent work among agents and checks their combined result. |
| 3 | [thermo-nuclear-code-quality-review](skills/thermo-nuclear-code-quality-review/SKILL.md) | 9 | Looks for simpler ways to structure code while preserving behavior. |
| 5 | [brainstorming](skills/brainstorming/SKILL.md) | 8 | Compares approaches and turns a rough idea into a design with acceptance checks. |
| 5 | [research](skills/research/SKILL.md) | 8 | Uses specialist roles to investigate a question and compare evidence across sources. |

## Install

Copy a complete folder from [skills](skills/), including its notices and references, to `~/.agents/skills/` for personal use or `.agents/skills/` in a repository for project use.

To install one skill on macOS or Linux, run these commands from the cloned repository. Change the name to install a different skill. The example skips existing installations.

```sh
skill=matt-grilling
dest="$HOME/.agents/skills"
mkdir -p "$dest" && test ! -e "$dest/$skill" && test ! -L "$dest/$skill" && cp -R "skills/$skill" "$dest/"
```

In Codex, select the skill with `$` and describe the task. For example, try `$matt-grilling Challenge my plan to add offline editing. Which decisions should I make first?`

See the [Codex skills guide](https://developers.openai.com/codex/skills/). Use only tools and permissions available in your environment. Agent Swarm can use extra tokens. Research can use specialist roles in a single session when delegation is unavailable.

## Authors and sources

- **Grilling** comes from [Matt Pocock](https://github.com/mattpocock/skills/tree/59db609eb1e18aaf59b63284d0e52255aff0c63c/skills/productivity/grilling). This edition uses the name `matt-grilling` and adds permission checks. [MIT license](skills/matt-grilling/LICENSE)
- **Test Audit** adapts work from [Paperclip AI](https://github.com/paperclipai/paperclip/tree/d3d362864e979eafc6921b4a6a177e4e8ecd3f16/.agents/skills/test-audit) and the [OpenClaw Foundation](https://github.com/openclaw/openclaw/tree/f6814c9354f3093685ed0d3f411459991a3cd09b/.agents/skills/test-audit). It discovers test commands and conventions from the current repository. [Both MIT notices](skills/test-audit/references/sources.md)
- **Agent Swarm** was developed by [Dominik Lysiak](https://github.com/domlysi).
- **Thermo-Nuclear Code Quality Review** is from [Cursor Team Kit](https://github.com/cursor/plugins/tree/21a2ea88a5d73022a8f8079f6a710399e343113b/cursor-team-kit/skills/thermo-nuclear-code-quality-review), unchanged. [MIT license](skills/thermo-nuclear-code-quality-review/LICENSE)
- **Brainstorming** adapts [Jesse Vincent’s Superpowers](https://github.com/obra/superpowers/tree/2ce8aa15d05bd57213e6f746f953aafb7ded7a8b/skills/brainstorming). This version works without the visual companion server or a separate planning skill. [MIT license](skills/brainstorming/LICENSE)
- **Research** adapts specialist prompts from [VoltAgent and contributors](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/bb1ae62123a2025aa66124393cca74157f5e15ac/categories/10-research-analysis). The workflow uses the search tools available in the current session. [MIT license](skills/research/LICENSE)

The linked licenses apply to their respective upstream material. This collection contains instructions and references only.
