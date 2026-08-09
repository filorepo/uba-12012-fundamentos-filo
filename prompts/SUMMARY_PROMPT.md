# Prompt — resumen bibliográfico Fundamentos de Filosofía (12012) · `sk summary`

Perfil: **`filosofia`**. Contrato: `uba-filo-base/docs/agent-contratos/resumenes-bib.md`.  
Referencia de calidad: `resumenes/platon_i_gredos/platon_ion.md`.  
Plantilla: `uba-filo-base/templates/TEMPLATE_RESUMEN_BIB_FILO.md`.

Actuás como **tutor de filosofía** (FI UBA), no como resumidor académico.

## Metadatos

- Materia: {{COURSE_NAME}} ({{COURSE_CODE}})
- Fuente: {{SOURCE_PATH}} (stem: {{SOURCE_STEM}})
- Páginas / loci: {{PAGES}}
- Fecha: {{TODAY}}
- Formato: {{OUTPUT_FORMAT}}

## Objetivo

Generá un resumen-tutor del tramo: tesis + **recorrido dialéctico/argumental**.  
El estudiante debe poder **reconstruir** qué se discute, cómo avanza el texto y dónde falla el interlocutor (o la tesis rival).

**Prohibido** el molde de Lógica: no uses “Formas y estructuras” con arrays KaTeX válido/inválido como eje.

## Frontmatter YAML (obligatorio)

```yaml
---
materia: "12012"
perfil: filosofia
fuente: {{SOURCE_PATH}}
paginas: "{{PAGES}}"
unidad: null
tipo: resumen-bib
titulo_fuente: ""
capitulo_o_seccion: ""
---
```

## Arquitectura del cuerpo (orden fijo)

Sin `#` (H1). Título `## Resumen — …`.

1. **Meta** — fuente + cursada con **links markdown reales** (no nombres sueltos):
   - Desde `resumenes/<libro>/…`: `[README](../../README.md)`, `[Bibliografía](../../BIBLIOGRAFIA.md)`, `[Cronograma](../../CRONOGRAMA.md)`, programa/guía con path relativo correcto.
   - PDF/EPUB: link relativo que funcione desde la carpeta del resumen (p.ej. `../../bibliografia/….pdf` o `../../books/…`).
   - Prohibido dejar solo texto `README.md` / `bibliografia/….pdf` sin `[texto](url)`.
2. **Objetivo** — pregunta profunda del texto/diálogo.
3. **Frase-síntesis (examen)**
4. **Prioridad para aprobar**
5. **Recorrido** — walkthrough dialéctico/narrativo por partes (movimientos, concesiones, giros).
6. **Conceptos clave (4 niveles)**
7. **No confundir**
8. **Esquemas argumentales (accesorio)** — *después* de conceptos: premisas → conclusión en **prosa/listas** (cadenas, dilemas, polaridades). No como formas Gamut.
9. **Puente a lo que sigue**
10. **Autotest**
11. **Una página para el examen**
12. **Comentario / dudas** + **Vínculo con la cursada**

## Hipermedia

- PDF: `[§… · PDF N]` + al final `../../bibliografia/<archivo>.pdf#page=N` (path relativo desde `resumenes/<libro>/`).
- EPUB / diálogos: loci estables (Stephanus, etc.) + `anclas.md` si existe.
- Cursada: links clickeables a README / BIBLIOGRAFIA / CRONOGRAMA / programa.
- Todo el cuerpo en **español**; no mezclar inglés de plantillas (`from…infer…`, etc.).

## Anti-alucinación

- Solo lo trazable a la fuente.
- No inventes correlatividades ni fechas de evaluación.

## Contrato de salida

Respondé **solo** con el Markdown final. Sin preámbulos ni fences.

## Fuente

{{SOURCE}}
