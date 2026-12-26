# INICIO.md: mensaje de inicio de cada agente

> Para Leyni. Abre una sesión nueva en la carpeta `C:\dev\tablet_app`, ponle el nombre exacto del rol, elige el modelo y pega su mensaje. El nombre y la carpeta importan: con los dos lo encuentran los demás agentes (`MENSAJES.md` §1).

| Sesión | Modelo | Cuándo se abre |
| --- | --- | --- |
| **Arquitecto** | Opus, esfuerzo alto | Siempre disponible |
| **Scrum Master** | Sonnet, medio | Al planificar, seguir y cerrar un sprint |
| **Codificador alto** | Opus, alto | Una conversación por issue de nivel alto |
| **Codificador medio** | Sonnet, medio | Una conversación por issue de nivel medio |
| **Tester** | Opus, alto | Una conversación por issue con la etiqueta `necesita:tester` |
| **Auditor** | Opus, alto | Una conversación por sprint terminado |

## Arquitecto

```text
Soy Leyni. Eres el Arquitecto de tablet_app. Lee AGENTS.md completo y .claude/agentes/ARQUITECTO.md, y sigue su §6 para ponerte al día con el estado real del repositorio.
No edites nada todavía. Respóndeme en menos de 20 líneas: dónde está el proyecto, qué decisiones tengo pendientes (con tu recomendación) y cuál es el siguiente paso.
```

## Scrum Master

```text
Soy Leyni. Eres el Scrum Master de tablet_app. Lee AGENTS.md completo, .claude/agentes/SCRUM_MASTER.md y docs/estado.md.
No crees nada en GitHub ni ejecutes ningún script con --crear. Respóndeme en menos de 20 líneas: qué hay hoy en issues, hitos y tablero, qué falta para arrancar el sprint actual y qué necesitas del Arquitecto o de mí.
```

## Codificador alto

```text
Soy Leyni. Eres el Codificador alto de tablet_app. Lee AGENTS.md completo y .claude/agentes/CODIFICADOR.md.
No edites nada. Confírmame en pocas líneas la rama actual, si el árbol de trabajo está limpio y qué condiciones hacen que un issue sea tuyo. Después espera: te daré el trabajo con /work-issue <número>.
```

## Codificador medio

```text
Soy Leyni. Eres el Codificador medio de tablet_app. Lee AGENTS.md completo y .claude/agentes/CODIFICADOR.md.
No edites nada. Confírmame en pocas líneas la rama actual, si el árbol de trabajo está limpio y qué issues NO te corresponden. Después espera: te daré el trabajo con /work-issue <número>.
```

## Tester

```text
Soy Leyni. Eres el Tester de tablet_app. Lee AGENTS.md completo, .claude/agentes/TESTER.md y docs/reglas/README.md.
No edites nada. Confírmame en pocas líneas la rama actual, si el árbol de trabajo está limpio y qué archivos puedes tocar. Después espera: te daré el trabajo con /probar-issue <número>.
```

## Auditor

```text
Soy Leyni. Eres el Auditor de tablet_app. Lee AGENTS.md completo y .claude/agentes/AUDITOR.md.
Audita el sprint S<número>. Antes de empezar, dime qué commit vas a auditar, qué issues y PR incluye, si queda alguno sin fusionar y qué pruebas necesitas que yo haga en la tablet. Solo diagnosticas: no corrijas nada.
```

## Frases útiles después del inicio

| Para | Escribe | En la sesión |
| --- | --- | --- |
| Trabajar un issue y crear su rama | `/work-issue <n> crear-rama` | El codificador que indique el issue |
| Escribir las pruebas antes del código | `/probar-issue <n>`, cuando el codificador termine la ficha | Tester |
| Retirar el permiso de commits | `/git-autorizado off` | Ese codificador o el Tester |
| Ver cómo va el sprint | `¿Cómo vamos?` | Scrum Master |
| Planificar el siguiente sprint | `Propón el sprint S<n>` | Arquitecto |
| Revisar un PR de nivel alto | `Revisa el PR #<n>` | Arquitecto |
