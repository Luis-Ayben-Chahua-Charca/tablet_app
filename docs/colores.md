# Colores de tinta y de hoja

> **Base aprobada por Leyni el 25/12/2026 (PC-04 y PC-06).** Los tonos exactos se ajustan en la etapa 7. Lo que la app usa hoy está en `shared/src/commonMain/kotlin/app/cuaderno/ink/ToolSettings.kt`: solo los marcados con «Sí».

**Contraste** es cuánto se distingue la tinta de la hoja: 1 es invisible y 21 es negro sobre blanco. Se busca **3 o más**.

## Lápiz

| Color | Código | Hoy | Sobre blanco | Sobre hoja oscura |
| --- | --- | --- | --- | --- |
| Negro | `#000000` | Sí | 21,0 | 1,6 |
| Gris | `#616161` | Nuevo | 6,2 | 2,1 |
| Azul marino | `#1E3A8A` | Nuevo | 10,4 | 1,3 |
| Azul | `#1A56DB` | Sí | 6,2 | 2,1 |
| Celeste | `#0277BD` | Nuevo | 4,8 | 2,7 |
| Turquesa | `#00796B` | Nuevo | 5,3 | 2,5 |
| Verde | `#2E7D32` | Sí | 5,1 | 2,6 |
| Marrón | `#6D4C41` | Nuevo | 7,6 | 1,7 |
| Naranja | `#EF6C00` | Sí | 3,1 | 4,3 |
| Rojo | `#D32F2F` | Sí | 5,0 | 2,6 |
| Rosa | `#D81B60` | Nuevo | 4,9 | 2,7 |
| Morado | `#7B1FA2` | Sí | 8,2 | 1,6 |
| Blanco | `#FFFFFF` | Nuevo, para hoja oscura | 1,0 | 13,2 |
| Mostaza | `#F9A825` | Nuevo, para hoja oscura | 2,0 | 6,7 |

Además, un **color a elección**, con los últimos usados a mano.

## Resaltador

Todos llevan 40 % de opacidad (`0x66`), para que se lea el texto de abajo.

| Color | Código | Hoy |
| --- | --- | --- |
| Amarillo | `#FFEB3B` | Sí |
| Verde | `#76FF03` | Sí |
| Rosa | `#FF4081` | Sí |
| Celeste | `#29B6F6` | Sí |
| Naranja | `#FF9100` | Nuevo |
| Lila | `#B388FF` | Nuevo |
| Turquesa | `#1DE9B6` | Nuevo |
| Gris | `#90A4AE` | Nuevo |

## Hoja

| Hoja | Código |
| --- | --- |
| Blanca (la de hoy) | `#FFFFFF` |
| Crema | `#FFF8E1` |
| Gris claro | `#ECEFF1` |
| Oscura | `#263238` |

**Por resolver:** casi toda la paleta se ve mal sobre la hoja oscura. Los colores de línea se eligen junto con la hoja, en la etapa 7.
