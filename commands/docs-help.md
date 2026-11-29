---
name: docs-help
description: "ADRenaline. Help: catalog of plugin-documentation (skills, rules, commands, agents)."
---

# Help — ADRenaline Documentation

Print this catalog as the reply. Do not run any skill or command. Do not invent entries that are not listed. If a component was added to the plugin and is missing here, add one line from its frontmatter `description` and say the catalog was refreshed.

When this help command is the first command in the message, every command, skill, or rule named after it is the subject of the help. Do not run those names. Do not print the full catalog. For each name, in the order given, print its catalog line (the linked id and the sentence). When the README has a heading for that command, also print the paragraphs under that heading, up to the next heading. A skill name uses the skill's catalog line and the README group that names that skill, up to its first command heading. A name that is not in this catalog is one line: it is not in this plugin. Do not invent what it does, and do not write a file.

Write the sentences in the language of the request. Keep command names, file ids, and every URL unchanged. Every id is a markdown link to the GitHub URL on its line. Do not print a repository `name` as the visible label of a plugin.

Keep the section headings, in this order: Plugin, Commands, Skills, Rules, then Agents, Hooks, and MCP when the plugin has them, then Output, then Not in this plugin. The title and the Plugin line show `ADRenaline` plus the `displayName`, then one sentence on what the plugin does. Under Commands, group the lines by the skill named in the line. Each group opens with that skill name linked to its SKILL.md. One line per item: the linked id, then the sentence. Output links this plugin's GitHub repository under that same label. A plugin under Not in this plugin uses `ADRenaline` plus its short name, and links to `https://github.com/<owner>/<other-plugin>` only when that repository exists.

## Plugin

- [**ADRenaline Documentation**](https://github.com/ADRenaline-Suite/plugin-documentation/blob/main/README.md) — Writes one document of one Diátaxis type and points at it from the project's doc index.

## Commands

- [**/docs-help**](https://github.com/ADRenaline-Suite/plugin-documentation/blob/main/README.md) — This help (one-line catalog of the plugin).
- [**write-document**](https://github.com/ADRenaline-Suite/plugin-documentation/blob/main/skills/write-document/SKILL.md) — Writes one reader document in one Diátaxis type.
- [**/docs-tutorial**](https://github.com/ADRenaline-Suite/plugin-documentation/blob/main/skills/write-document/references/tutorial.md) — Tutorial: a lesson that leads to one first success.
- [**/docs-how-to**](https://github.com/ADRenaline-Suite/plugin-documentation/blob/main/skills/write-document/references/how-to.md) — How-to: steps to a result the reader already understands. A runbook is this type.
- [**/docs-reference**](https://github.com/ADRenaline-Suite/plugin-documentation/blob/main/skills/write-document/references/reference.md) — Reference: the facts, looked up, including an API page that cites the contract.
- [**/docs-explanation**](https://github.com/ADRenaline-Suite/plugin-documentation/blob/main/skills/write-document/references/explanation.md) — Explanation: why it is this way, for a reader who is not trying to do a task.

## Skills

- [**write-document**](https://github.com/ADRenaline-Suite/plugin-documentation/blob/main/skills/write-document/SKILL.md) — Writes one reader document in one Diátaxis type.

## Rules


- [**output-folder**](https://github.com/ADRenaline-Suite/plugin-documentation/blob/main/rules/output-folder.mdc) — Agent decides. Every file goes in `adrenaline/documentation/` (or outputDirs["plugin-documentation"] in .cursor/adrenaline.json).
- [**finish-the-task**](https://github.com/ADRenaline-Suite/plugin-documentation/blob/main/rules/finish-the-task.mdc) — Agent decides. Finish the task. A missing input is created from the project and the practice. Plugins do not stop each other.

- [**one-type**](https://github.com/ADRenaline-Suite/plugin-documentation/blob/main/rules/one-type.mdc) — Agent decides. One document has one Diátaxis type. A runbook is a how-to. Marketing stays out.

## Agents

- [**plugin-documentation**](https://github.com/ADRenaline-Suite/plugin-documentation/blob/main/agents/plugin-documentation.md) — Use when the request asks for one reader document in one Diátaxis type.

## Token budget

- **FIXED-TAX** — This plugin: `0` tokens from `alwaysApply: true` rules (unless noted below). Suite target: under ~1500 tokens/turn across installed plugins. See `adrenaline/software-architect/012-adr-presupuesto-contexto-tokens.md`.
- Rules listed above are **Agent decides** (`alwaysApply: false`) unless a line says **Always**.
- **⚠️ HEAVY** — Prefer a dedicated chat for large references or multi-file design/architecture/context refreshes. Do not mix with unrelated implementation.
- Skills and subagents do not inject their full body every turn; cost appears when they are used.

## Output

- Repository: [**ADRenaline Documentation**](https://github.com/ADRenaline-Suite/plugin-documentation).
- Folder: `adrenaline/documentation/`. One named subject goes in `<subject>/`. `<NNN>` is monotonic across the whole folder.

## Not in this plugin

- HTTP contract → ADRenaline plugin-apis.
- Use case → ADRenaline plugin-project-manager.
- Interface copy → ADRenaline plugin-ux-writing.
