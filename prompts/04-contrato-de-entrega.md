# 04 · Contrato de entrega

Cada resultado viaja como archivo.

**Lo que obtienes:** el esquema de entrega y el script que lo revisa.

## Pega esto en Claude Code

```text
Configura el contrato de entrega de mi equipo de agentes.

1) Reemplaza el esquema de entregas de CLAUDE.md por una sola sección "Esquema de entrega" con estos campos obligatorios: task_id, from, to, status (ready, blocked o needs_decision), output, evidence, done_check (pass o fail con motivo), open_questions.

2) Escribe scripts/check_handoff.py: lee un archivo de entrega, falla si falta o está vacío un campo obligatorio, falla si evidence está vacío, falla si status no es uno de los tres valores permitidos, e imprime PASS o FAIL con el motivo. Usa solo la librería estándar de Python.

3) Actualiza cada archivo de .claude/agents/ para que el agente escriba su entrega en handoffs/<task-id>-<agent>.md y le corra el script.

4) Prueba el script con una entrega válida y dos rotas (sin evidencia, status incorrecto). Muéstrame el resultado.
```


**Sigue:** [05 · Rúbrica del Revisor](05-rubrica-del-revisor.md)
