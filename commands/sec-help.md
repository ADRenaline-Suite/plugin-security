---
name: sec-help
description: "ADRenaline. Help: catalog of plugin-security (skills, rules, commands, agents)."
---

# Help — ADRenaline Security

Print this catalog as the reply. Do not run any skill or command. Do not invent entries that are not listed. If a component was added to the plugin and is missing here, add one line from its frontmatter `description` and say the catalog was refreshed.

When this help command is the first command in the message, every command, skill, or rule named after it is the subject of the help. Do not run those names. Do not print the full catalog. For each name, in the order given, print its catalog line (the linked id and the sentence). When the README has a heading for that command, also print the paragraphs under that heading, up to the next heading. A skill name uses the skill's catalog line and the README group that names that skill, up to its first command heading. A name that is not in this catalog is one line: it is not in this plugin. Do not invent what it does, and do not write a file.

Write the sentences in the language of the request. Keep command names, file ids, and every URL unchanged. Every id is a markdown link to the GitHub URL on its line. Do not print a repository `name` as the visible label of a plugin.

Keep the section headings, in this order: Plugin, Commands, Skills, Rules, then Agents, Hooks, and MCP when the plugin has them, then Output, then Not in this plugin. The title and the Plugin line show `ADRenaline` plus the `displayName`, then one sentence on what the plugin does. Under Commands, group the lines by the skill named in the line. Each group opens with that skill name linked to its SKILL.md. One line per item: the linked id, then the sentence. Output links this plugin's GitHub repository under that same label. A plugin under Not in this plugin uses `ADRenaline` plus its short name, and links to `https://github.com/<owner>/<other-plugin>` only when that repository exists.

## Plugin

- [**ADRenaline Security**](https://github.com/ADRenaline-Suite/plugin-security/blob/main/README.md) — Writes the threat and the requirement that can be checked. It does not run the test.

## Commands

- [**/sec-help**](https://github.com/ADRenaline-Suite/plugin-security/blob/main/README.md) — This help (one-line catalog of the plugin).
- [**model-threats**](https://github.com/ADRenaline-Suite/plugin-security/blob/main/skills/model-threats/SKILL.md) — Classifies one threat with STRIDE and closes it on a requirement or an accepted risk.
- [**/sec-stride**](https://github.com/ADRenaline-Suite/plugin-security/blob/main/skills/model-threats/references/stride.md) — STRIDE threat: spoofing, tampering, repudiation, information disclosure, denial of service, or elevation.
- [**specify-requirements**](https://github.com/ADRenaline-Suite/plugin-security/blob/main/skills/specify-requirements/SKILL.md) — Writes a verifiable security requirement for the application, for a change, or for a model call.
- [**/sec-application**](https://github.com/ADRenaline-Suite/plugin-security/blob/main/skills/specify-requirements/references/application.md) — Application requirement: the ASVS control and the evidence that would show it holds.
- [**/sec-change**](https://github.com/ADRenaline-Suite/plugin-security/blob/main/skills/specify-requirements/references/change.md) — Change requirement: what this diff must keep true.
- [**/sec-llm**](https://github.com/ADRenaline-Suite/plugin-security/blob/main/skills/specify-requirements/references/llm.md) — Model-call requirement: the agency this call is allowed, tied to LLM06:2025 when the call can write.

## Skills

- [**model-threats**](https://github.com/ADRenaline-Suite/plugin-security/blob/main/skills/model-threats/SKILL.md) — Classifies one threat with STRIDE and closes it on a requirement or an accepted risk.
- [**specify-requirements**](https://github.com/ADRenaline-Suite/plugin-security/blob/main/skills/specify-requirements/SKILL.md) — Writes a verifiable security requirement for the application, for a change, or for a model call.

## Rules


- [**output-folder**](https://github.com/ADRenaline-Suite/plugin-security/blob/main/rules/output-folder.mdc) — Agent decides. Every file goes in `adrenaline/security/` (or outputDirs["plugin-security"] in .cursor/adrenaline.json).
- [**finish-the-task**](https://github.com/ADRenaline-Suite/plugin-security/blob/main/rules/finish-the-task.mdc) — Agent decides. Finish the task. A missing input is created from the project and the practice. Plugins do not stop each other.

- [**requirement-is-verifiable**](https://github.com/ADRenaline-Suite/plugin-security/blob/main/rules/requirement-is-verifiable.mdc) — Agent decides. A requirement says how it is checked. The scenario, the architecture style, and the legal basis stay in their plugins.

## Agents

- [**plugin-security**](https://github.com/ADRenaline-Suite/plugin-security/blob/main/agents/plugin-security.md) — Use when the request asks to classify one threat or to write a verifiable security requirement.

## Token budget

- **FIXED-TAX** — This plugin: `0` tokens from `alwaysApply: true` rules (unless noted below). Suite target: under ~1500 tokens/turn across installed plugins. See `adrenaline/software-architect/012-adr-presupuesto-contexto-tokens.md`.
- Rules listed above are **Agent decides** (`alwaysApply: false`) unless a line says **Always**.
- **⚠️ HEAVY** — Prefer a dedicated chat for large references or multi-file design/architecture/context refreshes. Do not mix with unrelated implementation.
- Skills and subagents do not inject their full body every turn; cost appears when they are used.

## Output

- Repository: [**ADRenaline Security**](https://github.com/ADRenaline-Suite/plugin-security).
- Folder: `adrenaline/security/`. One named subject goes in `<subject>/`. `<NNN>` is monotonic across the whole folder.

## Not in this plugin

- Test scenario → ADRenaline plugin-qa-engineer.
- Architecture style → [**ADRenaline plugin-software-architect**](https://github.com/ADRenaline-Suite/plugin-software-architect).
- Legal basis → ADRenaline plugin-privacy.
- Use case → ADRenaline plugin-project-manager.
