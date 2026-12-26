# Contribuir a tablet_app

> Cómo se trabaja en este repositorio: ramas, commits, Pull Requests y pruebas. Vale para personas y agentes de IA. Los agentes siguen además `AGENTS.md`, que limita quién ejecuta cada paso. Para encontrar algo en el código, empieza por [`STRUCTURE.md`](STRUCTURE.md).

## 1. Antes de empezar

Todo cambio nace de un issue. Su rama sale de `main` actualizado:

```bash
git switch main
git pull --ff-only
git switch -c <tipo>/<numero-issue>-<descripcion-corta>
```

- **`<tipo>`:** uno de los de la sección 2.
- **`<descripcion-corta>`:** minúsculas, sin tildes ni `ñ`, palabras separadas por guiones.

Ejemplo: `feat/12-candado-vista`

**Luego mueve la tarjeta a «In Progress».** Este paso es manual. Una rama es un issue, y en la carpeta de trabajo hay una sola rama en curso a la vez.

## 2. Commits: Conventional Commits

Seguimos [Conventional Commits 1.0.0](https://www.conventionalcommits.org/es/v1.0.0/), con la descripción en español:

```text
<tipo>(<alcance>): <descripción en infinitivo, minúscula, sin punto final>

<cuerpo opcional: qué y por qué>

Refs #<numero-issue>
```

| Tipo | Cuándo | Ejemplo |
| --- | --- | --- |
| `feat` | Función nueva o ampliada | `feat(tinta): agregar el candado de la vista` |
| `fix` | Corrección de un error | `fix(texto): restaurar el cuadro borrado con su mismo id` |
| `refactor` | Cambia el código, no el comportamiento | `refactor(cuadernos): separar la navegación de páginas` |
| `test` | Solo pruebas | `test(datos): cubrir el borrado suave de páginas` |
| `docs` | Solo documentación | `docs(arquitectura): registrar la ADR-13` |
| `chore` | Gradle, dependencias, CI, limpieza | `chore(build): quitar el código de la plantilla` |

**Alcances:** `tinta`, `cuadernos`, `texto`, `biblioteca`, `respaldo`, `datos`, `ui`, `windows`, `sync`, `build`, `requisitos`, `arquitectura`, `agentes`, `repo`.

**Reglas:**

- **Un commit, un cambio lógico.** Si el mensaje necesita «y», probablemente son dos. Mejor varios pequeños que uno gigante al final.
- **Encabezado de 72 caracteres** como máximo.
- **Código y documentación, en commits distintos.** Las pruebas van con el código que prueban.
- **`Refs #<n>` en la última línea.** Nunca `Closes`, `Fixes` ni `Resolves` en un commit: el issue se cierra desde el PR. Solo se omite si el cambio no tiene issue, y el PR explica por qué.
- **Un `fix` dice de dónde vino el fallo,** en la línea anterior a `Refs`: `Origen-fallo: requisito_ausente`, `requisito_equivocado`, `codigo` o `entorno` ([qué significa cada uno](docs/reglas/README.md#origen-de-los-fallos)).
- **Si rompe datos o un formato guardado,** agrega antes de `Refs` una línea `BREAKING CHANGE: <qué se rompe y cómo se migra>`.
- **Sin atribuciones a la IA:** ni `Co-Authored-By`, ni «Generated with…», ni enlaces de sesión.

Con varias líneas es más cómodo `git commit -F mensaje.txt`.

> Los commits anteriores al 25/12/2026 no llevan prefijo. No se reescriben.

## 3. Antes de subir

```bash
./gradlew build
```

Compila Android y Windows, ejecuta las pruebas y pasa el lint. Si falla en tu equipo, el PR no está listo. Además:

- La compilación no deja advertencias nuevas.
- Lo que se ve o se toca se prueba en la **tablet real**. El emulador no reproduce el lápiz, la palma ni la latencia.
- **La tablet tiene datos reales:** se instala encima con `./gradlew :androidApp:installDebug` y nunca se desinstala. Procedimiento en [`CODIFICADOR.md`](.claude/agentes/CODIFICADOR.md) §7.
- **El repositorio es público:** no subas PDF, apuntes, respaldos, capturas personales, claves ni `local.properties`.

## 4. Pull Request

```bash
git push -u origin <tu-rama>
```

- **Título:** con el formato de un commit. Al fusionar con *squash*, conviene que sea el mensaje que quede en `main`.
- **Descripción:** GitHub la llena con la [plantilla](.github/pull_request_template.md); complétala entera. Lleva `Closes #<n>` si termina el issue, o `Refs #<n>` si es un avance parcial.
- **No verificado:** lo que no se pudo comprobar se escribe. Un PR sin prueba en la tablet se puede abrir, pero debe decirlo.
- La tarjeta sigue en «In Progress» hasta que se fusione.

## 5. Revisión y fusión

| Regla | Qué significa |
| --- | --- |
| Todo cambio entra por PR | Nadie sube directo a `main` |
| `./gradlew build` en verde | En tu equipo antes de subir, y en el PR: GitHub lo ejecuta solo ([CI](docs/entorno.md#ci)) |
| Nivel alto | El Arquitecto lo revisa antes de fusionar |
| Conversaciones resueltas | Cada comentario queda respondido |
| **Solo Leyni fusiona**, con *Squash and merge* | No fusiones tu propio PR |

GitHub obliga a dos: `main` solo recibe cambios por PR con *squash* y con la CI en verde. Las demás dependen de quien contribuye.

Después de fusionar, el issue se cierra solo si el PR llevaba `Closes`. Comprueba que la tarjeta quede en «Done». GitHub borra la rama al fusionar; la copia local se borra aparte.

## 6. Preparar el entorno

| Herramienta | Para qué |
| --- | --- |
| Git con Git Bash | Todos los comandos. **PowerShell no se usa** en este proyecto (RNF-22) |
| Android Studio con el SDK de Android | Compilar, emulador y vistas previas |
| `local.properties` en la raíz | Una línea `sdk.dir=` con la ruta del SDK. Lo crea Android Studio y no se versiona |

Las versiones de las librerías están solo en `gradle/libs.versions.toml`. Una librería nueva necesita aprobación y su fila en `docs/arquitectura.md` §11 **antes** del PR. Más detalle en [`docs/entorno.md`](docs/entorno.md).

## 7. Cómo agregar una pantalla

**Si es una función nueva, primero sus reglas aprobadas** en [`docs/reglas/`](docs/reglas/README.md).

1. **Contrato.** Si necesita datos nuevos, la interfaz va en `core/domain`. Cambiar un contrato requiere consultar al Arquitecto.
2. **Datos.** La implementación `Sql…Repository` va en `core/data`, con el cambio y su fila de `change_log` en la misma transacción.
3. **ViewModel.** `shared/src/commonMain/kotlin/app/cuaderno/<zona>/XxxViewModel.kt`, con un `StateFlow<XxxUiState>` y una función por evento.
4. **Pantalla.** `XxxScreen.kt` en la misma carpeta. Solo muestra el estado y envía eventos: **nunca llama a un repositorio**.
5. **Plataforma.** Lo que depende de Android o Windows va en `androidMain` o `jvmMain`, detrás de una función `expect`.
6. **Conexión.** Agrega la dependencia en `AppServices` y ármala en `AppContainer`. La navegación está en `App.kt`.
7. **Pruebas** del ViewModel en `commonTest`, con los repositorios falsos de `testing/`.

## 8. Pruebas

| Qué se prueba | Dónde va |
| --- | --- |
| Lógica, modelo y ViewModels | `commonTest` del módulo |
| Repositorios, base de datos y respaldo | `core/data/src/jvmTest` |
| Lo que solo existe en Android | `androidDeviceTest`, con un dispositivo conectado |

- Si la función tiene reglas, la prueba cita la suya con un comentario: `// PC-02.R1`. En la lógica, la prueba se escribe antes que el código.
- **Los archivos `*ReglasTest.kt` son del Tester** y se guardan en un commit con la línea `Rol: tester`. Quien programa los lee, pero no los cambia ([`TESTER.md`](.claude/agentes/TESTER.md)). La CI rechaza el PR si un commit los cambia sin esa línea.
- La clase se llama `XxxTest`. El nombre del método dice qué se comprueba.
- **Una prueba vale si puede fallar:** rompe la regla a propósito y mira que la detecte.
- Actualiza la matriz de `docs/plan-de-pruebas.md` §9.

## Lista rápida

1. `git switch main`, `git pull --ff-only` y `git switch -c tipo/numero-descripcion`
2. Tarjeta a «In Progress»
3. Commits pequeños: `tipo(alcance): descripción` y `Refs #numero`
4. `./gradlew build` en verde, y la tablet si algo se ve o se toca
5. `git push -u origin tu-rama` y PR con la plantilla y `Closes #numero`
6. Leyni fusiona y la tarjeta pasa a «Done»
