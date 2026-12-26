# Reglas por función

> Antes de programar una función nueva se escriben sus reglas y un ejemplo de cada una, y Leyni los aprueba. Las pruebas citan la regla que comprueban. Sirve para encontrar las dudas **antes** de escribir código.

**Regla de oro:** lo más corto que quite la duda. Si escribirlo cuesta más que rehacer el cambio, sobra.

## Cuándo hace falta

| Cambio | Qué exige |
| --- | --- |
| Texto, color, limpieza, o un error cuya regla ya existe | Nada nuevo aquí. Un error lleva su prueba que falla y su corrección |
| Función nueva, o una regla que cambia | Archivo de reglas **aprobado** antes de programar |
| Datos guardados, borrado, respaldo o sincronización | Lo anterior y una `ADR-` |

Los requisitos anteriores no se convierten. Se escriben sus reglas cuando se vuelva a tocar esa función.

## Cómo se escribe

- **Un archivo por función:** `docs/reglas/<código>-<nombre>.md`, con el código del requisito que ya existe (`RF-13`, `PC-02`). No se crea otra numeración.
- **Entre 1 y 7 reglas.** Si hay más, son dos funciones.
- **Una regla dice una sola cosa y se puede comprobar.** Nada de «rápido» o «fácil» sin un número.
- **Forma:** «CUANDO pasa algo, la app DEBE…», «MIENTRAS dure un estado, la app DEBE…» o «SI ocurre un problema, la app DEBE…» (notación EARS).
- **Describe comportamiento, no botones ni colores:** eso cambia con el diseño.
- **Un ejemplo por regla** como mínimo, con datos concretos: *dado, cuando, entonces*.
- **`(tablet, CP-19)`** marca la regla que solo se comprueba en el aparato real, con su caso del plan de pruebas.
- Los números de regla no se reutilizan.

**Estados:** `Borrador` → `Aprobada` (Leyni leyó las reglas y los ejemplos) → `Implementada` (cada regla tiene su prueba, o su caso en la tablet comprobado). Con preguntas abiertas no se aprueba.

## Quién hace qué

1. **El Arquitecto** escribe las reglas y los ejemplos, y reúne las preguntas.
2. **Leyni** responde: «si esto se cumple tal cual, ¿me sirve?».
3. **El Tester** escribe las pruebas de esas reglas antes que el código, en los issues con `necesita:tester` (`.claude/agentes/TESTER.md`). En los demás, la prueba que falla la escribe el codificador.
4. **El codificador** programa hasta que pasen, sin cambiar las del Tester. En lo visual y en el lápiz no se exige ese orden. Al terminar cambia el estado a `Implementada` en el mismo PR.
5. **Si una regla está mal,** se detiene y consulta. No se cambia una regla aprobada para que pase una prueba.

## Cómo cita una prueba su regla

Un comentario encima de la prueba, con el código exacto:

```kotlin
// PC-02.R1
@Test
fun conElCandadoLosGestosNoMuevenLaHoja() { … }
```

**Comprobación automática (pendiente, issue del S1):** una tarea de Gradle dentro de `./gradlew build`, sin librerías nuevas, que falle si:
- una regla de un archivo `Implementada` no tiene prueba, salvo las `(tablet, …)`;
- una regla `(tablet, …)` no cita un caso `CP-` que exista;
- una prueba cita una regla que no existe;
- hay reglas o casos con el código repetido.

Mientras no exista, lo comprueba quien revisa. La tarea dice que hay una prueba, **no que sea buena**.

## Origen de los fallos

Un commit `fix` lleva una línea antes de `Refs`:

```text
Origen-fallo: requisito_ausente
```

| Valor | Cuándo |
| --- | --- |
| `requisito_ausente` | Ninguna regla hablaba de ese caso |
| `requisito_equivocado` | La regla existía y estaba mal |
| `codigo` | La regla era correcta y el código no la cumplía |
| `entorno` | Lo causó una librería, el sistema o la configuración |

## Ajustes

Solo se anota si algo del método estorbó o faltó: fecha, función, qué pasó y qué se cambió. Cada cinco funciones, Leyni decide qué se queda y qué se quita.

- **25/12/2026 · PC-02.** La función estaba aprobada desde el 22/11 y, al escribir sus reglas, aparecieron cuatro casos sin resolver. También salió un código de caso repetido (`CP-17`). Se añadió la marca `(tablet, …)`, porque el lápiz no se puede probar en la PC.
