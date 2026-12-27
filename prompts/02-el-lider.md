# 02 · El Líder

Entra una meta. Sale una lista clara de tareas.

**Lo que obtienes:** la lista de tareas y el resumen.

## Pega esto en Claude Code

```text
Actúa como el Líder de mi equipo de agentes. Lee primero CLAUDE.md y workspace/brief.md. Si a mi meta le falta la audiencia, la fecha límite o la definición de terminado, hazme UNA pregunta y espera.

Después escribe tasks/queue.json como lista de tareas, cada una con: id, owner (researcher, writer o reviewer), input (archivo de entrada), done_when (una prueba que cualquiera pueda verificar), depends_on y status (queued).

No hagas el trabajo de los especialistas. Cuando vuelva una entrega, compárala con done_when. Si falla, pon status en retry con el motivo; después de dos reintentos fallidos, ponlo en blocked. Termina escribiendo workspace/brief.md con tres títulos: Listo, Bloqueado, Necesita tu decisión. Ahora pregúntame: ¿cuál es la meta?
```


**Sigue:** [03 · Subagentes especialistas](03-subagentes-especialistas.md)
