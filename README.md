<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="README.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

# Security (`plugin-security`)

Classifies one threat with STRIDE and writes the ASVS 5 requirement that can be checked. It does not run the test.

The instructions are in English. The file the plugin saves follows the language of the request. Files go in `adrenaline/security/`.

## /sec-stride

One element, one STRIDE class, and what goes wrong.

## /sec-application

An ASVS 5.0.0 control, level 2 unless the product set another, and the evidence that would show it holds.

## /sec-change

What this change must still keep true.

## /sec-llm

The actions a model call may take. Used only when the product already calls a model.

## Help

## /sec-help

The catalog of this plugin. It does not write a file.

## Who it is for

Someone who needs a control a verifier can check. The scenario that exercises it stays with `plugin-qa-engineer`. The architecture style stays with `plugin-software-architect`. The legal basis stays with `plugin-privacy`. This plugin does not copy their skills.

## What it includes

Portable, for any agent that follows [Agent Skills](https://agentskills.io/specification):

- `model-threats` classifies one threat and closes it on a requirement or an accepted risk.
- `specify-requirements` writes the requirement for the application, for a change, or for a model call.

Cursor and Claude Code: the commands above. In Cursor, `/sec-stride`. In Claude Code, `/plugin-security:sec-stride`.

- One agent, `plugin-security`. It follows this plugin's skills and names when to ask another plugin. The method stays in the skill.

Cursor only: rules `output-folder`, `requirement-is-verifiable`. Claude Code does not load rules. The same restrictions are in the skills.

## Install

In Cursor, install the plugin from this repository in Customize.

In Claude Code:

```text
claude plugin marketplace add ADRenaline-Suite/plugin-security
claude plugin install plugin-security@plugin-security
```

To try a local copy, start Claude Code with `claude --plugin-dir <path to this repository>`.

## Example

Ask `/sec-application` and name the endpoint. The file cites the ASVS identifier and the evidence. A role is written only when you named it for that subject.

## Configuration

Files go in `adrenaline/security/`. One named service goes in `<subject>/`. The default level is ASVS 5.0.0 L2.

## License

MIT. Copyright (c) 2026 Ricardo Plascencia.

