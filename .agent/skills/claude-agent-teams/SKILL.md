---
name: Claude Agent Teams
description: Guía y configuración para orquestar equipos de agentes experimentales en Claude Code.
---

# Claude Agent Teams Skill

Este skill habilita la capacidad de coordinar múltiples sesiones de Claude Code trabajando en equipo sobre el Proyecto Dique.

## Configuración Requerida
Para usar este skill, el entorno debe tener habilitada la flag experimental.
En `settings.json`:
```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

## Protocolo de Orquestación
1. **Lead Agent**: Se encarga de la lista de tareas (`task list`), asignación y síntesis.
2. **Teammates**: Agentes independientes con su propio contexto.
3. **Comunicación**: Los agentes se envían mensajes directamente (`Shift+Down` para alternar).

## Casos de Uso en Proyecto Dique
- **Refactorización de Categorización**: Un agente en `app.js` (JS) y otro en `telegram_bot.py` (Python) para asegurar paridad.
- **Auditoría de Seguridad**: Un agente revisando logs y otro analizando el código del servidor de API.
- **Optimización de UI**: Un agente en CSS/Tailwind y otro en la lógica de estados de `app_remote_pi.js`.

## Comandos de Control
- `claude --teammate-mode in-process`: Inicia modo equipo en terminales estándar.
- "Clean up the team": Finaliza y limpia los recursos del equipo.
