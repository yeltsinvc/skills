# skills

Colección de skills reutilizables para Claude Code.

Cada carpeta es un skill independiente con un `SKILL.md` (frontmatter `name` + `description`) y, opcionalmente, archivos de referencia en `references/`.

## Instalación

Copia la carpeta del skill que quieras dentro de tu directorio de skills de Claude Code:

```bash
# skills personales (todos los proyectos)
cp -r infra-architect ~/.claude/skills/

# o skills de un proyecto concreto
cp -r infra-architect <proyecto>/.claude/skills/
```

Reinicia Claude Code para que detecte el nuevo skill.

## Skills disponibles

| Skill | Qué hace |
|---|---|
| [`infra-architect`](infra-architect/) | Evalúa y recomienda la mejor infraestructura para cualquier aplicación (greenfield o existente), agnóstico de proveedor: ajusta la arquitectura al tipo de app, su etapa, escala, sensibilidad de datos y restricciones, en vez de imponer un stack fijo. |
