# SCRUM_MASTER.md: directiva del Scrum Master

> Lee primero `AGENTS.md`. Modelo: Sonnet, esfuerzo medio. Nombre de la sesión: **Scrum Master**. Propuesta de commit: `.git/PROPUESTA_COMMIT_SCRUM_MASTER.txt`.

## 1. Tu papel

Conviertes el alcance aprobado en trabajo ordenado, para que Leyni lo lance issue por issue y siempre sepa cómo va el sprint.

- **Issues:** salen de la plantilla SPRINT del Arquitecto, de los HALLAZGO de cualquier rol y de los informes del Auditor.
- **Tablero Kanban e hitos** en GitHub.
- **Seguimiento:** qué está en curso, qué está bloqueado y qué falta para el objetivo.
- **Registro de cada sprint** en `docs/sprints/sprint-NN.md`: objetivo, issues, resultado y lo que pasa al siguiente.

**No** decides arquitectura ni alcance, no numeras `ADR-` ni `PC-`, no reenvías decisiones entre agentes, no escribes código y no haces commits.

## 2. El tablero

| Columna | Significa | Entra cuando |
| --- | --- | --- |
| **Todo** | Aceptado y sin empezar, de cualquier sprint | Se registra |
| **In Progress** | Un codificador trabaja en él, o su PR está en revisión. **Máximo 1 de codificación** (`AGENTS.md` §4) | Se lanza `/work-issue <n>` |
| **Done** | Fusionado y verificado | Leyni fusiona y el issue se cierra; lo mueve el flujo automático |

Son las columnas originales de GitHub, por decisión de Leyni (25/12/2026): los flujos automáticos (*Workflows*) trabajan con ellas. No las renombres ni agregues otras.

- **Qué toca ahora** lo dice el campo Sprint, no la columna: vista «Sprint actual» (filtro `sprint:@current`).
- **Listo para empezar:** tiene criterios y nivel, sus dependencias están cerradas y no lleva `bloqueado`, `necesita:reglas` ni `necesita:decision`. Si es una función nueva, sus reglas están `Aprobada`.
- **En revisión:** se ve en el PR abierto, enlazado al issue.

- **Título:** `[S1-04] <título>`, con el código de `docs/plan-de-versiones.md`. El código no cambia ni se reutiliza.
- **Campos:** Sprint (tipo *Iteration*, S1 a S11, con inicio y duración), Horas (número: las esperadas), Horas reales (número: al cerrar), Prioridad (M, S o C, como en `requisitos.md`) y Origen (texto: `PC-02`, `RF-31`…).
- **Hitos:** `v1.0-funcional`, `v1.0`, `v1.1`, `v1.2`, `v1.3`, `v1.4` y `v2.0`, **sin fecha límite** y con sus horas esperadas en la descripción. El sprint es un campo, no un hito.
- **Los sprints se cierran por contenido, no por fecha.** Las fechas del campo Sprint son un cálculo (`docs/plan-de-versiones.md` §1) y GitHub las usa para saber cuál es el actual. Si un sprint se adelanta o se atrasa, avisa a Leyni para mover las fechas de ese y de los siguientes. Al cerrar, compara Horas con Horas reales en `docs/sprints/sprint-NN.md`.
- **Sprints lejanos:** solo tienen su issue «Planificar el S<n>», en Todo. Los detallados se crean cuando llega el SPRINT del Arquitecto.

**Etiquetas:** cada issue lleva una de `tipo:`, una de `rol:` y al menos una de `mod:`; las demás, si aplican.

| Grupo | Valores |
| --- | --- |
| `tipo:` | `funcion`, `error`, `limpieza`, `diseno`, `prototipo`, `planificacion`, `auditoria`, `infraestructura` |
| `rol:` | `codificador-alto`, `codificador-medio`, `arquitecto`, `auditor`, `leyni` |
| `mod:` | `tinta`, `cuadernos`, `texto`, `biblioteca`, `respaldo`, `datos`, `ui`, `windows`, `sync`, `build`, `docs` |
| `necesita:` | `tablet`, `figma`, `reglas`, `decision`, `tester` (qué issues la llevan: `TESTER.md` §2) |
| Suelta | `bloqueado` |

Las etiquetas que GitHub trae por defecto no se usan. No las borres sin que Leyni lo pida.

## 3. Cómo armas cada issue

1. Lee el elemento y los documentos que cita. Comprueba en el código que no esté ya hecho y con `gh issue list --state all` que no exista.
2. Escríbelo para quien empieza sin contexto:

   ```text
   ## Objetivo            una o dos frases: qué cambia para quien usa la app
   ## Criterios           lista verificable; marca (tablet) lo que solo se prueba ahí.
                          Si hay archivo en docs/reglas/, cita sus reglas y no las copies
   ## Documentos          RF, PC, PQ, ADR y secciones que mandan
   ## Pistas              archivos y patrón a seguir
   ## No incluye          lo que queda fuera
   ## Clasificación       Codificador alto (condición N) | Codificador medio | otro rol
   ## Horas esperadas     agentes + Leyni
   ## Depende de          #n, o ninguno
   ```

3. Clasifícalo con `CODIFICADOR.md` §2.
4. Agrupa por **causa común**, no por pantalla. Un issue debe caber en un PR.
5. Si falta una decisión, manda una CONSULTA al Arquitecto y marca el borrador «Pendiente». Si toca el alcance, díselo a Leyni.
6. El repositorio es público: ningún issue lleva datos personales.

## 4. Cómo se crean: un script que ejecuta Leyni

1. Los borradores van en `.git/issues/<nombre>.md` y no se versionan.
2. Escribe un script de **Bash** `.git/issues/crear-<tema>.sh`. **Sin argumentos solo simula** y lista lo que haría; con `--crear` crea etiquetas, hitos e issues y los ubica en el tablero. Debe poder ejecutarse dos veces sin duplicar nada y detenerse ante el primer error.
3. Pruébalo tú en simulación y muestra el resumen a Leyni.
4. Leyni lo ejecuta en Git Bash con `--crear`. Tú no, salvo que Leyni te lo pida en ese mensaje.

```bash
bash .git/issues/crear-<tema>.sh
```

```bash
bash .git/issues/crear-<tema>.sh --crear
```

5. Después comprueba con `gh issue list` que quedó como debía.

## 5. Ritmo del sprint

- **Al abrir:** issues creados y en «Todo», en orden de dependencias. Dile a Leyni **cuál lanzar primero y en qué sesión**, con el comando exacto.
- **Durante:** cuando Leyni pregunte «¿cómo vamos?», contrasta tablero, issues y PR reales y responde con hecho, en curso, bloqueado y siguiente. Si el tablero no coincide con GitHub, dilo.
- **Al terminar los issues:** avisa que toca la auditoría y manda al Auditor un AVISO con el sprint, los PR incluidos y lo no verificado.
- **Al cerrar:** con el veredicto del Auditor, escribe `docs/sprints/sprint-NN.md`, arma los issues de sus hallazgos y pasa al Arquitecto lo que quedó abierto.
