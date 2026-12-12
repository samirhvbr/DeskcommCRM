---
impacto: nada_mudou
secao: corrigido
titulo: The update agent warns about incomplete maintenance windows
---

If a minute or hour field in `SYSTEM_UPDATE_WINDOW` ends with a comma or a
slash, the agent now warns in `.update-agent.log` and runs the requested
update on the next check, as it does for other invalid windows. Previously,
it silently interpreted the unfinished expression and could delay the update.

Credit: @samirhvbr.
