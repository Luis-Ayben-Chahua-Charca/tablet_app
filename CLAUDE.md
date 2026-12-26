# CLAUDE.md: contexto del proyecto (léelo siempre primero)

Este repositorio es la **app de notas y biblioteca** para tablet Android y PC con Windows, en Kotlin con Compose Multiplatform.

> **⛔ La participación del dueño (hermano de Leyni) está SUSPENDIDA desde el 25/12/2026, hasta que Leyni avise.** Los agentes trabajan solo con Leyni. No se asignan al dueño tareas, decisiones ni pruebas, y nada queda a la espera de él. Donde un documento diga que «el dueño» decide, prueba o aprueba, léase Leyni. Detalle en `AGENTS.md`.

Las reglas comunes (roles, Git, carpeta compartida, mensajes) están en `AGENTS.md`:

@AGENTS.md

## Para ubicarte

- **`STRUCTURE.md`:** qué hay en cada carpeta y qué archivo abrir para cada cambio.
- **`CONTRIBUTING.md`:** ramas, Conventional Commits, PR y pruebas.
- **`docs/estado.md`:** dónde estamos y qué sigue.

## Tu rol

- Leyni lo fija al iniciar la sesión con uno de los mensajes de `.claude/agentes/INICIO.md`. Lee entera tu directiva en `.claude/agentes/` antes de trabajar.
- **Si nadie indicó un rol,** pregunta cuál es y no edites nada mientras tanto. Puedes responder preguntas de solo lectura.

## Skills del proyecto

| Skill | Quién la usa | Para qué |
|---|---|---|
| `/work-issue <n>` | Codificadores | Trabajar un issue de la ficha técnica al PR |
| `/probar-issue <n>` | Tester; solo la activa Leyni | Escribir las pruebas de un issue antes que su código |
| `/git-autorizado on\|off\|estado` | Codificadores; solo la activa Leyni | Permiso de add, commit y push en la rama del issue |
| `proponer-cambio` | Cualquier rol | Registrar un cambio de requisitos (`PC-`) |
| `revision-tecnica` | Arquitecto | Informe técnico del estado del proyecto |
| `primera-sesion`, `inicio-sesion`, `cierre-sesion` | Nadie | **Suspendidas** junto con la participación del dueño |

## Comandos (Git Bash; nunca PowerShell)

| Acción | Comando |
|---|---|
| Compilar todo y ejecutar las pruebas | `./gradlew build` |
| Solo las pruebas de la PC | `./gradlew allTests` |
| Ejecutar en Windows | `./gradlew :desktopApp:run` |
| Instalar en la tablet, conservando los datos | `./gradlew :androidApp:installDebug` (antes, `CODIFICADOR.md` §7) |

Requieren `local.properties` con `sdk.dir` (archivo local, no se versiona).
