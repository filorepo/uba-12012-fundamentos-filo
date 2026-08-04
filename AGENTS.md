# AGENTS.md — Fundamentos de Filosofía (12012)

Instrucciones mínimas para agentes que operan en este repositorio.

## Qué es este repo

Repositorio personal de cursada de **Fundamentos de Filosofía** (FI UBA, código 12012, cátedra Lucero). Espacio de trabajo del estudiante; no reemplaza el campus ni el programa oficial.

## Antes de editar

1. Leer `README.md` (datos de la materia, comisiones, pendientes).
2. Usar `administracion/programa/programa.pdf` como fuente de verdad del programa y la bibliografía oficial.
3. No inventar fechas de evaluación, requisitos de promoción ni comisiones: si no está documentado, marcar pendiente.

## Dónde va cada cosa

| Tipo de archivo | Carpeta |
| --- | --- |
| Programa oficial | `administracion/programa/` |
| Inscripción / trámites | `administracion/inscripcion/` |
| Material de teórico por unidad | `cursada/teorico/material/UNIDAD N/` |
| Complementaria de una unidad | `cursada/teorico/material/UNIDAD N/Complementaria/` |
| Notas de una clase teórica | `cursada/teorico/` |
| Notas de práctico | `cursada/practico/` |
| Teórico-práctico | `cursada/teorico-practico/` (esta materia no aplica; ver `NO_APLICA.md`) |
| PDFs/libros adicionales | `bibliografia/` |
| Parciales / finales | `examenes/parciales/`, `examenes/finales/` |
| Resúmenes (raíz estándar) | `resumenes/` |
| Resúmenes por libro/ficha | `resumenes/<nombre_archivo_libro_snake>/` |
| TPs | `trabajos-practicos/` |

## Resúmenes de bibliografía

- Carpeta raíz **siempre** `resumenes/` (todas las materias).
- Estructura: `resumenes/<nombre_archivo_libro>/archivo.md`
- Contrato: `uba-filo-base/docs/agent-contratos/resumenes-bib.md` · plantilla `templates/TEMPLATE_RESUMEN_BIB.md`.
- Preferir material del repo. Skill: `uba-filo-resumen-bib`.

## Convenciones

- Apuntes de clase: `YYYY-MM-DD_tipo_tema.md` (usar `TEMPLATE_CLASE.md`).
- Al agregar PDFs a `cursada/teorico/material/`, actualizar `cursada/teorico/material/README.md` y el `README.md` de la unidad correspondiente.
- En bibliografía del README, distinguir: **obligatoria**, **complementaria**, **materiales complementarios** (audiovisuales/literarios).
- Preferir editar Markdown existente antes de crear archivos nuevos en la raíz.

## Qué no hacer

- No borrar material de unidad ni el programa sin pedido explícito.
- No mezclar apuntes de Lógica o Historia Antigua en este repo.
- No tratar la carpeta `Complementaria/` como lectura obligatoria.
