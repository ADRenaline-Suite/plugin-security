# Requisito de llamada a un modelo

<p align="right">Idioma:&emsp;<a href="llm.md" style="vertical-align:middle"><img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-off.svg" align="middle" style="vertical-align:middle"></a> <img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-on.svg" align="middle" style="vertical-align:middle"></p>

[🏠 Security](../../../README.md)

El modelo puede cambiar una base o un remoto porque el prompt lo dijo.

## Pasos

1. Usa esta pieza solo cuando el producto llama a un modelo. Si no, no escribas nada.
2. Di las acciones que la llamada puede hacer. Una escritura, un borrado, un despliegue o un envío necesitan una frase humana en el mismo turno. Señala `plugin-action-confirmation`. No copies su skill.
3. Cita LLM06:2025 para agencia excesiva. No cites todo el top 10.

## Reglas

1. No añadas un modelo que el producto no llama.

## Plantilla

## Llamada

## Acciones permitidas

## Escrituras

## Id LLM

## Assumed

## Done

- [ ] El caso de uso o la fuente que esta pieza pide está nombrada, o el archivo no se escribió.
- [ ] Cada título de arriba está lleno o marcado como hueco. `proposed` si queda un hueco.
- [ ] No se inventó nada: ni un campo, ni un error, ni una fecha, ni un rol, ni una base legal.
- [ ] La subcarpeta del asunto y `STATUS.md` siguen el skill.

Cierra la respuesta con qué se escribió, dónde, y qué sigue siendo un hueco.
