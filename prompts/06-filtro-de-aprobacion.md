# 06 · Filtro de aprobación

Nada sale sin tu sí.

**Lo que obtienes:** los permisos, las aprobaciones y el botón de paro.

## Pega esto en Claude Code

```text
Configura el filtro de aprobación de mi equipo de agentes.

1) Escribe config/permissions.yaml con dos listas: allowed_without_asking (leer archivos, correr scripts/check_handoff.py, y crear o actualizar archivos dentro de workspace/, tasks/, research/, drafts/, handoffs/, reviews/, approvals/, evals/ (menos rubric.yaml), audits/ y logs/) y needs_approval (enviar correos o mensajes, publicar, hacer pagos, borrar archivos, sobrescribir archivos fuera de esas carpetas, cambiar CLAUDE.md, .claude/agents/, config/ o evals/rubric.yaml, correr comandos que toquen algo fuera de esta carpeta).

2) Agrega una regla a CLAUDE.md: antes de cualquier acción de needs_approval, el Líder escribe approvals/pending.md con acción, destino, archivo, calificación y reversible (sí o no), y se detiene. Ejecuta la acción solo después de que yo responda APROBAR <task-id>. RECHAZAR <task-id> la cancela. Registra cada decisión con la hora en approvals/log.md.

3) Agrega la regla STOP: si existe STOP.flag en la raíz del proyecto, cada agente se detiene al terminar lo que está escribiendo.

Muéstrame una solicitud de ejemplo para un correo de prueba y espera.
```


**Sigue:** [07 · Ensayo general](07-ensayo-general.md)
