<p align="right">Idioma:&emsp;<a href="README.md" style="vertical-align:middle"><img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-off.svg" align="middle" style="vertical-align:middle"></a> <img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-on.svg" align="middle" style="vertical-align:middle"></p>

# Documentación (`plugin-documentation`)

Escribe un documento de un tipo Diátaxis y lo señala desde el índice de documentos del proyecto.

Las instrucciones están en inglés. El archivo que guarda el plugin sigue el idioma del pedido. Los archivos van en `adrenaline/documentation/`.

## /docs-tutorial

Una lección que termina en un primer éxito.

## /docs-how-to

Pasos numerados hacia un resultado que quien lee ya entiende. Un runbook es este tipo.

## /docs-reference

Hechos para consultar. Una página de API cita el contrato. No lo redefine.

## /docs-explanation

Por qué es así, sin procedimiento.

## Ayuda

## /docs-help

El catálogo de este plugin. No escribe un archivo.

## Para quién es

Quien escribe para un lector con un trabajo: aprender, resolver, consultar o entender. El contrato HTTP queda en `plugin-apis`. El caso de uso queda en `plugin-project-manager`. El texto de interfaz queda en `plugin-ux-writing`. Este plugin no copia sus skills.

## Qué incluye

Portable, para cualquier agente que siga [Agent Skills](https://agentskills.io/specification):

- `write-document` escribe un documento en un tipo Diátaxis.

Cursor y Claude Code: los commands de arriba. En Cursor, `/docs-tutorial`. En Claude Code, `/plugin-documentation:docs-tutorial`.

- Un agente, `plugin-documentation`. Sigue los skills de este plugin y dice cuándo pedir otro plugin. El método se queda en el skill.

Solo Cursor: las rules `output-folder`, `one-type`. Claude Code no carga rules. Las mismas restricciones están en los skills.

## Instalar

En Cursor, instala el plugin desde este repositorio en Customize.

En Claude Code:

```text
claude plugin marketplace add ADRenaline-Suite/plugin-documentation
claude plugin install plugin-documentation@plugin-documentation
```

Para probar una copia local, arranca Claude Code con `claude --plugin-dir <ruta de este repositorio>`.

## Ejemplo

Pide `/docs-how-to` y nombra el resultado. El archivo es el procedimiento. Di que es un runbook cuando quien lee lo seguirá en un incidente. El árbol `docs/` del proyecto se queda donde está.

## Configuración

El documento va en `adrenaline/documentation/`. Cuando `docs/README.md` ya existe, se añade ahí un enlace. Un asunto nombrado va en `<subject>/`.

## Licencia

MIT. Copyright (c) 2026 Ricardo Plascencia.

