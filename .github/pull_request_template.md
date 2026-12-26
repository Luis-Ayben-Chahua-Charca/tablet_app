## Issue

Closes #

<!-- `Closes #N` si el PR termina el issue. Si es un avance parcial, `Refs #N`. Si no hay issue, di por qué. -->

## Qué cambia

<!-- De una a tres líneas: qué cambia para quien usa la app y qué RF, PC, PQ o ADR cumple. -->

## Cómo se probó

<!-- Resultado real de ./gradlew build (número de pruebas) y qué se vio en la tablet, paso a paso. -->

## No verificado

<!-- Lo que falta comprobar y por qué. Si no falta nada, escribe «Nada». -->

## Datos

<!-- Marca una. Si no es la primera, explica la migración y si los respaldos anteriores se siguen restaurando. -->

- [ ] No cambia el esquema, los contratos ni los formatos guardados
- [ ] Cambia el esquema o un formato, con migración y prueba

## Lista

- [ ] La rama sale de `main` actualizado y se llama `<tipo>/<issue>-<descripcion>`.
- [ ] El título sigue Conventional Commits (`CONTRIBUTING.md` §2).
- [ ] `./gradlew build` pasa completo, sin advertencias nuevas.
- [ ] Si es una función nueva, sus reglas estaban aprobadas, cada una tiene su prueba y el archivo quedó en `Implementada`.
- [ ] Si el issue lleva `necesita:tester`, sus `*ReglasTest.kt` solo cambiaron en commits con `Rol: tester`.
- [ ] La lógica nueva tiene pruebas y la matriz de `plan-de-pruebas.md` está al día.
- [ ] Las pantallas no llaman a repositorios y las dependencias entre módulos se respetan.
- [ ] Los documentos que describen lo que cambió están actualizados, incluido `STRUCTURE.md` si se agregaron o movieron archivos.
- [ ] No hay datos personales, claves ni archivos locales.
