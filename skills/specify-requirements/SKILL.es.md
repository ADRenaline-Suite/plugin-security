---
name: specify-requirements
description: Escribe un requisito de seguridad verificable para la aplicación, para un cambio o para una llamada a un modelo.
---

<p align="right">Idioma:&emsp;<a href="SKILL.md" style="vertical-align:middle"><img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-off.svg" align="middle" style="vertical-align:middle"></a> <img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-on.svg" align="middle" style="vertical-align:middle"></p>

[🏠 Security](../../README.md)

# Escribe un requisito de seguridad verificable para la aplicación, para un cambio o para una llamada a un modelo

El requisito nombra el control y la evidencia. Nivel 2 salvo que el producto ya haya fijado otro.

Source: OWASP ASVS 5.0.0. OWASP SAMM 2.2.0 es el contexto de madurez, no una segunda lista para copiar. OWASP Top 10 for LLM Applications 2025, identificador LLM06:2025, solo cuando se llama a un modelo.

## Antes de escribir

1. Lee solo la referencia que nombra este command: [application](references/application.md), [change](references/change.md) o [llm](references/llm.md).
2. Omite la pieza LLM cuando el producto no llama a un modelo.

References: [application](references/application.md), [change](references/change.md), [llm](references/llm.md).

## Entrega

Cada archivo de este skill va en `adrenaline/security/`, o en `outputDirs["plugin-security"]` si `.cursor/adrenaline.json` da una ruta relativa válida. Si `adrenaline/security/` aún no existe y `security/` en la raíz del proyecto ya tiene el `ORIGIN.json` o el `STATUS.md` de este plugin, sigue escribiendo ahí y dilo.

Si la persona nombra un proyecto, una app, un servicio o un dominio, el archivo de ese asunto va en `<subject>/`. Un archivo de todo el producto se queda en la raíz de la salida. `<NNN>` es el siguiente número libre en toda la carpeta. La celda `archivo` es `<subject>/<file>` cuando hay asunto (`adrenaline/software-architect/008-adr-asunto-subcarpeta.md`).

Escribe `ORIGIN.json` junto a `STATUS.md` al crear la carpeta, y otra vez solo si falta o un campo difiere. Campos: `suite` `ADRenaline-Suite`, `plugin` `plugin-security`, `repository` `https://github.com/ADRenaline-Suite/plugin-security`, `convention` `adr-001`. No es un archivo `<NNN>` y no tiene fila en `STATUS.md`.

No inventes un dato que la persona no dio. Un título obligatorio sin dato queda como hueco y el archivo sigue `proposed`. "None." llena un título.

## Done

- [ ] Solo se aplicó la referencia de este command.
- [ ] La carpeta de salida, la subcarpeta del asunto, `ORIGIN.json` y `STATUS.md` coinciden con las reglas de entrega.
- [ ] Un dato obligatorio que falta es un hueco. El archivo sigue `proposed`.

## Example

Un pedido que nombra la pieza y su fuente escribe un archivo. Un pedido sin esa fuente no escribe nada y nombra el hueco.
