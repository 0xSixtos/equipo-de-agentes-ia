# 08 · Auditoría semanal

Conserva lo que sirve. Arregla solo con tu sí.

**Lo que obtienes:** hasta tres arreglos por semana, con tu aprobación.

## Pega esto en Claude Code

```text
Haz la auditoría semanal de mi equipo de agentes. Lee logs/runs.csv, reviews/, approvals/log.md, evals/dry-run-report.md y los cambios que hice a mano en los borradores.

Busca fallas que se repitieron, arreglos que siempre hago yo, tareas que reintentaron o esperaron demasiado y reglas que ya no aplican.

Escribe audits/<fecha>.md con hasta tres arreglos, cada uno como ARREGLO | EVIDENCIA | ARCHIVO A CAMBIAR | RIESGO. No edites todavía ningún agente, CLAUDE.md ni la rúbrica. Espera mi respuesta por cada arreglo: aplicar, saltar o después.

Por cada arreglo que apruebe, respalda el archivo anterior, haz el cambio, corre todos los casos de evals/cases/ y consérvalo solo si ningún caso empeora. Registra en CHANGELOG.md cada cambio conservado o revertido, con fecha y motivo.
```


**Listo.** Repite esta auditoría cada semana.
