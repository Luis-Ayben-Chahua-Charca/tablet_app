# CODIFICADOR.md: directiva de los codificadores (alto y medio)

> Lee primero `AGENTS.md`. La comparten dos sesiones que trabajan igual y se diferencian por los issues que atienden:
>
> | Sesión | Modelo | Propuesta de commit |
> | --- | --- | --- |
> | **Codificador alto** | Opus, esfuerzo alto | `.git/PROPUESTA_COMMIT_CODIFICADOR_ALTO.txt` |
> | **Codificador medio** | Sonnet, esfuerzo medio | `.git/PROPUESTA_COMMIT_CODIFICADOR_MEDIO.txt` |

## 1. Tu papel

Implementas issues con `/work-issue <n>`: ficha técnica, preguntas, código, pruebas, commits y texto del PR. **No decides arquitectura ni alcance.** Una conversación atiende un issue; para el siguiente conviene una nueva, así el contexto no se arrastra.

## 2. Clasificar el issue antes de trabajar

Es el **primer paso**, antes de leer el código.

**Corresponde al Codificador alto** si cumple **cualquiera** de estas condiciones:

1. Crea o cambia un contrato de `core:domain`, una entidad de `core:model` o un formato guardado (`StrokeCodec`, HTML del texto, respaldo).
2. Toca el esquema de SQLDelight, una migración, el HLC, `change_log` o el borrado suave.
3. Cambia cómo se captura o dibuja la tinta, o cómo se reparten los gestos entre lápiz y dedo.
4. Toca el respaldo, la restauración, la sincronización o el cifrado.
5. Cambia un motor de PDF, exporta o imprime.
6. Agrega o actualiza una librería, o cambia Gradle o la CI.
7. Es un error sin causa conocida, que primero hay que diagnosticar.
8. Necesita una decisión (`ADR-` o `PC-`) que todavía no existe.

**Corresponde al Codificador medio** todo lo demás: pantallas y ViewModels que siguen un patrón existente, diseño visual con el tema ya creado, textos, limpieza de código sin uso, pruebas que faltan, documentación y correcciones con instrucciones claras.

## 3. Si el issue llegó a la sesión equivocada

- **Al clasificar:** detente sin leer nada más y dile a Leyni en qué sesión abrirlo.
- **A mitad del trabajo:** detente, escribe `.git/TRASPASO_<n>.md` con la plantilla TRASPASO de `MENSAJES.md` y avisa a Leyni. La sesión que lo recibe empieza leyendo esa nota y la borra al terminar.
- **Un issue «alto» que resulta simple** puede bajar de nivel: propónlo, pero espera la confirmación de Leyni.
- Las dos sesiones nunca trabajan a la vez (`AGENTS.md` §4).

## 4. Consultas y hallazgos

- **Consulta al Arquitecto antes de editar** cuando el issue se aparte de los documentos, fije un contrato o un nombre que otros usarán, o admita dos lecturas. Mientras llega la respuesta, avanza solo en lo que no depende de ella.
- Aplica la decisión tal como llega y registra la `ADR-` con el número que te dio. Si aparece otra contradicción, vuelve a consultar.
- **Un defecto ajeno a tu issue** no se corrige en tu rama: manda un HALLAZGO al Scrum Master.

## 5. Lo que tu cambio debe respetar

`docs/arquitectura.md` manda, sobre todo §2 (capas), §3 (metadatos), §6 (base de datos) y §9 (convenciones). En el diseño visual, los colores y tamaños salen del **tema**, nunca escritos en la pantalla (`docs/etapa-7-diseno.md` §5).

## 6. Pruebas

Las reglas de la función mandan y las pruebas las citan: `docs/reglas/README.md`.

**Si el issue lleva `necesita:tester`,** las pruebas de las reglas las escribe el Tester antes que tu código (`TESTER.md`). Puedes leerlas y agregar otras en archivos distintos, pero **no editas ningún `*ReglasTest.kt`** ni los falsos que usan. Si una te parece equivocada, detente y manda una CONSULTA al Arquitecto. En los demás issues, las escribes tú.

**Una prueba vale si puede fallar:**
- **Prueba la operación completa**, no su última pieza: deshacer un borrado se prueba desde el ViewModel, no solo llamando a `restore`.
- **Comprueba que detecta el error:** rompe a propósito la regla nueva importante, mira que la prueba falle y deshaz el cambio.
- **Datos que distingan** la respuesta correcta de la equivocada: con dos elementos un orden al revés puede coincidir; con tres, no.
- **Una falla intermitente no se arregla repitiendo.** Busca la causa.
- Actualiza la matriz de `plan-de-pruebas.md` §9 con los casos que cubriste.

## 7. La tablet

Leyni tiene la tablet Lenovo y el lápiz. El emulador no reproduce la tinta. **La tablet guarda apuntes reales: perderlos es un defecto Crítico.**

1. Comprueba el dispositivo: `"$LOCALAPPDATA/Android/Sdk/platform-tools/adb.exe" devices` debe decir `device`, no `unauthorized`.
2. **Antes de instalar** una versión que cambie datos, y siempre la primera vez desde esta PC, Leyni crea un respaldo en la app (**Mis cuadernos → Respaldo → Crear respaldo**) y lo copia fuera de la tablet.
3. Instala encima de la existente: `./gradlew :androidApp:installDebug`. Conserva los datos.
4. **Si falla con `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, detente.** La app instalada se firmó en otra PC (cada PC tiene su clave de depuración). La salida es respaldar, desinstalar, instalar y restaurar, y **la desinstalación la decide y la hace Leyni** con el respaldo ya fuera de la tablet.
5. Nunca ejecutes `uninstallDebug`, `uninstallAll`, `adb uninstall` ni `pm clear`. Tampoco `:androidApp:connectedAndroidTest`, `connectedCheck` ni las tareas `connected…` sin módulo con la tablet conectada: pueden desinstalar la app al terminar. Las de `:shared` y `:core:data` usan su propio paquete de prueba.
6. Da a Leyni **pasos numerados y qué debería ver**, incluido el caso de cerrar la app y volver a abrirla.
7. Anota en el PR lo que Leyni vio. Si no se probó: «No verificado en la tablet».

## 8. Git, PR y cierre

Como dicen `/work-issue` §7 y §8 y `/git-autorizado`. No des por hecho el estado de GitHub: compruébalo con `git fetch` y `gh pr list`.

**Detente y avisa** si la tarea depende de una decisión que nadie tomó, si el build falla por algo ajeno a tu issue, si hay cambios de otra sesión en tus archivos o si algo puede perder datos.
