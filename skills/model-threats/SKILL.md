---
name: model-threats
description: Classifies one threat with STRIDE and closes it on a requirement or an accepted risk.
---

<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="SKILL.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

[🏠 Security](../../README.md)

# Classifies one threat with STRIDE and closes it on a requirement or an accepted risk

One element, one threat. The class is one STRIDE letter. The end is a check or an accepted risk.

Source: STRIDE (Shostack, Threat Modeling: Designing for Security, 2014). OWASP ASVS 5.0.0.

## Before writing

1. Read [stride](references/stride.md). The element is something the person named (an endpoint, a store, a process).

References: [stride](references/stride.md).

## Delivery

Every file this skill writes goes in `adrenaline/security/`, or in `outputDirs["plugin-security"]` when `.cursor/adrenaline.json` gives a valid relative path. If `adrenaline/security/` does not exist yet and `security/` at the project root already has this plugin's `ORIGIN.json` or `STATUS.md`, keep writing there and say so.

When the person names one project, app, service, or domain, put that subject's file in `<subject>/`. A file about the whole product stays at the output root. `<NNN>` is the next free number in the whole output folder. The `archivo` cell is `<subject>/<file>` when there is a subject (`adrenaline/software-architect/008-adr-asunto-subcarpeta.md`).

Write `ORIGIN.json` beside `STATUS.md` when the folder is created, and again only if it is missing or a field differs. Fields: `suite` `ADRenaline-Suite`, `plugin` `plugin-security`, `repository` `https://github.com/ADRenaline-Suite/plugin-security`, `convention` `adr-001`. It is not an `<NNN>` file and it has no row in `STATUS.md`.

Do not invent a fact the person did not give. A required heading with no fact stays a gap and the file stays `proposed`. "None." fills a heading.

## Done

- [ ] Only the reference for this command was applied.
- [ ] The output folder, the subject subfolder, `ORIGIN.json`, and `STATUS.md` match the delivery rules.
- [ ] A missing required fact is a gap. The file stays `proposed`.

## Example

A request that names the piece and its source writes one file. A request missing that source writes nothing and names the gap.
