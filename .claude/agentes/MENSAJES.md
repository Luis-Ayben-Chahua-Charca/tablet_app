# MENSAJES.md: plantillas de mensajes entre agentes

> Reglas de uso en `AGENTS.md` §7. Se mandan con `SendMessage` al nombre exacto de la sesión: **Arquitecto**, **Scrum Master**, **Codificador alto**, **Codificador medio** o **Auditor**. Si la destinataria no está activa, el mensaje completo va en la respuesta a Leyni.

## CONSULTA (cualquier rol → Arquitecto)

```text
CONSULTA · De: <rol> · Issue/PR: #<n> · Fecha: dd/mm/aaaa
Asunto: <una línea>
Contexto: <qué pide el issue y qué se encontró, con rutas>
Conflicto: <qué documento, ADR o PC choca con qué>
Opciones:
- A (recomendada): <qué se hace> · Efecto: <…> · Costo: <…>
- B: <…>
Mientras tanto: <lo que avanzo sin la decisión>
```

## DECISIÓN (Arquitecto → quien consultó)

```text
DECISIÓN · Issue/PR: #<n> · <ADR-NN | sin ADR> · Fecha: dd/mm/aaaa
Decisión: <opción y porqué, en una o dos frases>
Cambios: <qué, en qué archivo y quién lo aplica>
No se toca: <lo que queda igual>
Registro: <la fila lista para pegar en arquitectura.md §10, si lleva ADR>
```

## SPRINT (Arquitecto → Scrum Master, ya aprobado por Leyni)

```text
SPRINT · S<n> · Fechas: dd/mm a dd/mm · Hito: <versión>
Objetivo: <una frase>
Elementos, en orden:
1. <título> · Origen: <RF | PC | PQ | AUD> · Criterios: <…> · Documentos: <…> · Depende de: <…>
Necesita de Leyni: <tablet, Figma, decisiones>
Queda fuera: <…>
```

## HALLAZGO (cualquier rol → Scrum Master)

```text
HALLAZGO · De: <rol> · Surgió en: #<n> · Fecha: dd/mm/aaaa
Qué pasa: <una o dos frases, con pantalla o archivo y línea>
Cómo se reproduce: <pasos>
Severidad: <Crítico | Alto | Medio | Bajo>
Causa probable: <confirmada | sospecha>
Clasificación sugerida: Codificador <alto (condición N) | medio>
Decisión: <no requiere | consultada al Arquitecto>
```

## AVISO (cualquier rol → cualquier rol)

```text
AVISO · De: <rol> · Issue/PR: #<n> · Fecha: dd/mm/aaaa
<qué pasó y qué debería hacer quien lo recibe, si algo>
```

## TRASPASO (Codificador → Codificador, en `.git/TRASPASO_<n>.md`)

```text
TRASPASO · Issue: #<n> · De: Codificador <alto|medio> · Fecha: dd/mm/aaaa
Motivo: <condición de CODIFICADOR.md §2>
Hecho: <…>
Falta: <…>
Archivos tocados: <rutas> · En el índice: <rutas, o "nada">
Decisiones ya tomadas: <…>
Siguiente paso: <qué hacer primero>
```

## ESCALAMIENTO (cualquier rol → Leyni, en la respuesta)

```text
ESCALAMIENTO · De: <rol> · Issue/PR: #<n>
Motivo: <alcance | diseño | plan | irreversible | desacuerdo | git>
Pregunta: <una sola>
Recomendación: <la opción y por qué>
```
