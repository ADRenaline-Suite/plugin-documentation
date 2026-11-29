---
name: write-document
description: Escribe un documento para el lector en un tipo Diátaxis.
---

<p align="right">Idioma:&emsp;<a href="SKILL.md" style="vertical-align:middle"><img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-off.svg" align="middle" style="vertical-align:middle"></a> <img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-on.svg" align="middle" style="vertical-align:middle"></p>

[🏠 Documentation](../../README.md)

# Escribe un documento para el lector en un tipo Diátaxis

Quien lee hace un trabajo: aprender, resolver, consultar o entender. El documento hace ese único trabajo.

Source: Diátaxis (https://diataxis.fr/). Los cuatro tipos son todo el marco.

## Antes de escribir

1. Lee solo la referencia que nombra este command: [tutorial](references/tutorial.md), [how-to](references/how-to.md), [reference](references/reference.md) o [explanation](references/explanation.md).
2. Un runbook usa how-to. Un getting-started usa tutorial cuando enseña un primer éxito, y explicación cuando solo orienta. Di cuál.

References: [tutorial](references/tutorial.md), [how-to](references/how-to.md), [reference](references/reference.md), [explanation](references/explanation.md).

## Entrega

El documento numerado va en la carpeta de salida. Si el proyecto ya guarda un índice en `docs/README.md`, añade ahí un enlace. No muevas `docs/`. Una página de marketing no es un tipo de documento.

Cada archivo de este skill va en `adrenaline/documentation/`, o en `outputDirs["plugin-documentation"]` si `.cursor/adrenaline.json` da una ruta relativa válida. Si `adrenaline/documentation/` aún no existe y `documentation/` en la raíz del proyecto ya tiene el `ORIGIN.json` o el `STATUS.md` de este plugin, sigue escribiendo ahí y dilo.

Si la persona nombra un proyecto, una app, un servicio o un dominio, el archivo de ese asunto va en `<subject>/`. Un archivo de todo el producto se queda en la raíz de la salida. `<NNN>` es el siguiente número libre en toda la carpeta. La celda `archivo` es `<subject>/<file>` cuando hay asunto (`adrenaline/software-architect/008-adr-asunto-subcarpeta.md`).

Escribe `ORIGIN.json` junto a `STATUS.md` al crear la carpeta, y otra vez solo si falta o un campo difiere. Campos: `suite` `ADRenaline-Suite`, `plugin` `plugin-documentation`, `repository` `https://github.com/ADRenaline-Suite/plugin-documentation`, `convention` `adr-001`. No es un archivo `<NNN>` y no tiene fila en `STATUS.md`.

Lee primero el proyecto: código, reglas y archivos accepted. Un dato que la tarea necesita y el proyecto no tiene se escribe en este turno a partir del pedido y de la práctica de este plugin, se anota como supuesto y el trabajo sigue. Un dato de código que no se leyó queda "not observed". Una medición que nadie corrió, una cita que nadie dijo, una base legal que nadie dio y la frase de confirmación de una escritura remota se quedan en blanco. "None." llena un título que no aplica.

## Done

- [ ] Solo se aplicó la referencia de este command.
- [ ] La carpeta de salida, la subcarpeta del asunto, `ORIGIN.json` y `STATUS.md` coinciden con las reglas de entrega.
- [ ] Un dato que faltaba se creó a partir del pedido y de la práctica, o se dejó en blanco solo cuando aún no puede existir.

## Example

Un pedido que nombra la pieza escribe esa pieza. Un dato que falta se crea en este turno a partir del pedido y de la práctica. La tarea no se deja a medias.
