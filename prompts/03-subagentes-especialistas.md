# 03 · Subagentes especialistas

Un archivo por agente. Un trabajo cada uno.

**Lo que obtienes:** el Investigador y el Redactor.

## Pega esto en Claude Code

```text
Crea mis subagentes especialistas como archivos en .claude/agents/. Antes de escribir, lee CLAUDE.md y enlista los especialistas que necesita el equipo.

Para cada agente escribe un frontmatter YAML con name, description (cuándo debe usarlo el Líder) y tools (solo lo que pide el trabajo), y luego un cuerpo con: Rol, Entradas (rutas exactas), Pasos, Archivo de salida, Entrega y Nunca hacer.

researcher.md: responde una pregunta con fuentes permitidas, escribe research/findings.md como DATO | FUENTE | FECHA | CONFIANZA y marca lo no confirmado como SIN VERIFICAR.

writer.md: lee research/findings.md y la guía de estilo en workspace/estilo.md, y escribe un borrador en drafts/<task-id>.md con cada dato ligado a su fuente.

Ningún agente puede enviar, publicar ni borrar. Muéstrame los dos archivos y espera mi OK.
```


**Sigue:** [04 · Contrato de entrega](04-contrato-de-entrega.md)
