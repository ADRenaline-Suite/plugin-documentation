---
name: write-document
description: Writes one reader document in one Diátaxis type.
---

<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="SKILL.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

[🏠 Documentation](../../README.md)

# Writes one reader document in one Diátaxis type

The reader is doing one job: learning, solving, looking up, or understanding. The document does that one job.

Source: Diátaxis (https://diataxis.fr/). The four types are the whole framework.

## Before writing

1. Read only the reference this command names: [tutorial](references/tutorial.md), [how-to](references/how-to.md), [reference](references/reference.md), or [explanation](references/explanation.md).
2. A runbook uses how-to. A getting-started uses tutorial when it teaches a first success, and explanation when it only orients. Say which.

References: [tutorial](references/tutorial.md), [how-to](references/how-to.md), [reference](references/reference.md), [explanation](references/explanation.md).

## Delivery

The numbered document goes in the output folder. When the project already keeps an index at `docs/README.md`, add a link there. Do not move `docs/`. A marketing page is not a document type.

Every file this skill writes goes in `adrenaline/documentation/`, or in `outputDirs["plugin-documentation"]` when `.cursor/adrenaline.json` gives a valid relative path. If `adrenaline/documentation/` does not exist yet and `documentation/` at the project root already has this plugin's `ORIGIN.json` or `STATUS.md`, keep writing there and say so.

When the person names one project, app, service, or domain, put that subject's file in `<subject>/`. A file about the whole product stays at the output root. `<NNN>` is the next free number in the whole output folder. The `archivo` cell is `<subject>/<file>` when there is a subject (`adrenaline/software-architect/008-adr-asunto-subcarpeta.md`).

Write `ORIGIN.json` beside `STATUS.md` when the folder is created, and again only if it is missing or a field differs. Fields: `suite` `ADRenaline-Suite`, `plugin` `plugin-documentation`, `repository` `https://github.com/ADRenaline-Suite/plugin-documentation`, `convention` `adr-001`. It is not an `<NNN>` file and it has no row in `STATUS.md`.

Do not invent a fact the person did not give. A required heading with no fact stays a gap and the file stays `proposed`. "None." fills a heading.

## Done

- [ ] Only the reference for this command was applied.
- [ ] The output folder, the subject subfolder, `ORIGIN.json`, and `STATUS.md` match the delivery rules.
- [ ] A missing required fact is a gap. The file stays `proposed`.

## Example

A request that names the piece and its source writes one file. A request missing that source writes nothing and names the gap.
