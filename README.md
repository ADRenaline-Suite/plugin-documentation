<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="README.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

# Documentation (`plugin-documentation`)

Writes one document of one Diátaxis type and points at it from the project's doc index.

The instructions are in English. The file the plugin saves follows the language of the request. Files go in `adrenaline/documentation/`.

## /docs-tutorial

A lesson that ends on one first success.

## /docs-how-to

Numbered steps to a result the reader already understands. A runbook is this type.

## /docs-reference

Facts to look up. An API page cites the contract. It does not redefine it.

## /docs-explanation

Why it is this way, with no procedure.

## Help

## /docs-help

The catalog of this plugin. It does not write a file.

## Who it is for

Someone who is writing for a reader with one job: learn, solve, look up, or understand. The HTTP contract stays with `plugin-apis`. The use case stays with `plugin-project-manager`. Interface copy stays with `plugin-ux-writing`. This plugin does not copy their skills.

## What it includes

Portable, for any agent that follows [Agent Skills](https://agentskills.io/specification):

- `write-document` writes one document in one Diátaxis type.

Cursor and Claude Code: the commands above. In Cursor, `/docs-tutorial`. In Claude Code, `/plugin-documentation:docs-tutorial`.

- One agent, `plugin-documentation`. It follows this plugin's skills and names when to ask another plugin. The method stays in the skill.

Cursor only: rules `output-folder`, `one-type`. Claude Code does not load rules. The same restrictions are in the skills.

## Install

In Cursor, install the plugin from this repository in Customize.

In Claude Code:

```text
claude plugin marketplace add ADRenaline-Suite/plugin-documentation
claude plugin install plugin-documentation@plugin-documentation
```

To try a local copy, start Claude Code with `claude --plugin-dir <path to this repository>`.

## Example

Ask `/docs-how-to` and name the result. The file is the procedure. Say it is a runbook when the reader will follow it in an incident. The project's `docs/` tree stays where it is.

## Configuration

The document goes in `adrenaline/documentation/`. When `docs/README.md` already exists, a link is added there. One named subject goes in `<subject>/`.

## License

MIT. Copyright (c) 2026 Ricardo Plascencia.

