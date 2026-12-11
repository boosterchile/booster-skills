# CLAUDE.md — booster-skills

Plugin de Claude Code (y marketplace de un solo plugin) con conocimiento de dominio opcional para la plataforma Booster AI: 9 skills, 7 subagentes de auditoría y el comando `/audit-completo`. Solo Markdown y JSON; no hay código ejecutable. Decide Felipe Vicencio.

## Comandos

No hay instalación de dependencias, lint, typecheck, tests ni build: el repo no tiene `package.json` ni scripts.

Probar el plugin (desde una sesión de Claude Code, según `README.md`):

```bash
/plugin marketplace add boosterchile/booster-skills
/plugin install booster-skills@booster-skills
/plugin list
```

Cómo probar un cambio local antes de publicarlo: por confirmar.

CI: no hay (`.github/workflows/` no existe).

## Trampas y decisiones

- La versión está en tres lugares que se cambian juntos: `.claude-plugin/plugin.json` (`version`), `.claude-plugin/marketplace.json` (`plugins[0].version`) y `CHANGELOG.md`; el `README.md` repite el resumen por versión y los conteos (9 skills, 7 subagentes, 1 comando).
- Versionado semántico y `CHANGELOG.md` en formato Keep a Changelog; cada cambio entra primero en `[Unreleased]`.
- El plugin no registra hooks desde la v0.5.0 (retirados a propósito, ver `CHANGELOG.md`). No se vuelven a agregar sin decisión explícita.
- Las descripciones de las skills (frontmatter `description`) deciden cuándo se activan. Desde la v0.5.0 se escriben con criterios objetivos y sin lenguaje enfático, porque el enfático provoca activaciones de más. Cambiar una descripción cambia el comportamiento.
- Los subagentes son de solo lectura sobre el código; su `Write` está acotado por instrucción a `audit-outputs/<agent>.md`.
- El plugin es apoyo opcional: el contrato normativo vive en el `CLAUDE.md` del repo que lo consume y gana ante cualquier skill (lo dice el `README.md`). Las skills describen ese otro repo (rutas, flujo de deploy, stack); desde aquí no se puede verificar que sigan vigentes, así que un cambio de contenido se contrasta con la fuente antes de escribirlo.
- Los nombres de skills, subagentes y del comando son contrato público para quien instala el plugin: renombrar o eliminar se pregunta.
- Publicación: quien instala lee el repo desde GitHub; si lo que llega a `main` queda disponible sin otro paso, o cómo se actualiza una instalación existente: por confirmar.

## Fuente de verdad

`README.md` (qué contiene el plugin y su relación con el contrato del repo consumidor) y `CHANGELOG.md` (qué cambió y por qué). Las decisiones de arquitectura citadas como ADR viven fuera de este repo. Nada de eso se reabre desde aquí; si un cambio lo contradice, detente y escala.

## Alcance y autonomía en este repo

- Sin preguntar: leer, editar, ramas (prefijos: por confirmar), commits, push de la rama de trabajo, PR en borrador.
- Requiere aprobación de Felipe Vicencio: fusionar a `main`, subir la versión, agregar o quitar skills, subagentes, comandos o hooks, cambiar la licencia.
- Nunca: push a `main`, force-push, `--admin`, saltar checks o hooks.

## Qué se impone solo (y qué no)

- CI: no hay.
- Protección de la rama principal: por confirmar.
- Permisos del repo (`.claude/settings.json`): no existe el archivo; nada bloqueado.
- Hooks locales: ninguno versionado.
- Solo texto (depende del agente): alcance, verificar antes de usar, nivel de terminado y cierre, y la coherencia de versión entre los tres archivos.

## Reglas comunes

Copia de las reglas generales (`~/.claude/CLAUDE.md` en los Mac de Felipe), porque las sesiones en la nube solo leen este archivo. Lo específico de este repo, arriba, manda sobre esta sección.

- Al empezar: `git fetch` y una rama creada desde la rama principal actualizada. Repite el pedido en una línea: qué harás y qué no, y con qué motivo si harás algo distinto.
- Alcance: haz exactamente lo pedido; lo no pedido se propone en una línea al cierre. Una sesión, un frente, una rama. Una decisión de producto abierta se pregunta una vez, con tu opción recomendada, antes de escribir código.
- Verificar antes de usar: toda función, ruta, columna, variable de entorno, flag o recurso se abre en su fuente antes de usarlo; lo que no abriste no lo escribas. «No lo encontré» no es «no existe»: busca por tres vías y di dónde. Ningún recurso se da por existente en otro entorno. Comentarios y documentación describen lo que el código hace hoy. Las cifras salen de un comando que muestras; lo estimado se dice.
- Antes de codificar: un cambio no trivial lleva plan con criterios de aceptación comprobables; la lógica crítica, test primero con rojo mostrado y referencia independiente de la implementación. Si el plan no sirve, detente y dilo.
- Autonomía: sin preguntar, leer, editar, ramas, commits, push de tu rama, PR en borrador y poner la rama al día con un merge de la principal. Pregunta una vez, con tu opción recomendada, por contratos públicos, migraciones que tocan datos, dependencias nuevas y deuda deliberada. Nunca, salvo que este archivo lo autorice: push a la rama principal, force-push, `--admin`, `--no-verify` u otra forma de saltar checks, fusionar, desplegar a producción, aplicar infraestructura o escribir en bases de producción, leer o escribir secretos. Lo que `.claude/settings.json` bloquea no se intenta por otra vía (`git -C`, `sh -c`, la API de GitHub).
- Bloqueo: unos 4 intentos con enfoques distintos; después detente y escala con qué probaste y qué falló. No cierres un turno con una pregunta si puedes seguir con lo que no depende de la respuesta.
- Trabajo en paralelo: una sesión por worktree (`claude -w <nombre>`); en un checkout nuevo corre primero el comando de instalación.
- Terminado: declara el nivel con evidencia (código: los comandos de verificación de arriba corridos en el momento; main: fusionado con los checks en verde; staging, si existe; prod: criterio comprobado con un dato real). Antes de declarar código, pide una revisión independiente (`/code-review` o un subagente que no escribió el cambio), contrastada con la spec si existe. Sin placeholders, `TODO` ni `catch` que traguen errores; un test que no puede fallar no es evidencia.
- Comunicación: en español; evidencia antes que narrativa; lo inferido se marca como inferido; una violación de estas reglas se declara.
- Cierre: cada entrega termina con este bloque y nada después:

      ## Cierre
      - Pedido: <una línea>
      - Hecho: <qué quedó, con PR o commit>
      - Nivel: código | main | staging | prod verificado
      - Evidencia: <comando y resultado, o enlace>
      - Sin verificar: <lista, o «nada»>
      - Te toca: <una decisión con mi opción recomendada, o «nada»>
