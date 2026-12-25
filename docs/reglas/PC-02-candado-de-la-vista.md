# PC-02 · Candado de la vista

- **Estado:** Aprobada por Leyni el 25/12/2026
- **Origen:** PC-02 (`docs/requisitos.md` §8). Amplía RF-03 y RF-12
- **Dónde:** la hoja de los cuadernos y el lector de PDF, en la tablet

## Por qué

Al escribir, la mano apoyada mueve la hoja o cambia de página sin querer. El candado de otras apps solo bloquea el zoom, y no basta: aquí la vista queda congelada entera.

## Reglas

- **R1.** MIENTRAS el candado está activado, la app DEBE conservar el zoom y la posición de la hoja, aunque se use el dedo o «Ajustar».
- **R2.** MIENTRAS el candado está activado, la app DEBE seguir en la misma página, aunque se use ◀ ▶, «Ir a…» o la barra deslizable.
- **R3.** MIENTRAS el candado está activado, la app DEBE impedir crear, duplicar, mover y eliminar páginas.
- **R4 (tablet, CP-19).** MIENTRAS el candado está activado, el lápiz DEBE seguir escribiendo y borrando, y deshacer y rehacer DEBEN funcionar.
- **R5 (tablet, CP-19).** MIENTRAS el candado está activado, el dedo DEBE poder abrir y editar los cuadros de texto.
- **R6.** El candado DEBE estar quitado al abrir un cuaderno o un PDF, y seguir activado solo hasta que se toque otra vez o se salga.
- **R7.** CUANDO se gira la tablet con el candado activado, la app DEBE acomodar la hoja a la pantalla, con el mismo porcentaje de zoom y el candado activado.

## Ejemplos

| Regla | Dado | Cuando | Entonces |
| --- | --- | --- | --- |
| R1 | La hoja está al 200 % y el candado activado | Deslizas un dedo o separas dos | La hoja no se mueve y sigue al 200 % |
| R1 | La hoja está al 200 % y el candado activado | Tocas «Ajustar» | Sigue al 200 % |
| R2 | Estás en la página 3 de 10 y el candado activado | Tocas ▶ | Sigues en la página 3 |
| R2 | Un PDF está en la página 40 y el candado activado | Mueves la barra deslizable | Sigues en la página 40 |
| R3 | Un cuaderno tiene 5 páginas y el candado activado | Tocas «Página nueva» o «Eliminar» | El cuaderno sigue con las mismas 5 páginas, y no aparece ninguna pregunta |
| R4 | El candado está activado | Escribes con el lápiz y tocas deshacer | El trazo aparece y luego se quita |
| R5 | La página tiene un cuadro de texto y el candado activado | Lo tocas con el dedo y escribes | El texto cambia y la hoja no se mueve |
| R6 | El candado está activado al 200 % | Lo tocas otra vez | La hoja sigue al 200 %, y ya puedes moverla y cambiar de página |
| R6 | El candado está activado | Sales del cuaderno y vuelves a entrar | El candado está quitado |
| R7 | La hoja está al 150 % y el candado activado | Giras la tablet | La hoja se acomoda, sigue al 150 % y el candado sigue activado |

## Fuera de alcance

- Escribir sobre el PDF (RF-13, v1.x). Hasta entonces, en el lector solo aplican R1, R2, R6 y R7.
- El modo pizarra (RF-34, v1.4): usará el candado, y sus reglas se escribirán entonces.
- Recordar el candado al cerrar la app.
- El aspecto y el lugar del botón: provisional en el S1, definitivo en la etapa 7.

## Preguntas abiertas

Ninguna. Leyni respondió el 25/12/2026 las cuatro que faltaban: operaciones de página (R3), cuadros de texto (R5), duración (R6) y giro (R7).
