# AGENTS.md — Fundamentos de Filosofía (12012)

Instrucciones mínimas para agentes que operan en este repositorio.

**Todo Markdown futuro:** al generar o regenerar cualquier archivo `.md`, aplicar el [contrato de encabezados para el índice Zen](../uba-filo-base/docs/agent-contratos/markdown-indice-zen.md). El resultado debe contener encabezados ATX reales (`#` a `####`) que describan sus partes; en documentos extensos, usar secciones `##` y subsecciones cuando correspondan. No hace falta adaptar los Markdown existentes salvo pedido expreso.

**Viewer compartido y autores:** para actualizar funciones, estilos, audio, prompts o fichas globales, leer [AGENTS troncal](../uba-filo-base/AGENTS.md#mantenimiento-de-las-funciones-del-viewer) y [mantenimiento vigente](../uba-filo-base/docs/agent-contratos/mantenimiento-viewer.md). Las fichas se agregan/actualizan en `uba-filo-base/carrera/autores/` siguiendo [el procedimiento](../uba-filo-base/carrera/autores/README.md#agregar-o-actualizar-una-ficha), con revisión, respaldo y fuentes; no duplicarlas en libros ni en esta materia. Conservar el comportamiento vigente de audio, búsqueda y UX; los planes de incrementos son antecedentes históricos.

**Enriquecer un artículo o libro MD:** seguir [`../uba-filo-base/docs/agent-contratos/enriquecer-fuente.md`](../uba-filo-base/docs/agent-contratos/enriquecer-fuente.md). «Enriquecer» incluye OCR cotejado, resaltados pertinentes, comentarios Markdown estructurados y desarrollados (resumen en el título, tablas/esquemas e imágenes verificadas cuando ayuden) y conceptos breves anclados a uno–cinco párrafos; guardar en `.meta/` y verificar en el viewer.

**Listas de lectura por parcial:** seguir [contrato de lecturas](../uba-filo-base/docs/agent-contratos/lecturas-parcial.md) y el prompt compartido `uba-filo-base/prompts/READING_LIST_PROMPT.md`. Catálogo en `examenes/<instancia>/lecturas.json`; estados/criticidad personales en `.meta/reading_progress.json`. Preservar rangos, grupos, faltantes y progreso; no inferir aprendizaje ni alcance. Bookmarks: tecla `'`, quitar en HOME/popup sin borrar documentos.

- **Formato visible de fechas:** toda columna Markdown de fecha —encabezada `Fecha`, `Fecha ...`, `Inicio` o equivalente— usa exclusivamente `DDD DD/MM/AA` en español (por ejemplo, `Jue 08/10/26`), sin horarios anexos; los rangos llevan el día de la semana en ambos extremos. Excepciones técnicas: `cursada/README.md` y `examenes/fechas.md` conservan ISO `YYYY-MM-DD` porque el viewer los parsea.

## Qué es este repo

Repositorio personal de cursada de **Fundamentos de Filosofía** (FI UBA, código 12012, cátedra Lucero). Espacio de trabajo del estudiante; no reemplaza el campus ni el programa oficial.

## Antes de editar

1. Leer `README.md` (datos, comisiones, evaluación). Cronograma → [`CRONOGRAMA.md`](CRONOGRAMA.md). TPs → [`tps/README.md`](tps/README.md). Calificaciones → [`CALIFICACIONES.md`](CALIFICACIONES.md). Bibliografía → [`BIBLIOGRAFIA.md`](BIBLIOGRAFIA.md).
2. Si el usuario pregunta **qué hay que hacer**, **qué está pendiente** o el estado de tareas de la materia: leer y actualizar [`TODO.md`](TODO.md).
3. Usar `administracion/programa/programa_2026.pdf` como fuente de verdad del programa y la bibliografía oficial (2ºc 2026). El archivo `programa_2025.pdf` es solo referencia histórica.
4. No inventar fechas de evaluación, requisitos de promoción ni comisiones: si no está documentado, marcar `TBD` en [`examenes/fechas.md`](examenes/fechas.md) (y el volcado humano en `CRONOGRAMA.md`).
5. Cronogramas PDF: `administracion/cronograma_teoricos.pdf` y `administracion/cronograma_practica.pdf` (com. 1, Zeller). Volcado editable: [`CRONOGRAMA.md`](CRONOGRAMA.md). El cronograma puede listar lecturas que en el programa figuran en otra unidad o categoría.

## Dónde va cada cosa

| Tipo de archivo | Carpeta |
| --- | --- |
| Pendientes / TODO de la materia | [`TODO.md`](TODO.md) — `[ ]` por hacer · `[/]` en progreso · `[x]` completo (badge viewer = en progreso) |
| Datos / evaluación / comisiones | [`README.md`](README.md) |
| Horario, fechas, clases (teórico/práctico) | [`CRONOGRAMA.md`](CRONOGRAMA.md) |
| Listado bibliográfico del programa | [`BIBLIOGRAFIA.md`](BIBLIOGRAFIA.md) |
| Programa oficial | `administracion/programa/` |
| Cronogramas (PDF) | `administracion/cronograma_teoricos.pdf`, `administracion/cronograma_practica.pdf` |
| Inscripción / trámites | `administracion/inscripcion/` |
| Notas / desgrabado / lecture de una clase | `cursada/<tipo>/<YYYY-MM-DD>/<tipo>_<tema>.{md,txt,mp4,vtt}` + `notas.md` corto |
| Índice de clases | [`cursada/README.md`](cursada/README.md) · atajo **CURSADA** |
| Teórico-práctico | `cursada/teorico-practico/` (esta materia no aplica; ver `NO_APLICA.md`) |
| Prompt de enriquecimiento (`sk transcribe`) | `prompts/TRANSCRIPT_PROMPT.md` |
| Prompt de resumen (`sk summary`) | `prompts/SUMMARY_PROMPT.md` |
| Prompt de QA de subtítulos | `uba-filo-base/prompts/LECTURE_SUBTITLES_QA_PROMPT.md` (compartido por todas las materias) |
| Prompts de generación del viewer (6 ítems) | [`prompts/viewer_generate.json`](prompts/viewer_generate.json) |
| Prompt de conceptos masivos del viewer | [`prompts/viewer_concepts.json`](prompts/viewer_concepts.json) · contrato `uba-filo-base/docs/agent-contratos/viewer-concepts.md` |
| Preguntas de estudio / niveles / rúbrica | [`prompts/study_questions.json`](prompts/study_questions.json) · contrato `uba-filo-base/docs/agent-contratos/study-progress.md` |
| Preguntas y respuestas de Super Guía | [`prompts/super_guia.json`](prompts/super_guia.json) · output [`super_guia/README.md`](super_guia/README.md) · contrato `uba-filo-base/docs/agent-contratos/super-guia.md` |
| PDFs/libros adicionales | `bibliografia/` |
| Exámenes de ejemplo | `examenes/<instancia>/<stem>.{pdf,md}` (p. ej. `primer_parcial/`) · contrato `uba-filo-base/docs/agent-contratos/examenes-ejemplo.md` |
| Fechas de evaluación (parseable) | [`examenes/fechas.md`](examenes/fechas.md) |
| Resúmenes (raíz estándar) | `resumenes/` |
| Resúmenes por libro/ficha | `resumenes/<nombre_archivo_libro_snake>/` |
| TPs | [`tps/`](tps/) · índice [`tps/README.md`](tps/README.md) |
| Entrega de TP | `tps/<nn>_<slug>/entrega.md` o `consigna_NN.md` (copia de la plantilla) |
| Calificaciones | [`CALIFICACIONES.md`](CALIFICACIONES.md) |
| Anotaciones del viewer (highlight / comentario) | `.meta/<ruta-del-md>.json` (espejo desde la raíz; no modifica el archivo) |

## Resúmenes de bibliografía

- Carpeta raíz **siempre** `resumenes/` (todas las materias).
- Estructura: `resumenes/<nombre_archivo_libro>/archivo.md`
- Perfil: **`filosofia`**. Contrato: `uba-filo-base/docs/agent-contratos/resumenes-bib.md` · plantilla `templates/TEMPLATE_RESUMEN_BIB_FILO.md` (no el molde de Lógica / Gamut).
- Preferir material del repo. Skill: `uba-filo-resumen-bib` (elige perfil por materia).
- CLI preferida: `sk summary PATH` (OpenAI vía sk). Prompt: [`prompts/SUMMARY_PROMPT.md`](prompts/SUMMARY_PROMPT.md) + `--instruction`. Salida default: `resumenes/<stem>/<slug>.md`. Skill: `sk-summary`.
- Formato: cabecera `##` + Fuente/Cursada (**sin YAML**, sin `anclas.md`); Prioridad/No confundir y mapas en **tablas**.
- **Estándar de calidad por defecto:** para una fuente o tramo pedido como completo, generar un resumen académico de máximo nivel, **exhaustivo, detallado y didáctico**. Debe cubrir cada sección sustantiva en orden, reconstruir tesis, supuestos, razones, objeciones, ejemplos y transiciones relevantes, y definir los tecnicismos en contexto. No entregar abstracts ni fichas breves: la extensión debe ser proporcional a la lectura (referencia: 2.500–5.000 palabras en tramos extensos; mínimo 1.800 cuando su densidad lo requiera). Incluir tablas que funcionen como mapa conceptual o diagrama textual, además de Prioridad y No confundir. En selecciones, respetar estrictamente el recorte indicado con la misma profundidad; no resumir el resto de la obra.
- **Edición y legibilidad:** el resumen es una pieza académica final, no una salida de plantilla. Exigir prosa gramaticalmente impecable, transiciones claras y subtítulos descriptivos; prohibir la repetición mecánica de rótulos como «tesis local», «razones» y «transición». La cabecera debe enlazar el **fragmento completo real** (MD OCR cuando exista), no un marcador genérico. Cuando una clasificación, secuencia o comparación tenga tres o más elementos, convertirla en una tabla o esquema Markdown que facilite el estudio; imágenes solo si enseñan una distinción y cuentan con fuente estable.

## Desgrabaciones (`sk transcribe`)

- CLI: `sk transcribe` (repo `~/Documents/personal/sk`).
- Prompt: [`prompts/TRANSCRIPT_PROMPT.md`](prompts/TRANSCRIPT_PROMPT.md).
- Estructura del apunte = la del prompt (no hay `TEMPLATE_CLASE.md`).
- Naming: `<tipo>_<tema>.{txt,md,mp4,vtt}` (la fecha va en la carpeta).
- Por clase: `cursada/<tipo>/<YYYY-MM-DD>/` (`.txt` crudo, `.md` apunte, `.mp4` lecture y `.vtt` homónimo).
- Skill: `sk-transcribe` / `sk-lecture`.
- Lecture desde el apunte final: `sk lecture <apunte.md> --target-minutes 35 --prompt prompts/LECTURE_PROMPT.md`. El override local acota la narración y preserva distinciones y cautelas; verificar duración real y subtítulos, no sólo el objetivo declarado.
- **Grabaciones en partes:** si pertenecen a la misma fecha/tipo, son una única clase. Unir en orden antes de transcribir, conservar originales y verificar duración; generar un audio canónico, **un único desgrabado TXT completo y un único apunte MD**. Registrar partes/duraciones en `notas.md` e indexar sólo el audio unido y el desgrabado completo. Las transcripciones por segmento o pasadas de diagnóstico son intermedios, no materiales separados de CURSADA. Seguir el contrato compartido de apuntes, sección «Grabaciones cortadas».
- **Política editorial por defecto:** el apunte debe ser una **desgrabación académica depurada**, no un resumen breve. Conservar el orden pedagógico, los razonamientos, ejemplos, preguntas y precisiones relevantes; limpiar solo muletillas, silencios, falsos comienzos, repeticiones mecánicas e información ajena a la clase. El detalle y la extensión son proporcionales a la transcripción.

## Convenciones

- Artefactos de clase **solo** en `cursada/<teorico|practico>/<YYYY-MM-DD>/…`. Preferir `sk transcribe` / `sk lecture`. Contrato: `uba-filo-base/docs/agent-contratos/apuntes-clase.md`.
- [`cursada/README.md`](cursada/README.md) es **solo el índice** (tablas Por fecha / Por tipo). No explicar el scaffold ahí. Convención:

```text
cursada/<tipo>/<YYYY-MM-DD>/
  <tipo>_<tema>.{txt,md,mp4,vtt}
  notas.md          # suplemento corto: se crea junto con el apunte
  .gitkeep          # si la fecha todavía no tiene material
```

`notas.md` no se crea vacío. Plantilla: `uba-filo-base/templates/TEMPLATE_NOTAS_CLASE.md`. Al agregar una clase: fila en Por fecha y en la tabla del tipo. Carpetas de fecha para todo el cuatrimestre; índice y viewer solo listan las que tienen contenido.
- Al crear un apunte de clase: **siempre** `notas.md` corto (de qué se trató + two-liners + links + espacio libre; cabecera con **ficha** o `TBD`) **y** fila en [`cursada/README.md`](cursada/README.md) (**Por fecha** y **Por tipo**). Si [`CRONOGRAMA.md`](CRONOGRAMA.md) tiene fila de esa fecha, linkear el apunte. No esperar “actualizá refs / README”.
- **No** crear `notas.md` vacío. Si la fecha no tiene contenido, dejar la carpeta (`.gitkeep` si hace falta); el viewer no muestra carpetas vacías.
- **Lectures y subtítulos:** cada MP4 —incluida cada `_parteN`— debe llevar un VTT homónimo generado desde el video final. No usar `--no-subtitles` salvo pedido explícito. Antes de cerrar, ejecutar el gate técnico y el QA lingüístico conservador de `uba-filo-base/docs/agent-contratos/apuntes-clase.md` con `uba-filo-base/prompts/LECTURE_SUBTITLES_QA_PROMPT.md`; contrastar terminología filosófica y nombres con el apunte, no reescribir la oralidad ni modificar timestamps.
- **No** usar `notas.md` como segundo apunte ni como resumen-bib; no reescribir notas legacy largas salvo pedido.
- En apuntes y notas cortas: **tablas** para mapas/relaciones; **no Mermaid** (Cursor preview no lo renderiza). Ver `prompts/TRANSCRIPT_PROMPT.md`.
- En resúmenes-bib: si aporta, embeber imagen pedagógica en `resumenes/<stem>/assets/` (o Commons estable) + caption; ver contrato `resumenes-bib.md`.
- PDFs de bibliografía **solo** en `bibliografia/` con layout target: `practica/` · `teorico/unidad_N/` · `teorico/campus/` (esta materia no usa `teorico-practico/`). Actualizar [`bibliografia/README.md`](bibliografia/README.md) y [`BIBLIOGRAFIA.md`](BIBLIOGRAFIA.md). No hay `cursada/teorico/material/`.
- **`bibliografia/` = fuentes originales.** Excepción: `sk ocr` deja `libro.md` **al lado** de `libro.pdf`; imágenes en `.assets/<stem>/`. `sk summary` / `say` / `lecture` van en `resumenes/<stem>/`. Al citar una fuente con OCR: enlaces normales a PDF + MD; el viewer deriva los iconos vectoriales por extensión. No insertar `ai-sparkle.svg`.
- Al cambiar cronogramas PDF: actualizar [`CRONOGRAMA.md`](CRONOGRAMA.md).
- En bibliografía, distinguir: **obligatoria**, **complementaria**, **materiales complementarios** (audiovisuales/literarios). Marcar con `*` los ítems de prácticos según el programa.
- Links **(externo)**: `bibliografia/{practica,teorico}/externos/<autor>/` (MD + `.assets/<stem>/`). No usar paths absolutos `/Users/…`.
- Preferir editar Markdown existente antes de crear archivos nuevos en la raíz.
- **Trabajos prácticos (entrega).** Plantilla canónica: `uba-filo-base/templates/TEMPLATE_TP.md`. Override local, si hace falta: `templates/TEMPLATE_TP.md` (este repo). Al **agregar un TP**: copiar la plantilla vigente a `tps/<nn>_<slug>/entrega.md` (o `consigna_NN.md` si hay varias entregas); completar carátula (DNI 30926897); **sin links a archivos del repo** (el MD se exporta a PDF); no redactar «Respuestas» salvo pedido; linkear esa copia en [`tps/README.md`](tps/README.md) **y** en `tps/<nn>_<slug>/README.md`.
- **Anotaciones del viewer:** resaltado, comentario y concepto de un `.md` viven en `.meta/<ruta-relativa>.json`. Para conceptualizar todos sus párrafos, ejecutar desde `uba-filo-base` primero `python3 viewer/concepts.py --repo-root ../uba-12012-fundamentos-filo --dry-run <ruta.md>` y luego sin `--dry-run`; el criterio disciplinar se edita en [`prompts/viewer_concepts.json`](prompts/viewer_concepts.json). No usar `--replace` salvo pedido. Contrato: `uba-filo-base/docs/agent-contratos/viewer-concepts.md`. No marcar el Markdown fuente ni borrar `.meta/` sin pedido.
- **Generar (viewer):** al seleccionar texto, el spark abre **6** prompts de [`prompts/viewer_generate.json`](prompts/viewer_generate.json), incluido «Explicación extendida» (título + prompt + selección + documento abierto → OpenAI → nota sin encabezados; no se guarda en el repo salvo «Agregar como comentario»). Contrato: `uba-filo-base/docs/agent-contratos/viewer-generate.md`. Atajo **RESÚMENES** del menú → [`resumenes/README.md`](resumenes/README.md). Atajo **CURSADA** → [`cursada/README.md`](cursada/README.md) + calendario HOME (`#/12012/__cursada__`).
- **Menú del viewer:** una sola lista de atajos (sin bloque de carpetas): HOME, PROGRESO, SUPER GUÍA, TODO, README, CRONOGRAMA, CURSADA, TPs, RESÚMENES, EXAMENES, BIBLIOGRAFIA, ADMINISTRACION, PROMPTS, ARCHIVOS (árbol; colapsado por default). Esta materia no tiene **EJERCICIOS**.
- **Práctica / simulador de examen:** botón 🧠 o atajo `\`; el programa más reciente delimita los temas y puede sumarse un archivo/libro y un enfoque. Los Markdown de exámenes reales se incluyen automáticamente para calibrar forma y dificultad. `default_complexity` debe representar el **Nivel parcial**. La corrección se calibra a un parcial presencial manuscrito: respuesta ideal y puntos son orientativos, no un checklist exhaustivo; notas altas deben ser alcanzables sin exigir aparato crítico no pedido. En oral no penalizar dicción, reiteraciones ni disfluencias comprensibles. Cada examen nuevo obliga a contrastar y, si aporta evidencia, ajustar niveles, consigna docente y rúbrica en [`prompts/study_questions.json`](prompts/study_questions.json), sin copiar preguntas. Historial en `.meta/study_progress.json` y dashboard **PROGRESO**. No borrar el historial ni exponer la respuesta ideal antes de evaluar. Contrato: `uba-filo-base/docs/agent-contratos/study-progress.md`.
- **Packs de examen (viewer):** etiquetas en [`.meta/content_tags.json`](.meta/content_tags.json). Kind: `primaria` / `secundaria` / `optativa`. Examen: `primer_parcial` / `segundo_parcial` (`examen` = prefijo de `CALIFICACIONES.md`). Multi-tag = varios assignments al mismo path. No marcar el `.md` fuente. Contrato: `uba-filo-base/docs/agent-contratos/content-tags.md`. Si falta la copia → `TODO.md`.
- **Exámenes de ejemplo:** guardar fuente y transcripción con el mismo stem en `examenes/<primer_parcial|segundo_parcial|recuperatorio|final|otra_instancia>/`. Si llega una imagen, convertirla completa a PDF; transcribir con `uba-filo-base/prompts/EXAMPLE_EXAM_PROMPT.md`, sin resolver consignas. El viewer los descubre automáticamente y el MD admite comentarios. No registrar exámenes históricos en `examenes/fechas.md`.
- **Super Guía:** `super_guia/README.md` se genera desde los 10 núcleos temáticos del programa vigente, con ≥10 preguntas por núcleo. Los exámenes reales calibran la forma; las respuestas solo pueden usar `bibliografia/`, `resumenes/`, `cursada/` y `tps/`, con links y citas verificadas. Editar preguntas y respuestas por separado en [`prompts/super_guia.json`](prompts/super_guia.json), subir `version` y regenerar ante cambios sustantivos. Cada pregunta admite respuesta oral; la transcripción y el criterio especial de evaluación se configuran en `oral` de [`prompts/study_questions.json`](prompts/study_questions.json), se usa la misma rúbrica y se persiste en PROGRESO como Nivel parcial (`answer_mode: oral`, `origin: super_guia`), sin guardar audio. No penalizar artefactos plausibles del reconocimiento ni oralidad normal cuando el sentido se recupere; mantener el rigor sobre conceptos, atribuciones, argumentos y omisiones. Primero ejecutar `viewer/super_guide.py --dry-run`. Checkpoint técnico: `.meta/super_guia.json`. Contrato: `uba-filo-base/docs/agent-contratos/super-guia.md`.
- **Fichas de clase (viewer HOME):** si la cátedra entrega fichas, `bibliografia/` con stem `ficha_de_clase_<slug>` (PDF + OCR MD) y `- Ficha de clase: …` en [`BIBLIOGRAFIA.md`](BIBLIOGRAFIA.md). El HOME las lista después de Exámenes solo si hay alguna.
- **EJERCICIOS (viewer):** sección opt-in. Allowlist: `EJERCICIOS_REPOS` en `uba-filo-base/viewer/static/app.js` (hoy: Lógica 12005). Esta materia **no** está en la lista: no crear `ejercicios/` ni agregar el atajo salvo pedido.

## Incorporaciones del Campus y Drive

- Seguir [prompts/CAMPUS_BIBLIOGRAFIA_PROMPT.md](prompts/CAMPUS_BIBLIOGRAFIA_PROMPT.md). Alcance: teóricos (sección 6 y sus materiales enlazados) y práctico de lunes, Zeller (sección 4). Recorrer todas las partes/unidades y resolver shortcuts de Drive.
- Por instrucción del estudiante del 08/09/2026, toda bibliografía del inventario de esas fuentes se considera obligatoria; respetar recortes y no inferir el parcial por el solo hecho de estar publicada. Clasificaciones antiguas «complementaria» no anulan esta indicación. No extender a materiales de otras comisiones.
- Comparar hashes y revisar visualmente versiones distintas: el PDF recortado de Searle no sustituye al original Campus completo. Preservar MD anotados; preferir nuevas copias canónicas sin sobrescribirlos. Cada PDF incorporado requiere MD, QA y referencias. Usar links PDF/MD normales: el viewer deriva iconos vectoriales, no insertar ai-sparkle.svg.
- Registrar auditoría y faltantes en administracion/auditorias y TODO. Base de comparación: [cotejo 08/09/2026](administracion/auditorias/2026-09-08-campus-bibliografia.md). No regenerar derivados incidentalmente.

## Prohibiciones

- No borrar PDFs de `bibliografia/` ni el programa sin pedido explícito.
- No borrar `.meta/` (anotaciones del viewer) sin pedido explícito.
- No mezclar apuntes de Lógica o Historia Antigua en este repo.
- No reintroducir layout histórico `cursada/teorico/material/UNIDAD N/`.
- No asumir que `programa_2025.pdf` es el programa vigente.
