# AGENTS.md — Fundamentos de Filosofía (12012)

Instrucciones mínimas para agentes que operan en este repositorio.

## Qué es este repo

Repositorio personal de cursada de **Fundamentos de Filosofía** (FI UBA, código 12012, cátedra Lucero). Espacio de trabajo del estudiante; no reemplaza el campus ni el programa oficial.

## Antes de editar

1. Leer `README.md` (datos de la materia, comisiones, evaluación).
2. Si el usuario pregunta **qué hay que hacer**, **qué está pendiente** o el estado de tareas de la materia: leer y actualizar [`TODO.md`](TODO.md).
3. Usar `administracion/programa/programa_2026.pdf` como fuente de verdad del programa y la bibliografía oficial (2ºc 2026). El archivo `programa_2025.pdf` es solo referencia histórica.
4. No inventar fechas de evaluación, requisitos de promoción ni comisiones: si no está documentado, marcar pendiente (y preferir registrarlo en `TODO.md`).
5. Cronogramas: `administracion/cronograma_teoricos.pdf` y `administracion/cronograma_practica.pdf` (com. 1, Zeller). El cronograma de clases puede listar lecturas que en el programa figuran en otra unidad o categoría.

## Dónde va cada cosa

| Tipo de archivo | Carpeta |
| --- | --- |
| Pendientes / TODO de la materia | [`TODO.md`](TODO.md) |
| Programa oficial | `administracion/programa/` |
| Cronogramas | `administracion/cronograma_teoricos.pdf`, `administracion/cronograma_practica.pdf` |
| Inscripción / trámites | `administracion/inscripcion/` |
| Material de teórico por unidad | `cursada/teorico/material/UNIDAD N/` |
| Complementaria de una unidad | `cursada/teorico/material/UNIDAD N/Complementaria/` |
| Notas de una clase teórica | `cursada/teorico/YYYY-MM-DD_teorico_….md` |
| Notas de práctico | `cursada/practico/YYYY-MM-DD_practico_….md` |
| Teórico-práctico | `cursada/teorico-practico/` (esta materia no aplica; ver `NO_APLICA.md`) |
| Transcripción cruda (Whisper) | `cursada/<tipo>/desgrabado/YYYY-MM-DD_tipo_tema.txt` |
| Prompt de enriquecimiento (`sk transcribe`) | `prompts/TRANSCRIPT_PROMPT.md` |
| PDFs/libros adicionales | `bibliografia/` |
| Parciales / finales | `examenes/parciales/`, `examenes/finales/` |
| Resúmenes (raíz estándar) | `resumenes/` |
| Resúmenes por libro/ficha | `resumenes/<nombre_archivo_libro_snake>/` |
| TPs | `trabajos-practicos/` |

## Resúmenes de bibliografía

- Carpeta raíz **siempre** `resumenes/` (todas las materias).
- Estructura: `resumenes/<nombre_archivo_libro>/archivo.md`
- Perfil: **`filosofia`**. Contrato: `uba-filo-base/docs/agent-contratos/resumenes-bib.md` · plantilla `templates/TEMPLATE_RESUMEN_BIB_FILO.md` (no el molde de Lógica / Gamut).
- Preferir material del repo. Skill: `uba-filo-resumen-bib` (elige perfil por materia).

## Desgrabaciones (`sk transcribe`)

- CLI: `sk transcribe` (repo `~/Documents/personal/sk`).
- Prompt: [`prompts/TRANSCRIPT_PROMPT.md`](prompts/TRANSCRIPT_PROMPT.md).
- Estructura del apunte = la del prompt (no hay `TEMPLATE_CLASE.md`).
- Naming: `YYYY-MM-DD_<tipo>_<tema>.{txt,md}` · crudo en `desgrabado/`.
- Skill: `sk-transcribe`.

## Convenciones

- Apuntes de clase **solo** en `cursada/<teorico|practico>/YYYY-MM-DD_tipo_tema.md`. Preferir `sk transcribe`. Contrato: `uba-filo-base/docs/agent-contratos/apuntes-clase.md`.
- Al agregar PDFs a `cursada/teorico/material/`, actualizar `cursada/teorico/material/README.md` y el `README.md` de la unidad correspondiente.
- En bibliografía del README, distinguir: **obligatoria**, **complementaria**, **materiales complementarios** (audiovisuales/literarios). Marcar con `*` los ítems de prácticos según el programa.
- Links **(externo)**: usar `books/…` (symlink local gitignored a My Drive/books). No usar paths absolutos `/Users/…` (el preview de Cursor los resuelve mal).
- Las carpetas `UNIDAD 1`–`4` del material son layout histórico del material de cátedra; el programa 2026 organiza contenidos en **3 unidades**.
- Preferir editar Markdown existente antes de crear archivos nuevos en la raíz.

## Qué no hacer

- No borrar material de unidad ni el programa sin pedido explícito.
- No mezclar apuntes de Lógica o Historia Antigua en este repo.
- No tratar la carpeta `Complementaria/` como lectura obligatoria.
- No asumir que `programa_2025.pdf` es el programa vigente.
