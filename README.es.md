<p align="right">Idioma:&emsp;<a href="README.md" style="vertical-align:middle"><img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-off.svg" align="middle" style="vertical-align:middle"></a> <img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-on.svg" align="middle" style="vertical-align:middle"></p>

# Seguridad (`plugin-security`)

Clasifica una amenaza con STRIDE y escribe el requisito ASVS 5 que se puede comprobar. No ejecuta la prueba.

Las instrucciones están en inglés. El archivo que guarda el plugin sigue el idioma del pedido. Los archivos van en `adrenaline/security/`.

## /sec-stride

Un elemento, una clase STRIDE y qué sale mal.

## /sec-application

Un control ASVS 5.0.0, nivel 2 salvo que el producto haya fijado otro, y la evidencia que mostraría que se sostiene.

## /sec-change

Qué debe seguir siendo cierto en este cambio.

## /sec-llm

Las acciones que una llamada a un modelo puede hacer. Se usa solo cuando el producto ya llama a un modelo.

## Ayuda

## /sec-help

El catálogo de este plugin. No escribe un archivo.

## Para quién es

Quien necesita un control que un verificador puede comprobar. El escenario que lo ejercita queda en `plugin-qa-engineer`. El estilo de arquitectura queda en `plugin-software-architect`. La base legal queda en `plugin-privacy`. Este plugin no copia sus skills.

## Qué incluye

Portable, para cualquier agente que siga [Agent Skills](https://agentskills.io/specification):

- `model-threats` clasifica una amenaza y la cierra en un requisito o en un riesgo aceptado.
- `specify-requirements` escribe el requisito de la aplicación, de un cambio o de una llamada a un modelo.

Cursor y Claude Code: los commands de arriba. En Cursor, `/sec-stride`. En Claude Code, `/plugin-security:sec-stride`.

- Un agente, `plugin-security`. Sigue los skills de este plugin y dice cuándo pedir otro plugin. El método se queda en el skill.

Solo Cursor: las rules `output-folder`, `requirement-is-verifiable`. Claude Code no carga rules. Las mismas restricciones están en los skills.

## Instalar

En Cursor, instala el plugin desde este repositorio en Customize.

En Claude Code:

```text
claude plugin marketplace add ADRenaline-Suite/plugin-security
claude plugin install plugin-security@plugin-security
```

Para probar una copia local, arranca Claude Code con `claude --plugin-dir <ruta de este repositorio>`.

## Ejemplo

Pide `/sec-application` y nombra el endpoint. El archivo cita el identificador ASVS y la evidencia. Un rol se escribe solo cuando lo nombraste para ese asunto.

## Configuración

Los archivos van en `adrenaline/security/`. Un servicio nombrado va en `<subject>/`. El nivel por defecto es ASVS 5.0.0 L2.

## Licencia

MIT. Copyright (c) 2026 Ricardo Plascencia.

