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

## Finish the task

Deliver what was asked. Fill missing facts from the project and this skill's practice. Do not invent wireframes, mocks, handoffs, use cases, copy files, or accessibility notes unless the person asked for them. Do not stop with only a Missing list.

## Delivery

Every file this skill writes goes in `adrenaline/security/`, or in `outputDirs["plugin-security"]` when `.cursor/adrenaline.json` gives a valid relative path. If `adrenaline/security/` does not exist yet and `security/` at the project root already has this plugin's `ORIGIN.json` or `STATUS.md`, keep writing there and say so.

When the person names one project, app, service, or domain, put that subject's file in `<subject>/`. A file about the whole product stays at the output root. `<NNN>` is the next free number in the whole output folder. The `archivo` cell is `<subject>/<file>` when there is a subject (`adrenaline/software-architect/008-adr-asunto-subcarpeta.md`).

Write `ORIGIN.json` beside `STATUS.md` when the folder is created, and again only if it is missing or a field differs. Fields: `suite` `ADRenaline-Suite`, `plugin` `plugin-security`, `repository` `https://github.com/ADRenaline-Suite/plugin-security`, `convention` `adr-001`. It is not an `<NNN>` file and it has no row in `STATUS.md`.

Read the project first: code, rules, and accepted files. A fact the task needs and the project does not have is written in this turn from the request and this plugin's practice, recorded as assumed, and the work continues. A fact about code that was not read stays "not observed". A measurement nobody ran, a quote nobody said, a legal basis nobody gave, and the confirm phrase for a remote write stay blank. "None." fills a heading that does not apply.

## Done

- [ ] Only the reference for this command was applied.
- [ ] The output folder, the subject subfolder, `ORIGIN.json`, and `STATUS.md` match the delivery rules.
- [ ] A missing input was created from the request and the practice, or left blank only when it cannot exist yet.

## Example

A request that names the piece writes that piece. A missing input is created in this turn from the request and the practice. The task is not left unfinished.
