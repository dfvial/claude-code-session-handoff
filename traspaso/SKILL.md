---
name: traspaso
description: Activar al cerrar una sesión larga para generar el .md de traspaso de contexto antes de /clear, o al retomar trabajo desde un traspaso existente ("cerremos la sesión", "generá el traspaso", "retomá desde el traspaso").
user-invocable: true
---

# traspaso

Skill que custodia el traspaso de contexto entre sesiones de Claude Code. Su
objetivo es que una sesión nueva pueda continuar un trabajo sin el historial de
la anterior, partiendo de un archivo de traspaso curado en vez de arrastrar
contexto viejo (que cuesta tokens y degrada la calidad de las respuestas).

## Ubicación y nombre del archivo

- Los traspasos viven en `traspasos/` en la raíz del proyecto actual (crear la
  carpeta si no existe). Si el proyecto no tiene una raíz clara (no es un repo
  git ni tiene marcador de proyecto), usar `traspasos/` en el directorio de
  trabajo actual.
- El usuario puede indicar otra ubicación en cualquier momento — esa manda y se
  recuerda para el resto de la sesión.
- El nombre es `<tema>-<YYYY-MM-DD>.md`, con `<tema>` descriptivo en
  kebab-case (ej. `migracion-api-2026-07-06.md`).
- Si ya existe un traspaso del mismo tema, se actualiza ese archivo en vez de
  crear uno nuevo; la fecha del nombre se conserva y el contenido refleja el
  estado vigente.

## Comportamientos esperados por caso

### Cuando el usuario pide generar un traspaso (cierre de sesión)

El resultado es un archivo escrito para un lector que no vio nada de la
conversación. Un buen traspaso cumple:

- **Objetivo**: qué se está haciendo y para qué/quién, en 2-3 líneas.
- **Estado actual**: qué está terminado y validado, con referencias concretas
  (archivos, documentos, tickets, secciones).
- **Decisiones tomadas**: cada decisión con su porqué en una línea. Incluye lo
  **descartado** y por qué — es lo primero que una sesión nueva vuelve a
  proponer si no lo sabe. Esta sección es la más valiosa del traspaso.
- **Pendientes**: qué falta, en orden; si algo está bloqueado, qué lo bloquea.
- **Contexto operativo**: rutas de archivos, links, convenciones o
  restricciones que apliquen a este trabajo.
- **Próximo paso inmediato**: la primera acción concreta de la próxima sesión,
  redactada como instrucción ejecutable.

Reglas de calidad del contenido:

- Solo estado vigente. No narra el recorrido ni los intentos fallidos, salvo
  como decisión descartada.
- No duplica lo que ya está escrito en un documento del repo o del proyecto:
  lo referencia. Un traspaso que copia contenido queda desactualizado.
- Cabe en ~1 página. Si no entra, está incluyendo proceso, no contexto.
- Al terminar, se informa al usuario la ruta del archivo y se le recuerda que
  ya puede hacer `/clear`.

### Cuando el usuario pide retomar desde un traspaso

- Si el usuario no indica el archivo, se lista el contenido de la carpeta de
  traspasos y se propone el más reciente o el que matchea el tema mencionado.
- Se lee el archivo completo y se confirma al usuario, en 3-4 líneas, el estado
  entendido y el próximo paso, **antes** de continuar con el trabajo. Esa
  confirmación permite detectar traspasos incompletos a tiempo.
- Si el traspaso referencia documentos del repo/proyecto, se leen los que sean
  necesarios para el próximo paso — no todos por default.

### Cuando la sesión no amerita traspaso

- Si la conversación es corta o el contexto cabe en un par de líneas, se le
  dice al usuario que un traspaso no aporta y se le ofrece el resumen inline
  para que lo pegue donde quiera, en vez de generar un archivo.

### Cuando el trabajo continúa un traspaso anterior

- Al cerrar una sesión que partió de un traspaso, se actualiza ese mismo
  archivo (estado, decisiones nuevas, pendientes) en vez de crear otro. Las
  decisiones descartadas anteriores se conservan.
