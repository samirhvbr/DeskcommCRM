---
impacto: nada_mudou
secao: corrigido
titulo: Scheduled pauses use the organization's time zone
---

If the CRM cannot load a valid time zone for your organization, the pause
dialog now shows a warning. It used to assume São Paulo time when the lookup
failed, which could shift the start and end of a pause. Reopen the dialog to
retry once the time zone is available.

Credit: @samirhvbr.
