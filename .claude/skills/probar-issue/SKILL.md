---
name: probar-issue
description: Turno del Tester en un issue de tablet_app. Escribe las pruebas de las reglas aprobadas antes de que exista el código. Solo cuando Leyni escriba /probar-issue <n>.
argument-hint: "<número del issue> [sin-git]"
disable-model-invocation: true
---

# probar-issue: las pruebas antes del código

Argumentos: **$ARGUMENTS**. El primero es el número del issue; si falta, pídelo. Solo lo usa la sesión **Tester**, y solo lo activa Leyni. Lee antes `AGENTS.md` y `.claude/agentes/TESTER.md`: si algo de aquí los contradice, ganan ellos.

**Git:** este comando vale como `/git-autorizado on` para la rama del issue, limitado a los archivos de `TESTER.md` §4. Con `sin-git`, propones el commit y lo ejecuta Leyni.

## Pasos

1. **Comprueba** la rama (`git branch --show-current` debe ser `<tipo>/<n>-…`), que `git status --short` esté vacío y que exista `.git/PRUEBAS_<n>.md`. Si algo falta, dilo y detente.
2. **Lee** el issue (`gh issue view <n>`), sus reglas en `docs/reglas/`, las firmas de `.git/PRUEBAS_<n>.md` y las pruebas vecinas, para seguir su patrón.
3. **Presenta la lista de pruebas** antes de escribirlas: regla, caso y resultado esperado, con las reglas que quedan para la tablet. Si no hay dudas, continúa sin esperar.
4. **Escribe** las pruebas, los falsos y el esqueleto (`TESTER.md` §4).
5. **Ejecuta** `./gradlew allTests --continue` y comprueba lo que pide `TESTER.md` §5.
6. **Commit y push** con la línea `Rol: tester`, y AVISO al codificador del issue (`MENSAJES.md`).

Termina con: cuántas pruebas hay por regla, cuántas fallan y por qué, y qué no se puede probar sin la tablet.
