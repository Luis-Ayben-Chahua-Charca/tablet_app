# Estructura del proyecto

> Mapa para encontrar cada cosa. Describe **lo que hay hoy** en el código (25/12/2026). El porqué de cada decisión está en [`docs/arquitectura.md`](docs/arquitectura.md). Si agregas o mueves archivos, actualiza este mapa en el mismo PR.

## Vista general

```text
tablet_app/
├── androidApp/     Entrada de Android: arma las dependencias y abre la app
├── desktopApp/     Entrada de Windows: hoy, prototipo de lector de PDF (no guarda nada)
├── shared/         Interfaz común en Compose: pantallas y ViewModels
├── core/
│   ├── model/      Entidades y reglas puras, sin dependencias de plataforma
│   ├── domain/     Contratos: repositorios, motor de PDF, respaldo
│   └── data/       Implementación: base de datos, archivos, PDF y respaldo
├── docs/           Requisitos, arquitectura, pruebas y estado
├── gradle/         Versiones de las librerías (libs.versions.toml)
├── .claude/        Directivas y skills de los agentes
└── .github/        Plantilla de PR y CI (workflows/build.yml)
```

**Quién depende de quién:** `androidApp` y `desktopApp` → `shared` → `core:domain` → `core:model`. `core:data` implementa `core:domain`, y solo las dos apps lo conocen, para armar las dependencias. `shared` nunca importa `core:data`.

**Carpetas de código en cada módulo:**

| Carpeta | Contiene |
| --- | --- |
| `commonMain` | Código común a Android y Windows. Es donde va casi todo |
| `androidMain` / `jvmMain` | Solo Android / solo Windows |
| `jvmCommonMain` | Común a los dos, pero usa APIs de Java. Solo existe en `core/data` |
| `commonTest`, `jvmTest` | Pruebas que corren con `./gradlew build` |
| `androidDeviceTest` | Pruebas que necesitan un dispositivo conectado |

El paquete raíz es `app.cuaderno`.

## Quiero cambiar…

Las rutas de `shared` parten de `shared/src/commonMain/kotlin/app/cuaderno/`, salvo que se indique otra.

| Quiero cambiar… | Abre |
| --- | --- |
| La navegación entre pantallas | `App.kt` |
| La lista de cuadernos | `notebooks/NotebookListScreen.kt` y `NotebookListViewModel.kt` |
| Las páginas de un cuaderno (agregar, mover, duplicar, eliminar) | `notebooks/NotebookPagesViewModel.kt` |
| La pantalla de la hoja y los gestos de lápiz y dedo | `shared/src/androidMain/…/ink/InkScreen.android.kt` |
| Los trazos: dibujar, borrar, deshacer | `ink/InkPageViewModel.kt` |
| El zoom y el desplazamiento (hoja y PDF) | `ink/PageViewport.kt` |
| Los colores y grosores del lápiz | `ink/ToolSettings.kt`; sus botones, en `shared/src/androidMain/…/ink/InkToolbar.kt` |
| El botón del lápiz | `androidApp/…/MainActivity.kt` y `ink/PenButton.kt` |
| Los cuadros de texto | `text/TextBlocksViewModel.kt`, `PageTextBlock.kt` y `RichTextToolbar.kt` |
| La Biblioteca | `library/LibraryScreen.kt` y `LibraryViewModel.kt` |
| El lector de PDF | `library/ReaderScreen.kt` y `ReaderViewModel.kt` |
| La pantalla de respaldo | `backup/BackupScreen.kt` y `BackupViewModel.kt` |
| Qué servicios recibe la interfaz | `AppServices.kt`; se arman en `androidApp/…/AppContainer.kt` |
| Una tabla o consulta | `core/data/src/commonMain/sqldelight/…/Cuaderno.sq` |
| Cómo se dibuja un PDF | `core/data`: `AndroidPdfEngine.kt` (Android) o `PdfBoxEngine.kt` (Windows) |
| El archivo de respaldo o su restauración | `core/data/src/jvmCommonMain/…/data/backup/` |
| La versión de una librería | `gradle/libs.versions.toml` y `docs/arquitectura.md` §11 |
| Lo que GitHub comprueba en cada PR | `.github/workflows/build.yml` y `docs/entorno.md` (CI) |

## Los módulos

### `core/model`

| Archivo | Qué hay |
| --- | --- |
| `Entities.kt` | `Notebook`, `Page`, `Stroke`, `TextBlock`, `Document`, `Annotation` y sus metadatos (`Meta`) |
| `EntityId.kt` | Identificador único (UUID) de todo lo que se guarda |
| `Hlc.kt` | Reloj que ordena los cambios entre dispositivos |
| `SortKey.kt`, `TitleSort.kt` | Orden de las páginas y orden de títulos en español |
| `StrokeCodec.kt` | Cómo se guarda un trazo en bytes. **Formato guardado: no se cambia sin una ADR** |

### `core/domain`

Un archivo por contrato: `NotebookRepository`, `PageRepository`, `InkRepository`, `TextBlockRepository`, `DocumentRepository` (incluye las anotaciones) y `BackupService`. `DocumentImport.kt` reúne `PdfEngine`, el almacén de archivos y el resultado de importar. `EnsureFirstPage.kt` garantiza que un cuaderno tenga su primera página, e `IdGenerator.kt` crea los identificadores.

### `core/data`

| Parte | Dónde |
| --- | --- |
| Base de datos (tablas y consultas) | `commonMain/sqldelight/…/Cuaderno.sq` |
| Repositorios `Sql…Repository` | `commonMain` |
| Conexión, reloj y registro de cambios | `DataContext.kt`, en `commonMain` |
| Copias de los PDF importados | `FileDocumentStore.kt`, en `jvmCommonMain` |
| Respaldo: formato, creación e instalación de lo restaurado | `backup/`, en `jvmCommonMain` |
| Motores de PDF | `AndroidPdfEngine.kt` y `PdfBoxEngine.kt` |

**Tablas:** `notebook`, `page`, `stroke`, `text_block`, `document`, `annotation`, `device`, `change_log` y `clock_state`.

### `shared`

Una carpeta por zona de la app: `notebooks/`, `ink/`, `text/`, `library/` y `backup/`. Cada pantalla tiene un `XxxScreen.kt` (lo que se ve) y un `XxxViewModel.kt` (estado y eventos). En la raíz están `App.kt`, `AppServices.kt`, `ScopedViewModels.kt` (descarta los ViewModels al salir de un cuaderno) y `UndoableAction.kt` (deshacer trazos y textos en orden).

La **hoja del cuaderno solo existe en Android** (`androidMain/…/ink/`), porque en la PC no se dibuja a mano.

## Cómo viaja un trazo

```text
Lápiz → InkScreen.android.kt        captura el trazo con androidx.ink
      → InkStrokeConverter.kt       lo convierte al formato propio (StrokeCodec)
      → InkPageViewModel.kt         lo agrega a la página y a deshacer
      → InkRepository               contrato de core:domain
      → SqlInkRepository            guarda el trazo y su change_log en una transacción
```

Los guardados corren en `AppServices.saveScope`, que vive tanto como la app: así no se cancelan al cambiar de página.

## Pruebas

| Dónde | Qué cubre |
| --- | --- |
| `core/model/src/commonTest` | Identificadores, reloj, orden y formato de los trazos |
| `core/domain/src/commonTest` | Generador de identificadores |
| `core/data/src/jvmTest` | Repositorios, importación, PDF de Windows, respaldo y restauración |
| `shared/src/commonTest` | ViewModels y lógica de la interfaz. Repositorios falsos en `testing/` |
| `core/data` y `shared`, `androidDeviceTest` | Respaldo con el SQLite de Android y conversión de la tinta |

## Documentos

| Documento | Para saber |
| --- | --- |
| [`docs/estado.md`](docs/estado.md) | Dónde estamos y qué sigue |
| [`docs/plan-de-versiones.md`](docs/plan-de-versiones.md) | Sprints, hitos, horas esperadas y trazabilidad |
| [`docs/requisitos.md`](docs/requisitos.md) | Qué hace la app y en qué versión |
| [`docs/colores.md`](docs/colores.md) | Colores de lápiz, resaltador y hoja |
| [`docs/reglas/`](docs/reglas/README.md) | Reglas y ejemplos de cada función, y cómo se escriben |
| [`docs/arquitectura.md`](docs/arquitectura.md) | Contratos, datos, decisiones (ADR) y librerías |
| [`docs/plan-de-pruebas.md`](docs/plan-de-pruebas.md) | Cómo se verifica |
| [`docs/pendientes-a-consultar.md`](docs/pendientes-a-consultar.md) | Dudas técnicas abiertas y decididas |
| [`docs/etapa-7-diseno.md`](docs/etapa-7-diseno.md) | Cómo se aplica el diseño de Figma |
| [`docs/entorno.md`](docs/entorno.md) | Herramientas, tablet y CI |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Ramas, commits y PR |
| [`AGENTS.md`](AGENTS.md) | Reglas y roles de los agentes |

`docs/guia-git.md` y `docs/ritmo-de-trabajo.md` están en pausa.

## Cosas que confunden

- **`InkPrototypeScreen` es la pantalla real del cuaderno**, a pesar del nombre. `ComposeInkScreen.kt` sí es un prototipo y se va a quitar (PQ-22).
- **Restos de la plantilla,** también por quitar (PQ-06): `Greeting.kt`, `GreetingUtil.kt`, `Platform*.kt`, la imagen `compose-multiplatform.xml` y las tres pruebas `example()`.
- **`PdfPrototypeApp.kt` se conserva:** es el lector de Windows hasta la v2.
- **Hay dos `BackupService`:** el de `core/domain` es el contrato que usa la interfaz; el de `core/data/…/backup/` crea y verifica el archivo.
- **Los textos de la interfaz están escritos en las pantallas,** aunque `arquitectura.md` §9 pide que vayan en `composeResources`.
