# traspaso — handoff de contexto entre sesiones de Claude Code

Skill para [Claude Code](https://claude.com/claude-code) que resuelve un
problema puntual: cuando una sesión se pone larga, el contexto acumulado cuesta
tokens y degrada la calidad de las respuestas. La solución habitual es
`/clear`, pero eso borra también el estado de lo que estabas haciendo.

Esta skill genera un **archivo de traspaso** — un resumen curado, no una
transcripción — para que la próxima sesión (tuya o de otra persona) pueda
retomar el trabajo sin haber visto la conversación anterior. Cubre dos flujos:

- **Cerrar sesión**: generar el traspaso antes de hacer `/clear`.
- **Retomar sesión**: leer un traspaso existente y confirmar el estado antes
  de seguir trabajando.

## Instalación

Las skills de Claude Code viven en `~/.claude/skills/<nombre>/SKILL.md`.

```bash
git clone https://github.com/dfvial/claude-code-session-handoff.git
mkdir -p ~/.claude/skills
cp -r claude-code-session-handoff/traspaso ~/.claude/skills/traspaso
```

O, si prefieres mantenerla actualizada con `git pull` en vez de copiar:

```bash
git clone https://github.com/dfvial/claude-code-session-handoff.git ~/claude-code-session-handoff
ln -s ~/claude-code-session-handoff/traspaso ~/.claude/skills/traspaso
```

Verifica que quedó disponible:

```bash
claude
# dentro de la sesión:
/traspaso
```

Si no aparece, revisa que el archivo esté en
`~/.claude/skills/traspaso/SKILL.md` con el frontmatter intacto (`name`,
`description`, `user-invocable: true`).

## Uso

No hace falta invocar `/traspaso` explícitamente — la skill se activa sola
cuando el mensaje calza con su `description`. Frases que la disparan:

- "cerremos la sesión" / "generá el traspaso" → genera el archivo.
- "retomá desde el traspaso" / "seguí donde quedamos" → lee el más reciente (o
  el que menciones) y confirma el estado antes de continuar.

También puedes invocarla explícitamente con `/traspaso`.

### Dónde quedan los archivos

Por defecto, en `traspasos/` en la raíz del proyecto actual (se crea si no
existe). Si le dices a Claude que los guarde en otro lado ("guardá los
traspasos en `notas/handoff/`"), esa instrucción manda desde ese momento.

### Ejemplo de flujo

```
[sesión larga trabajando en una migración]
tú: cerremos la sesión, generá el traspaso
Claude: [escribe traspasos/migracion-api-2026-07-06.md con objetivo, estado,
         decisiones tomadas y descartadas, pendientes y próximo paso]
        Listo, guardado en traspasos/migracion-api-2026-07-06.md. Ya puedes
        hacer /clear.

[nueva sesión, o alguien más en el equipo]
tú: retomá desde el traspaso de la migración
Claude: [lista la carpeta, identifica el archivo, lo lee completo]
        Entendido: falta correr la migración en staging, bloqueado por acceso
        a la VPN. Próximo paso: pedir acceso a infra. ¿Seguimos con eso?
```

## Por qué un archivo curado y no la transcripción completa

Un traspaso que copia la conversación queda desactualizado apenas alguien
retoma y decide algo distinto. La skill fuerza una estructura fija (objetivo,
estado actual, decisiones tomadas **y descartadas**, pendientes, contexto
operativo, próximo paso inmediato) pensada para caber en ~1 página y sobrevivir
al paso del tiempo — no para narrar el proceso.

La sección de decisiones descartadas es la más valiosa: es lo primero que una
sesión nueva vuelve a proponer si no sabe que ya se evaluó y se dejó de lado.

## Personalización

El `SKILL.md` es un archivo de texto plano — ajústalo a tu flujo:

- Cambia la ubicación o convención de nombres por defecto.
- Agrega o quita secciones de la estructura del traspaso.
- Ajusta el criterio de "sesión no amerita traspaso" a tu propio umbral.

## Licencia

MIT — usa, copia y modifica libremente.
