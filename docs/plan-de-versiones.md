# Plan de versiones y tablero

> **Aprobado por Leyni el 25/12/2026.** Dice qué se construye en cada sprint, hasta la v2.0. No hay fechas de entrega: las horas son un **peso** para comparar y ordenar, y las fechas de §1 son un cálculo. El avance se ve en el tablero de GitHub, no aquí. Lo mantiene el Arquitecto.

## 1. Resumen

| Sprint | Hito | Objetivo | Issues al crear el tablero | Horas |
| --- | --- | --- | --- | --- |
| S1 | `v1.0-funcional` | Cerrar las funciones de la v1 y revisar la arquitectura | 11 | **10,5** |
| S2 | `v1.0` | Diseño visual y cierre de la v1 | 9 | **20,25** |
| S3 | `v1.1` | Mismas herramientas en cuaderno y PDF; fondos y color de hoja | 1, de planificación | **11** |
| S4 | `v1.2` | Seleccionar y corregir trazos | 1, de planificación | **12,75** |
| S5 | `v1.3` | Imágenes y Mis figuras | 1, de planificación | **9,25** |
| S6 | `v1.4` | Modo pizarra | 1, de planificación | **10** |
| S7 | `v2.0` | App de PC que guarda: cuadernos, pizarras, imágenes y texto | 1, de planificación | **12** |
| S8 | `v2.0` | Biblioteca en la PC, búsqueda, exportar e imprimir | 1, de planificación | **14** |
| S9 | `v2.0` | Emparejar tablet y PC con conexión cifrada | 1, de planificación | **11** |
| S10 | `v2.0` | Sincronizar y resolver conflictos sin perder datos | 1, de planificación | **17** |
| S11 | `v2.0` | Sincronización automática, estado y cierre de la v2 | 1, de planificación | **9** |
| | | **Hasta la v1.4** | 24 | **73,75** |
| | | **Hasta la v2.0** | **29** | **136,75** |

El orden mantiene Android hasta la v1.4 y luego la PC, para construir la sincronización una sola vez con todos los tipos de contenido. La v3 (colaboración) no está incluida.

### Fechas calculadas

El campo Sprint del tablero es de tipo *Iteration* (Leyni, 26/12/2026) y GitHub exige que cada sprint tenga inicio y duración. **No son un compromiso:** un sprint se cierra por contenido.

| Sprint | Inicio | Fin | | Sprint | Inicio | Fin |
| --- | --- | --- | --- | --- | --- | --- |
| S1 | 26/12/2026 | 03/01/2027 | | S7 | 22/02/2027 | 07/03/2027 |
| S2 | 04/01/2027 | 17/01/2027 | | S8 | 08/03/2027 | 21/03/2027 |
| S3 | 18/01/2027 | 24/01/2027 | | S9 | 22/03/2027 | 28/03/2027 |
| S4 | 25/01/2027 | 07/02/2027 | | S10 | 29/03/2027 | 11/04/2027 |
| S5 | 08/02/2027 | 14/02/2027 | | S11 | 12/04/2027 | 18/04/2027 |
| S6 | 15/02/2027 | 21/02/2027 | | | | |

**Cálculo:** hasta 11 h por semana, redondeado a semanas completas de lunes a domingo. El S1 incluye además los días que quedaban de diciembre. El ritmo de 11 h es una suposición: se corrige al cerrar el S1 con las horas reales.

## 2. Por qué los sprints lejanos tienen un solo issue

Dividir hoy el S10 sería adivinar. Cada sprint desde el S3 empieza con el issue **«Planificar el S<n>»**, que hace el Arquitecto con Leyni:

1. Revisar qué cambió desde este plan y las horas reales del sprint anterior.
2. Hacer el prototipo que pida el sprint y escribir la ADR, si hace falta.
3. Escribir las reglas y los ejemplos de sus funciones, y que Leyni los apruebe.
4. Mandar el SPRINT al Scrum Master, que crea los issues detallados.

Se abre **cuando el sprint anterior entra en auditoría**, no antes.

## 3. De dónde salen las horas

- **Qué cuenta una hora:** tiempo de sesión. *Agentes* es escribir, compilar, probar en el emulador y revisar. *Leyni* es responder, aprobar reglas, probar en la tablet y fusionar. No cuenta las esperas.
- **Referencia medida:** las etapas 1 a 6 suman unas 11 h entre el primer y el último commit de cada tanda, sin contar lo anterior al primer commit. Los cuadros de texto (RF-05), con sus ViewModels, tomaron unas 2 h.
- **Ajuste:** se añadió tiempo por las reglas, los PR y la auditoría, que antes no existían. El reparto entre agentes y Leyni es una suposición.
- **Margen:** hasta la v1.4, sin las 10 h de Figma, son 63,75 h y es razonable que terminen entre 45 y 90. La v2 son unas 63 h, con un margen de 45 a 100: la conexión cifrada y la sincronización no tienen prototipo.
- **Corrección:** al cerrar cada sprint se comparan las horas reales y se ajusta lo que sigue.

## 4. Trazabilidad: cómo se sigue un cambio

| Eslabón | Ejemplo | Dónde |
| --- | --- | --- |
| Requisito | `RF-31`, `PC-02` | `docs/requisitos.md` |
| Regla | `PC-02.R1` | `docs/reglas/` |
| Issue | `[S1-04] Candado de la vista…` | GitHub, con hito, etiquetas y campo Origen |
| Rama | `feat/12-candado-vista` | Git |
| Prueba | `// PC-02.R1` | Código |
| Commit | `feat(tinta): …` y `Refs #12` | Git |
| Pull Request | `Closes #12` | GitHub |
| Versión | etiqueta de Git `v1.0-funcional` | Git, creada por Leyni al aprobar la auditoría |

El código `S1-04` une este plan con su issue y no cambia, aunque el issue pase a otro sprint. Las etiquetas, los hitos y los campos están en `.claude/agentes/SCRUM_MASTER.md` §2.

# Detalle

## S1 · `v1.0-funcional`: Cerrar las funciones de la v1

| N.º | Issue | Origen | Quién | Agentes | Leyni | Total | Depende de |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S1-01 | Conectar la tablet: respaldo, firma, medidas y primera instalación | S0 | Codificador alto | 0,25 | 0,75 | **1** | — |
| S1-02 | CI en GitHub Actions, con el permiso de `gradlew` | S0 | Codificador alto | 0,5 | 0,25 | **0,75** | — |
| S1-03 | Comprobación automática de reglas en Gradle, y la advertencia de `core:data` | `docs/reglas/` | Codificador alto | 0,5 | 0,25 | **0,75** | — |
| S1-04 | Candado de la vista en cuadernos y lector | PC-02 | Codificador alto | 0,5 | 0,75 | **1,25** | S1-01 |
| S1-05 | Paleta ampliada y color a elección (con sus reglas) | PC-04 | Codificador medio | 0,5 | 0,5 | **1** | — |
| S1-06 | Deshacer el borrado de un texto con `restore` | PQ-25 | Codificador alto | 0,25 | 0,25 | **0,5** | — |
| S1-07 | Quitar plantilla y prototipos, renombrar la pantalla del cuaderno y corregir una advertencia | PQ-06, PQ-22 | Codificador medio | 0,5 | 0,25 | **0,75** | S1-04 |
| S1-08 | Probar los PDF con JPEG 2000 en Windows (no bloquea) | PQ-27 | Codificador alto | 0,5 | 0,25 | **0,75** | — |
| S1-09 | Revisar la arquitectura con diagramas y cerrar puntos abiertos (incluye la ADR de PQ-28) | `arquitectura.md` | Arquitecto | 1 | 1 | **2** | — |
| S1-10 | Auditoría, correcciones y etiqueta `v1.0-funcional` | — | Auditor | 0,5 | 0,75 | **1,25** | todos |
| S1-11 | Comprobar en la CI la línea «Rol: tester» | `TESTER.md` §6 | Codificador alto | 0,25 | 0,25 | **0,5** | S1-02 |

**Llevan Tester:** S1-04, S1-05 (cuando sus reglas estén aprobadas) y S1-06. Suma unas 0,25 h de agentes por issue. Es una suposición y cabe en el margen, así que los pesos no cambian; se corrige con las horas reales.

## S2 · `v1.0`: Diseño visual y cierre de la v1

| N.º | Issue | Origen | Quién | Agentes | Leyni | Total | Depende de |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S2-01 | Diseño en Figma: guía de estilo y 8 pantallas | PC-03 | Leyni | 0 | 10 | **10** | — |
| S2-02 | Tema único y `docs/diseno.md` | PC-03 | Codificador alto | 0,5 | 0,5 | **1** | S2-01 |
| S2-03 | Pasar los textos de la interfaz a recursos | `arquitectura.md` §9 | Codificador medio | 0,5 | 0,25 | **0,75** | — |
| S2-04 | Mis cuadernos, con el título en pantallas estrechas | PC-03 | Codificador medio | 0,5 | 0,5 | **1** | S2-02, S2-03 |
| S2-05 | Hoja del cuaderno y barra de herramientas | PC-03 | Codificador medio | 1 | 1 | **2** | S2-02, S2-03 |
| S2-06 | Cuadros de texto y su barra | PC-03 | Codificador medio | 0,5 | 0,5 | **1** | S2-05 |
| S2-07 | Biblioteca y lector | PC-03 | Codificador medio | 0,75 | 0,75 | **1,5** | S2-02, S2-03 |
| S2-08 | Respaldo, diálogos e ícono | PC-03 | Codificador medio | 0,5 | 0,5 | **1** | S2-02, S2-03 |
| S2-09 | Contraste, auditoría, PA-10 y etiqueta `v1.0` | RNF-08 | Auditor | 0,5 | 1,5 | **2** | todos |

## S3 · `v1.1`

**Issue que se crea ahora:** `S3-01` · Planificar el S3: reglas de RF-29, RF-13 y fondos, con la ADR del lienzo común · Arquitecto · **1,25 h**

Desglose previsto, que confirma ese issue:

| Pieza | Origen | Horas |
| --- | --- | --- |
| Nuevo modelo de datos, migración y respaldos antiguos | RF-29 | 1,5 |
| Separar el lienzo de la pantalla del cuaderno | RF-29 | 1,5 |
| Fondos: rayado, cuadriculado y puntos | RF-08 | 1 |
| Color de hoja y de línea, y tinta en hoja oscura | RF-08 | 1,25 |
| Escribir, resaltar y borrar sobre un PDF | RF-13 | 2 |
| Cuadros de texto en el PDF y candado con lápiz | RF-29 | 1 |
| Auditoría y etiqueta `v1.1` | — | 1,5 |

## S4 · `v1.2`

**Issue que se crea ahora:** `S4-01` · Planificar el S4: prototipo de selección con `androidx.ink` y reglas de RF-30 y RF-31 · Arquitecto · **2 h**

Desglose previsto, que confirma ese issue:

| Pieza | Origen | Horas |
| --- | --- | --- |
| Seleccionar con rectángulo y forma libre | RF-30 | 1,25 |
| Mover, cambiar de tamaño y girar, con deshacer | RF-30 | 1,75 |
| Copiar, pegar, borrar y cambiar de color | RF-30 | 1,25 |
| Corregir una línea recta al dejar quieto el lápiz | RF-31 | 1,25 |
| Polígonos, círculo y elipse | RF-31 | 1,75 |
| Pruebas de usabilidad y ajuste de umbrales | RF-31 | 2 |
| Auditoría y etiqueta `v1.2` | — | 1,5 |

## S5 · `v1.3`

**Issue que se crea ahora:** `S5-01` · Planificar el S5: ADR de almacenamiento de imágenes (PQ-30) y reglas de RF-32 y RF-33 · Arquitecto · **1,25 h**

Desglose previsto, que confirma ese issue:

| Pieza | Origen | Horas |
| --- | --- | --- |
| Tablas, archivos y respaldo con imágenes | RF-32, RF-17 | 1,5 |
| Importar y reducir JPG, PNG, WebP y AVIF | RF-32 | 1,25 |
| Colocar, mover y seleccionar imágenes | RF-32 | 1,5 |
| Guardar una selección en Mis figuras | RF-33 | 1,25 |
| Pegar, renombrar y eliminar figuras | RF-33 | 1 |
| Auditoría y etiqueta `v1.3` | — | 1,5 |

## S6 · `v1.4`

**Issue que se crea ahora:** `S6-01` · Planificar el S6: prototipo de rendimiento (PQ-29), ADR y reglas de RF-34 · Arquitecto · **3 h**

Desglose previsto, que confirma ese issue:

| Pieza | Origen | Horas |
| --- | --- | --- |
| Crear, abrir y guardar pizarras | RF-34 | 1 |
| Cargar solo lo visible | RF-34, RNF-03 | 1,5 |
| Recorrer, alejar y volver al contenido | RF-34 | 1,5 |
| Herramientas, fondos y candado en la pizarra | RF-29, PC-02 | 1,5 |
| Auditoría y etiqueta `v1.4` | — | 1,5 |

## S7 a S11 · `v2.0`: app de PC y sincronización

Cada fila es el issue de planificación que se crea ahora (`S7-01` a `S11-01`), a cargo del Arquitecto y con un peso de **1,25 h**, incluido en el total del sprint.

| Sprint | Issue | Qué abarca | Origen | Horas del sprint |
| --- | --- | --- | --- | --- |
| S7 | Planificar el S7: base de datos en la PC y pantallas de RF-21 | Ver cuadernos, pizarras e imágenes; crear y editar texto; guardar en la PC. Sin dibujo a mano | RF-21, RNF-09 | 12 |
| S8 | Planificar el S8: biblioteca, búsqueda, exportar e imprimir en la PC | Importar y leer PDF, resaltar con el mouse, buscar, exportar a PDF e imprimir. Búsqueda, exportar e imprimir también en la tablet. Prototipo P-2 | RF-21, RF-07, RF-15, RF-18, RF-27, PQ-18, PQ-27 | 14 |
| S9 | Planificar el S9: emparejamiento y conexión cifrada | Código QR, TLS mutuo, encontrar el otro dispositivo y revocar. Prototipo P-3 | RF-23, RNF-20 | 11 |
| S10 | Planificar el S10: sincronización y conflictos | Enviar y recibir cambios, archivos, conflictos, cortes y respaldos restaurados. Pruebas con secuencias al azar | RF-22 (fase A), RF-24, RNF-18, RNF-19, PQ-07 | 17 |
| S11 | Planificar el S11: sincronización automática y cierre de la v2 | Segundo plano, indicador de estado, auditoría y etiqueta `v2.0`. DOCX, solo si no degrada la app | RF-22 (fase B), RF-25, RF-28 | 9 |

## Sin versión fijada

Organizar por semestres (RF-06), reconocer escritura (RF-09), guía para DOCX (RF-11), portadas y colecciones (RF-14), modo oscuro (RF-19) y reimportar (RF-26). No tienen issue hasta que Leyni les asigne una versión.
