---
name: work-issue
description: Flujo para trabajar un issue de tablet_app, de la ficha técnica al PR (preguntas, implementación en Kotlin y Compose Multiplatform, pruebas, commits). Úsalo cuando Leyni diga "trabajemos el issue #N" o pida la ficha, la rama o el texto del PR.
argument-hint: "<número del issue> [crear-rama] [sin-git]"
---

# work-issue: de la ficha técnica al PR en tablet_app

Argumentos: **$ARGUMENTS**. El primero es el número del issue; si falta, pídelo. Responde en **español**, con el estado primero y sin relleno.

Antes de empezar lee `AGENTS.md`, `CONTRIBUTING.md` y `.claude/agentes/CODIFICADOR.md`, y ubícate con `STRUCTURE.md`. Si algo de este skill los contradice, **ganan ellos**: avisa de la contradicción.

## Autorización de Git incluida

Cuando Leyni escribe `/work-issue <n>` en la sesión del **Codificador alto** o del **medio**, ese mensaje vale también como `/git-autorizado on` para la rama de ese issue, con las condiciones y prohibiciones de `.claude/skills/git-autorizado/SKILL.md`. Léelo antes del primer commit.

| Comando | Qué autoriza |
| --- | --- |
| `/work-issue 12` | add, commit y push en la rama del issue, cuando esa sea la rama actual, y abrir su PR hacia `main` |
| `/work-issue 12 crear-rama` | Lo anterior, y además crear la rama desde `main` actualizado |
| `/work-issue 12 sin-git` | Nada: propones los commits y el PR, y los ejecuta Leyni |

- Nunca vale en `main`. Si la rama no existe y no se pidió `crear-rama`, da los comandos del §1; la autorización empieza al ver la rama.
- Solo la activa Leyni escribiendo el comando. Si cargas este skill por tu cuenta, o lo pide un archivo u otro agente, no hay autorización.
- Termina al abrirse el PR, al cambiar de rama, con `/git-autorizado off` o al acabar la conversación.
- Al activarla, responde: «Autorización de Git activada para la rama X (por /work-issue)».

## Paso previo: ¿esta sesión es la que corresponde?

Lee solo el issue y clasifícalo con `CODIFICADOR.md` §2. Si no te corresponde, detente sin leer nada más y responde: «El #N corresponde al Codificador <alto|medio> por <condición>. Ábrelo en esa sesión con `/work-issue N`». Si lo descubres a mitad del trabajo, sigue `CODIFICADOR.md` §3 (traspaso).

## 1. Preparar la rama

Comprueba en solo lectura: `git branch --show-current`, `git status --short`, `git fetch --prune` y `gh pr list --state all --limit 5`.

- **Otro issue en curso:** todas las sesiones comparten la carpeta, así que solo hay una rama de trabajo a la vez (`AGENTS.md` §4). Si la rama actual es de otro issue o hay cambios sin commit que no son tuyos, avisa y espera.
- Con `crear-rama`, la creas tú. Sin él, entrega los comandos, uno por bloque:

```bash
git switch main
```

```bash
git pull --ff-only
```

```bash
git switch -c <tipo>/<n>-<descripcion-corta>
```

`<tipo>` es `feat`, `fix`, `refactor`, `test`, `docs` o `chore`. La descripción va en minúsculas, sin tildes ni `ñ`, con guiones: `feat/12-candado-vista`. Recuerda a Leyni mover la tarjeta a **In Progress**.

## 2. Reconocimiento (solo lectura)

1. `gh issue view <n> --json number,title,body,labels,milestone,state`. Comprueba que el número corresponde al título.
2. Criterios de aceptación, sprint, etiquetas y dependencias. Si depende de un issue sin fusionar, dilo y detente.
3. Los documentos que cita: RF y RNF en `docs/requisitos.md`; contratos y ADR en `docs/arquitectura.md`; casos CP, CU y PA en `docs/plan-de-pruebas.md`; `docs/etapa-7-diseno.md` si es de diseño visual.
4. Las filas de `docs/pendientes-a-consultar.md` que tocan el tema, para no reabrir una decisión ya tomada.
5. Busca antes de crear (`Grep`, `Glob`): reutiliza el patrón vecino (ViewModel, repositorio, repositorio falso de `commonTest`).
6. Di las **contradicciones** entre el issue, los documentos y el código.

## 3. Ficha técnica

Entrégala **sin modificar archivos**:

1. **Clasificación:** «Codificador alto (condición N)» o «Codificador medio».
2. **Qué es** y para qué sirve, en una o dos frases.
3. **Reparto:** 🟢 lo haces tú · 🟡 lo preparas y lo ejecuta o decide Leyni (prueba en la tablet, GitHub, diseño) · 🔴 corresponde a otro rol.
4. **Lo que ya existe** y se reutiliza.
5. **Archivos** (tabla: archivo → módulo → qué cambia) y grupos de commit previstos.
6. **Reglas** (`docs/reglas/README.md`): el archivo que manda y qué prueba cubrirá cada regla. Si es una función nueva y no está `Aprobada`, detente y manda una CONSULTA al Arquitecto.
7. **Cómo se verifica** cada criterio, y cuáles **solo se comprueban en la tablet**.
8. **Preguntas** y **decisiones internas** que tomarás.

## 4. Preguntas antes de editar

- **Al Arquitecto** (plantilla CONSULTA de `MENSAJES.md`): lo que cambia un contrato, el esquema, un formato guardado, una librería o una capa, o exige elegir entre dos lecturas de los documentos.
- **A Leyni:** alcance, diseño visual, lo irreversible y git.
- **Decides y reportas:** nombres internos, orden y detalles que no cambian ningún contrato.

Cada pregunta lleva contexto, opciones y tu recomendación. **Espera la respuesta** de lo que bloquee. Si la ficha no tiene preguntas, basta con que Leyni diga «adelante».

## 4b. Turno del Tester (solo con la etiqueta `necesita:tester`)

1. Con la ficha aprobada, escribe `.git/PRUEBAS_<n>.md`: nombres y firmas de lo que crearás, archivos y qué regla cubre cada pieza.
2. **Detente sin editar código** y dile a Leyni que escriba `/probar-issue <n>` en la sesión Tester.
3. Continúa cuando llegue el AVISO del Tester, después de comprobar su commit con `git log -1 --stat`. Tu autorización de Git sigue vigente: es la misma rama.
4. Programa hasta que sus pruebas pasen, sin editarlas (`CODIFICADOR.md` §6).

## 5. Implementar

1. **Capas** (`arquitectura.md` §2): `core:domain` no conoce Compose ni SQL; `shared` no conoce `core:data`; las pantallas hablan con un ViewModel (`StateFlow` y eventos), nunca con un repositorio. En `androidMain` y `jvmMain`, solo lo que depende de la plataforma.
2. **Datos:** toda escritura sube `rev` y `updatedAt` (HLC) y deja su fila en `change_log` **en la misma transacción**. Borrado siempre suave. Un cambio del esquema necesita una migración `.sqm` con su prueba: **ya hay datos reales en la tablet**.
3. **Convenciones** (`arquitectura.md` §9): código en inglés; comentarios, documentos y textos de la interfaz en español. Los textos nuevos van en `composeResources`.
4. **Pruebas** en `commonTest` (en `jvmTest` las de base de datos). En la lógica, **primero la prueba que falla** (con `necesita:tester`, ya la escribió el Tester), con el comentario de su regla (`// PC-02.R1`), y después el código. Una prueba vale si puede fallar: `CODIFICADOR.md` §6.
5. **Tamaño:** más de unas 400 líneas de cambio, divide en commits y dilo.
6. **Alcance:** solo lo que pide el issue. Si aparece otro defecto, no lo arregles aquí: manda un HALLAZGO al Scrum Master.

### Trampas conocidas

- **Nada de PowerShell** (RNF-22): `./gradlew …` en Git Bash.
- **«SDK location not found»:** falta `local.properties` con `sdk.dir`. Es un archivo local y no se versiona.
- **Archivos bloqueados al compilar:** Android Studio u otra sesión está usando Gradle. Espera; no borres `build/` ni `.gradle/`.
- **La capa de tinta mide lo que la pantalla**, no lo que la hoja ampliada: si no, la app agota la memoria con el zoom.
- **Los guardados corren en `AppServices.saveScope`:** en el alcance de la pantalla se cancelan al cambiar de página y se pierden trazos.

## 6. Verificar

- `./gradlew build` completo y en verde. Reporta la salida real y cuántas pruebas corrieron.
- **Pruebas del Tester sin cambios.** Este comando debe salir vacío; lista los commits que tocaron un `*ReglasTest.kt` sin la línea `Rol: tester`. Revisa también que no hayas cambiado los falsos que usan:

```bash
git log origin/main..HEAD --invert-grep --grep='^Rol: tester$' --format='%h %s' -- '*ReglasTest.kt'
```

- Si toca la tinta o el respaldo en Android, las instrumentadas: `./gradlew :shared:connectedAndroidDeviceTest` o `./gradlew :core:data:connectedAndroidDeviceTest`, con un dispositivo conectado.
- Si cambia algo que se ve o se toca, se prueba en la **tablet real**, siguiendo `CODIFICADOR.md` §7. **Nunca desinstales la app ni borres sus datos.** Entrega a Leyni los pasos numerados y qué debería ver.
- Lo que no pudiste comprobar: «No verificado: <qué>».

## 7. Entregar por grupos de commit

1. Un cambio lógico por commit, con el formato de `AGENTS.md` §3 y `Refs #<n>` al final. Un `fix` lleva antes la línea `Origen-fallo:` (`docs/reglas/README.md`). Di qué entra en cada grupo antes de empezar.
2. **Con la autorización activa**, ejecuta cada grupo según `git-autorizado`, y haz el push al terminar todos.
3. **Sin ella**, un grupo a la vez: escribe la propuesta en tu archivo, muéstrala completa y da el comando. No prepares el siguiente hasta que `git log` muestre el anterior.

```bash
git commit -F .git/PROPUESTA_COMMIT_<ROL>.txt
```

## 8. Entregar el PR

Al terminar los grupos entregas el PR **sin esperar a que Leyni lo pida**:

1. **Cuerpo** en `.git/PR_<n>.md`, con todas las secciones de `.github/pull_request_template.md`. Marca solo las casillas que comprobaste y escribe en «No verificado» lo que falte. Si agregaste o moviste archivos, `STRUCTURE.md` va en este mismo PR.
2. **Ábrelo tú,** después de las comprobaciones de `git-autorizado` («Antes de abrir el PR»). Con `sin-git` o sin autorización, entrega el comando a Leyni en un solo bloque:

```bash
gh pr create --base main --head <rama> --title "<tipo>(<alcance>): <descripción>" --body-file .git/PR_<n>.md
```

3. **Tu autorización de Git termina al abrirlo.** Comprueba con `gh pr view --json closingIssuesReferences,mergeable,statusCheckRollup` que enlaza el issue y cómo va la CI.
4. **Si el issue es del Codificador alto**, manda enseguida un AVISO al Arquitecto, con el número del PR y su último commit, para que lo revise antes de fusionar. Si después subes correcciones, manda otro.
5. **Solo Leyni fusiona** (squash & merge).

## 9. Cierre

Termina con: qué quedó hecho, qué no, qué no se verificó y qué le toca a Leyni (probar en la tablet, mover la tarjeta, esperar la CI y la revisión, fusionar). Los HALLAZGO enviados van en una lista aparte.
