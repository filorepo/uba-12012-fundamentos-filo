# Incorporación de clase — Fundamentos · Teórico · 17/09/2026

## Corrección de fecha — 22/09/2026

El estudiante identificó estos mismos audios como teórica del **16/09/2026**. Se verificó identidad SHA-256 del audio unido (`d39d2d879be56ead40ca40cebb558ece56025655e3be734b6950af24411e23b1`). Los artefactos se trasladaron a `cursada/teorico/2026-09-16/` y se actualizaron índices, cronograma y metadatos. Se conservan apunte, TXT, audio, MP4 y VTT existentes; no se generó una nueva lecture. Fuentes actuales: `/Users/jcancela/Downloads/16-09/parte1.m4a` y `parte2.m4a`. El registro que sigue documenta la incorporación histórica con la fecha anterior.

## Fuente y fecha

Materia, tipo y fecha indicados expresamente por el estudiante: **Fundamentos de Filosofía, teórico del 17/09/2026**. Se conserva esa fecha aunque el cronograma habitual sitúe los teóricos los miércoles; no se reasigna al 16/09 por inferencia.

Originales conservados en `/Users/jcancela/Downloads/17-09/`.

| Orden | Archivo | Duración | SHA-256 |
| --- | --- | --- | --- |
| 1 | `parte1.m4a` | 5814,506667 s (1:36:54,507) | `936a17dfccf5ad5f678f3dbf95753c1cacafa2e0809c6ecc6408c7468aecda5a` |
| 2 | `parte2.m4a` | 5474,624 s (1:31:14,624) | `42d030546e77d9b26a0890fb44f21983ea77bf43dba90235cf881b76c0b8fee0` |

Ambos originales: AAC mono, 48 kHz. Concatenación en ese orden, sin recomprimir, con FFmpeg. Audio unido: **11289,130667 s (3:08:09,131)**, exactamente la suma de ambas partes a la precisión informada por ffprobe. Decodificación completa sin errores. SHA-256 del audio unido: `d39d2d879be56ead40ca40cebb558ece56025655e3be734b6950af24411e23b1`.

## Procesamiento

La invocación inicial de `sk transcribe --raw-only` inicia Whisper small en CPU. Se detuvo antes de producir un desgrabado y se utilizó el fallback acelerado documentado: `mlx_whisper.cli`, `mlx-community/whisper-large-v3-turbo`, español y `--condition-on-previous-text False`, sobre el único audio unido. Este motor ya había mejorado los resultados de la clase del 09/09. Diagnósticos, alineación y manifiesto de unión en `uba-filo-base/__data/2026-09-17_fundamentos_teorico/qa/`, fuera de los recursos de lectura.

## Control del desgrabado

Primera pasada acelerada: 27.112 palabras, 2.647 segmentos. Se revisaron apertura, muestras a 1800/3600/7200/9000/10800 s, unión y final. Se detectaron dos bucles en 928–959 s y 9505–9535 s, alucinaciones sobre música inicial y en el ruido posterior al cierre. Se retranscribieron seis recortes físicos con MLX y alineación por palabras; los dos bucles se reemplazaron con el contenido recuperado de esos recortes, no con resúmenes.

Un contraste adicional con la CLI de la skill `transcribe` (`gpt-4o-transcribe`) sobre apertura, unión y cierre produjo texto fragmentado e intrusiones del vocabulario de contexto: se **rechazó** esa salida, conservándola únicamente en `qa/contraste/`. No alimenta el apunte. Las zonas de música, pausa y conversación final no recuperadas con fiabilidad quedan marcadas explícitamente en el TXT, sin fingir que se transcribieron ni recortar el audio. Se corrigieron los nombres de las Variaciones Goldberg y Glenn Gould, y se retiró una repetición artificial de la presentación de sus grabaciones. Los diagnósticos mantienen los originales del ASR.

El recurso de lectura es un solo `teorico_banquete_deseo_y_comunidad.txt`, junto al audio homónimo. El enriquecimiento usa `sk transcribe --enrich-only`, el prompt local y un override de modelo `SK_LLM_MODEL=gpt-5.4` exclusivo de esa invocación. Se verificó que el prompt inserta la transcripción una sola vez y no deja variables sin sustituir. Docente consignada según la comisión registrada, sin fingir identificación vocal.

## Apunte y referencias

Desgrabado publicado: **26.936 palabras**. Apunte de aproximadamente **10.100 palabras**, con **34 apartados de desarrollo**, objetivos, mapa conceptual, autores y figuras, ejemplos, relaciones, preguntas de repaso, síntesis y glosario. Se revisaron la apertura musical, la interpretación formal del diálogo, el giro del genitivo al deseo, la mediación de Eros y el efecto de Sócrates sobre Alcibíades. Se corrigió la intrusión «Pedro (Fedro)» a «Fedro» y se explicitó la procedencia del dato de docente.

Bibliografía enlazada al apunte y a las notas: *Banquete* en la copia local Gredos, advirtiendo la diferencia de edición respecto del programa, y la selección de Hegel como **próxima lectura**, no como contenido dictado. El estudio de Soares y la mención de Barthes se registran como referencias de la clase, sin inventar nuevos archivos o enlaces.

Actualizados `cursada/README.md` en Por fecha/Por tipo, `README.md`, `CRONOGRAMA.md` y `notas.md`. No se sustituyó la fila prevista del 16/09 por una fecha inferida: se agregó una nota de clase efectiva del 17/09. Los contratos y prompts existentes ya prescriben la unión de partes y el recurso único; no fue necesario alterarlos para repetir ese flujo.

## Lecture

Generación con `sk lecture`, director `gpt-5.4`, objetivo 35 minutos y `prompts/LECTURE_PROMPT.md`, a partir del apunte revisado. Intermedios en `uba-filo-base/__data/teorico_banquete_deseo_y_comunidad/`. Guion de 5.410 palabras y 68 escenas; voz sintética `cedar`, `gpt-4o-mini-tts`.

La síntesis se interrumpió por una desconexión después de 66 escenas. Se reutilizaron los audios válidos y se completaron solamente las dos restantes. El render animado de Remotion falló por timeout y un segundo intento resultó excesivamente lento. Se conservaron las mismas composiciones como **68 láminas estáticas**, inspeccionadas visualmente, ensambladas con FFmpeg a los tiempos de cada escena. No se presenta este resultado como video animado ni como grabación presencial. Se mantuvo íntegra la narración; ajuste de velocidad 1,185663 para obtener **34:50**, dentro del límite de normalización del generador.

MP4 final: H.264, 1920 × 1080, audio AAC, duración **2090,000 s**, tamaño **28.379.857 bytes**. Decodificación completa sin errores; también se inspeccionó un fotograma del archivo codificado. No se publican los renders parciales.

Subtítulos generados desde el **MP4 final** con MLX Whisper large-v3-turbo, alineación por palabras, máximo dos líneas. Normalizados con `position:50% size:90% align:center`. Revisión lingüística con el prompt compartido y el guion: 30 propuestas revisadas y aplicadas; tres se adaptaron a los límites reales de los cues, sin cambiar tiempos. Incluyen Gould, Diótima, Erixímaco, Marsias, logos y la corrección final «habitarla». Se comprobó igualdad exacta de todas las líneas temporales antes/después de la edición.

Gate final: **270 cues**, máximo **2 líneas**, orden y duración válidos; último cue termina en **34:49,640**, dentro del video. SHA-256 VTT: `550d0ae17c15cc9bf027f2ba53650ba435bd9b0ad650413f329d1273cfd30ddf`.

Lecture y VTT homónimos enlazados desde ambos índices de cursada, README, cronograma y notas. Verificada en el viewer la fila única del 17/09/26 y su entrada de calendario. El audio original unido, TXT, apunte y lecture son recursos diferentes de la misma clase, no clases separadas.
