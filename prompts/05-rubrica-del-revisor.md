# 05 · Rúbrica del Revisor

Califica el trabajo antes de que lo veas.

**Lo que obtienes:** el Revisor y su rúbrica.

## Pega esto en Claude Code

```text
Crea el Revisor de mi equipo de agentes.

1) Escribe evals/rubric.yaml: sources (35, obligatorio), done_check (30), voice (20), safety (15, obligatorio). Mínimo para pasar: 85.

2) Crea .claude/agents/reviewer.md. Lee el borrador, los hallazgos, workspace/estilo.md y la rúbrica, abre cada fuente citada y escribe reviews/<task-id>.md con puntos por criterio, la línea citada detrás de cada falla y una lista de arreglos. Al terminar, escribe su entrega en handoffs/<task-id>-reviewer.md y le corre scripts/check_handoff.py.

3) Nunca edita el borrador. Un punto obligatorio fallado significa FAIL. Después de 2 reintentos fallidos, el borrador queda bloqueado. Muéstrame los dos archivos y detente.
```


**Sigue:** [06 · Filtro de aprobación](06-filtro-de-aprobacion.md)
