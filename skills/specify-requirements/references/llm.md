# Model-call requirement

<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="llm.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

[🏠 Security](../../../README.md)

The model can change a database or a remote because the prompt said so.

## Steps

1. Use this piece only when the product calls a model. Otherwise write nothing.
2. State the actions the call may take. A write, a delete, a deploy, or a send needs a human phrase in the same turn. Point at `plugin-action-confirmation`. Do not copy its skill.
3. Cite LLM06:2025 for excessive agency. Do not cite the whole top 10.

## Rules

1. Do not add a model the product does not call.

## Template

## Call

## Allowed actions

## Writes

## LLM id

## Assumed

## Done

- [ ] The use case or the source this piece requires is named, or the file was not written.
- [ ] Every heading above is filled or marked as a gap. `proposed` when a gap remains.
- [ ] Nothing was invented: no field, no error, no date, no role, no legal basis.
- [ ] The subject folder and `STATUS.md` follow the skill.

Close the reply with what was written, where, and what is still a gap.
