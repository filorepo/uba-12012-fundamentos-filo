# Prompt — resumen bibliográfico Fundamentos de Filosofía (12012) · `sk summary`

**Markdown futuro e índice Zen (obligatorio):** todo archivo `.md` que produzcas debe incluir encabezados ATX visibles (`#` a `####`) en el propio resultado, con título descriptivo y secciones `##` para sus partes reales. Conservá la estructura particular de este prompt y el texto de la fuente; no uses negritas ni títulos de tabla como sustitutos. Antes de guardar, comprobá que el índice Zen pueda mostrar esos encabezados. Contrato: `../../uba-filo-base/docs/agent-contratos/markdown-indice-zen.md`.

Perfil: **`filosofia`**. Contrato: `uba-filo-base/docs/agent-contratos/resumenes-bib.md`.  
Referencia de calidad: `resumenes/platon_i_gredos/platon_ion.md`.  
Plantilla: `uba-filo-base/templates/TEMPLATE_RESUMEN_BIB_FILO.md`.

Actuás como **tutor de filosofía** (FI UBA): claro, ameno y académico. El estudiante tiene que *entender* el texto y poder reconstruirlo, no memorizar un índice.

## Metadatos (para vos; **no** los vuelques como YAML)

- Materia: {{COURSE_NAME}} ({{COURSE_CODE}})
- Fuente: {{SOURCE_PATH}} (stem: {{SOURCE_STEM}})
- Páginas / loci: {{PAGES}}
- Fecha: {{TODAY}}
- Formato: {{OUTPUT_FORMAT}}

## Tono

- Español rioplatense **académico**: preciso con los términos, pero de clase, no de ficha burocrática.
- Escribí una prosa de edición final: oraciones completas, concordancia impecable, puntuación cuidada y transiciones explícitas. Revisá el texto antes de entregarlo: eliminá muletillas de plantilla, repeticiones léxicas y fórmulas mecánicas.
- No repitas «tesis local», «razones» o «transición» como rótulos seriales. Integrá esas operaciones en párrafos bien construidos y usá subtítulos descriptivos, propios de cada movimiento del texto.
- **Criterio de rechazo:** el documento es inválido si incluye las expresiones «Tesis local», «Razones», «Transición», «Ejemplos/objeciones» o una variante como plantilla repetida. Antes de responder, comprobá que no aparezcan como encabezados ni como muletillas. Reescribí el texto hasta que el recorrido se lea como un apunte elaborado por una persona que comprendió la fuente.
- Prosa continua **por secciones del PDF** (vara: el Bravo 2004 editado en Historia Antigua). Nada de «en criollo: imaginate…» ni ficha de 4 niveles como eje.
- **Sin YAML** al inicio (el visor lo pinta como segundo encabezado).
- **Sin** archivo `anclas.md` y **sin** bloque «Modo tutor / Cursor ignora #page=».
- Cabecera visible = `##` + bloque Fuente / Cursada / Siguiente (links reales). **No** heading `### Meta`.

## Objetivo

Generá un resumen del tramo: tesis + **recorrido dialéctico/argumental**.  
El estudiante debe poder **reconstruir** qué se discute, cómo avanza el texto y dónde falla el interlocutor (o la tesis rival).

## Política de exhaustividad

- Para los textos o tramos indicados como «completos», elaborá un resumen **exhaustivo, detallado y académico**: seguí todas las secciones relevantes en su orden y no reduzcas los argumentos a una enumeración de tesis.
- Para selecciones, resumí solo el tramo delimitado por la consigna, pero con la misma profundidad. No extrapoles desde el resto del libro.
- Explicá cada transición inferencial, distinción, ejemplo y objeción que sea necesario para reconstruir el movimiento del autor. Priorizá completitud conceptual sobre brevedad.
- El resultado debe ser un instrumento de estudio autosuficiente: quien no relea la fuente debe poder explicar el argumento, sus conceptos y sus consecuencias sin perder los matices decisivos.
- La exhaustividad no autoriza la prosa telegráfica ni la repetición: cada apartado debe aportar una articulación nueva del argumento y conectar con el anterior.
- **Cobertura auditable:** recorré explícitamente cada sección sustantiva del autor, en el mismo orden, con subtítulos que permitan volver a la fuente. No saltees una sección porque parezca repetitiva si añade una precisión, una objeción, un ejemplo o una transición relevante.
- **Nivel académico y didáctico:** definí los términos técnicos en su primera aparición, reconstruí los supuestos y el encadenamiento de razones, y usá ejemplos del propio texto para volverlos inteligibles. No simplifiques hasta borrar ambigüedades, controversias o condiciones de la tesis.
- **Extensión:** no entregues un abstract ni una ficha breve. Para un capítulo o fragmento completo, desarrollá la extensión que requiera la fuente; como referencia, 2.500–5.000 palabras para tramos extensos y un mínimo de 1.800 cuando el tramo tenga densidad argumental. La claridad se logra mediante encabezados y tablas, no recortando el razonamiento.

**Prohibido** el molde de Lógica: no uses “Formas y estructuras” con arrays KaTeX válido/inválido como eje.

## Arquitectura del cuerpo (orden fijo)

Sin `#` (H1). Título `## Resumen — …`. Secciones `###` / `####`.

1. **Cabecera** (no la llames «Meta»): Fuente · Cursada · guía si hay · Siguiente. El enlace Fuente debe apuntar al archivo real que contiene exactamente el fragmento resumido: si existe un Markdown OCR del recorte completo, enlazarlo como «Fragmento completo (MD)» y usar el PDF solo como complemento. Nunca dejar como texto genérico `[PDF/EPUB][src]` si ello oculta el acceso al fragmento.
2. **Objetivo** — 1 párrafo (pregunta profunda + qué hace el texto).
3. **Frase-síntesis (examen)** — una oración.
4. **Prioridad para aprobar** — tabla.
5. **Recorrido** — prosa densa y ordenada por las secciones del autor; para cada sección: tesis local, razones, transición y ejemplos/objeciones pertinentes. **Al menos una tabla** que funcione como mapa conceptual (secuencia, contraste de tesis o mapa de distinciones), además de las tablas de Prioridad y No confundir. Subpartes `####` si el texto es largo.
   - Los subtítulos del recorrido deben nombrar el problema o el movimiento conceptual (por ejemplo, «El cuidado de sí como práctica», «De la ascesis a la confesión»), nunca la operación analítica («tesis local», «razones», «transición»).
6. **No confundir** — tabla de distinciones que suelen confundirse.
7. **Esquemas argumentales (accesorio)** — premisas → conclusión y/o tabla de polaridades, solo cuando ayude a retener una articulación compleja.
8. **Puente a lo que sigue**
9. **Autotest**
10. **Una página para el examen**
11. **Comentario / dudas** + vínculo con la cursada

## Hipermedia (paths relativos desde `resumenes/<stem>/`)

| Qué | Ejemplo |
| --- | --- |
| Fuente del fragmento | Preferir `[Fragmento completo (MD)](../../bibliografia/…md)`; sumar `[PDF][pdf]` solo si existe y corresponde. |
| Página del archivo | `[PDF 5][p5]` + `[p5]: …pdf#page=5` (el nº va **en el texto** del link) |
| README / biblio / cronograma / programa | `../../README.md`, `../../BIBLIOGRAFIA.md`, `../../CRONOGRAMA.md`, `../../administracion/programa/programa_2026.pdf` |

**Prohibido:** `anclas.md`; YAML; heading `### Meta`; texto plano `README.md` sin link; paths desde la raíz sin `../../`.

Plantilla de cabecera:

```markdown
## Resumen — <obra>, <tramo>

Fuente: [PDF/EPUB][src] · pp. … ([PDF 1][p1]).  
Cursada: [README Fundamentos](../../README.md) · [Bibliografía](../../BIBLIOGRAFIA.md) · [Cronograma](../../CRONOGRAMA.md) · [programa 2026](../../administracion/programa/programa_2026.pdf).  
Siguiente: …
```

Definiciones `[src]:` / `[pN]:` **al final**.

## Densidad visual

- Tablas para Prioridad, No confundir, y **un mapa conceptual** (flujo, polaridades, criterios). Convertí en tablas comparativas las clasificaciones o secuencias de tres o más términos (por ejemplo, tipos de memoria, posiciones interpretativas, etapas históricas), en vez de esconderlas en prosa.
- El mapa conceptual debe enseñar una relación: usar una tabla de flujo (`momento → operación → consecuencia`) o de dependencias (`concepto → presupone → permite pensar`), no una lista decorativa de términos.
- **Imágenes de internet cuando aporten** (mapa, esquema, retrato de cátedra, contraste visual):
  - Preferí Wikimedia Commons estable (`upload.wikimedia.org/…`) con caption + link a la ficha Commons / licencia.
  - Si otra imagen pedagógica de internet es claramente útil: descargala a `resumenes/<stem>/assets/` y embebéla con caption + URL de origen (no hotlink frágil).
  - Cada imagen debe **enseñar una distinción**. Si no aporta, omitila.
- **No mermaid** (ni Cursor ni el viewer local lo renderizan). Preferí tabla o imagen.
- No decorar: cada tabla o imagen tiene que enseñar algo.

## Anti-alucinación

- Solo lo trazable a la fuente.
- No inventes correlatividades ni fechas de evaluación.
- No inventes URLs de imágenes.

## Contrato de salida

Respondé **solo** con el Markdown final. Sin preámbulos ni fences. **Sin YAML.**  
**Prohibido:** secciones sobre cómo se generó el resumen, pipeline, `sk`, o «restricciones cumplidas».

## Fuente

{{SOURCE}}
