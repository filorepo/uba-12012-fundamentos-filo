# Incorporación de clase — Teórico · 09/09/2026

## Fuente y unión

Materia, modalidad y fecha confirmadas por el estudiante: Fundamentos de Filosofía, teórico del miércoles 09/09/2026. Las dos partes de `/Users/jcancela/Downloads/9-9-26/` pertenecen a una única clase y se conservan sin modificar.

| Orden | Archivo recibido | Duración | SHA-256 |
| --- | --- | --- | --- |
| 1 | `parte1.m4a` | 5609,216 s — 1:33:29,216 | `65246cd4319b1f790d2778a0dac67249446619b1cd337b87376c745e019bef16` |
| 2 | `parte2.m4a` | 5814,208 s — 1:36:54,208 | `4c1860191f74968d238a43c26b30eeb6ed2c0f152fd4d924811b8eea1c2a53a0` |

Ambas son AAC mono, 48 kHz. Unión mediante concat de FFmpeg con copia del stream, sin recomprimir. Duración resultante comprobada con ffprobe: **11423,424 s — 3:10:23,424**, igual a la suma. Decodificación completa mediante FFmpeg, sin errores. SHA-256 del audio unido: `ca439f5b3ace1237a1a3ae809ce52c4265424d296224393e26b7a42cfa2d6b3e`.

## Estado de procesamiento

La primera pasada con `sk transcribe --raw-only` (Whisper small) terminó, pero no superó el control de calidad: 26.223 palabras, términos técnicos deformados (p. ej., «candidato de sí» en lugar de «cuidado de sí») y un tramo con once repeticiones consecutivas de «20». Se conserva como diagnóstico en `uba-filo-base/__data/2026-09-09_teorico_foucault_deleuze_subjetividad_y_control/qa/whisper_small.txt`, fuera de los materiales finales de lectura.

Fallback completado con `mlx_whisper.cli`, modelo `mlx-community/whisper-large-v3-turbo`, idioma español y `--condition-on-previous-text False`; una única entrada y nombres de salida explícitos. Resultado: 27.303 palabras antes de ajustes, 2.810 segmentos, desde 0 hasta 11421,04 s; no hay huecos entre segmentos superiores a 30 s. Se cotejaron inicio, tramos intermedios (1600/3600/7200/9000 s), empalme y final. «Cuidado de sí», Foucault y Deleuze se recuperan considerablemente mejor.

El único tramo con compresión anómala (>2,8) se encuentra junto a la pausa anunciada por la docente. Se retranscribió el recorte 5535–5685 s con alineación por palabras y control de alucinaciones; las pasadas discrepan en el ruido y repiten cifras/frases. En el desgrabado final, **01:32:58–01:33:29** queda marcado como pausa/conversación de fondo no inteligible, sin asumir que fuese silencio ni inventar su contenido. La segunda grabación continúa inmediatamente después. Una diseñadora mencionada al retomar queda con nombre no identificado: no se convierte una deformación del ASR en atribución bibliográfica.

Se revisó también el recorte final 11270–11423,424 s, recuperando una explicación que la primera pasada acelerada había abreviado y el cierre de la unidad 1. Ajustes puntuales de alta confianza: «sistema de créditos» en su propio contexto; Schwarzböck, cuya lectura se anuncia; «topo» en la metáfora final de Deleuze. Los recortes y salidas de diagnóstico se conservan en `__data/.../qa/`, no se publican como partes de la clase. Nota técnica: esta versión de la CLI no aplicó el recorte solicitado con `--clip-timestamps`; se detuvo esa pasada y se usaron recortes físicos de FFmpeg, sin alterar el audio canónico.

Publicado un único [desgrabado completo TXT](../../cursada/teorico/2026-09-09/teorico_foucault_deleuze_subjetividad_y_control.txt), 27.343 palabras tras el control, sin repeticiones consecutivas de cuatro o más líneas no vacías. El manifiesto de concatenación también se guarda entre los intermedios: la carpeta de clase contiene un solo TXT de lectura.

Primera salida de enriquecimiento con el modelo predeterminado: 3.929 palabras, desarrollo esquemático en bullets y algunos errores de terminología. Rechazada por incumplir el contrato de apunte extenso; conservada en `qa/apunte_mini_rechazado.md`. Se repitió con **`SK_LLM_MODEL=gpt-5.4 sk transcribe --enrich-only`**, el mismo desgrabado y el mismo prompt de la materia. El override se limitó a esa invocación: no cambió la configuración global.

Apunte final revisado: **9.326 palabras**, desarrollo conceptual en 21 apartados, autores, relaciones, ejemplos, bibliografía enlazada y preguntas de repaso. Se corrigió «gnoseológica» y se recuperó desde el desgrabado el cierre sobre mutación del capitalismo, deuda y ejemplos de control; no se añadió doctrina externa. Se deja sin inventar el nombre de una diseñadora y el rango de tres páginas de Schwarzböck anunciado para Campus. Se actualizaron notas, índice por fecha/tipo, README y cronograma, distinguiendo el contenido dictado del previsto. Comprobados 69 enlaces locales de los materiales y auditorías nuevos, sin destinos faltantes; carpeta de clase con un solo TXT publicado.

## Lecture

Generación con `sk lecture`, modelo director `gpt-5.4`, objetivo 35 minutos y prompt local. El primer storyboard (3.843 palabras de voz) fue rechazado por el validador antes del TTS. Se explicitó en el prompt el conteo exclusivo de `voiceover` y el mínimo por escena, sin bajar el umbral de calidad. La segunda pasada pasó el control: **60 escenas, 4.583 palabras de narración**, guion completo revisado contra el apunte. Voz sintética `cedar` mediante `gpt-4o-mini-tts`, instrucciones de narración del proyecto y pausa de 1,5 s entre escenas. Los intermedios de la lecture se guardan en `uba-filo-base/__data/teorico_foucault_deleuze_subjetividad_y_control/`, separados de los diagnósticos de desgrabación con prefijo de fecha. Render y QA del MP4/VTT final completados.

El contenido efectivo corresponde al cierre de la unidad 1: práctica/técnica/tecnología, producción de subjetividad, tecnologías del yo en Foucault y sociedades de control en Deleuze. El audio canónico se denomina `teorico_foucault_deleuze_subjetividad_y_control.m4a`.

Docente: **Guadalupe Lucero**, acorde al horario documentado y a una intervención de la grabación que la llama por su nombre. La bibliografía suministrada al enriquecimiento se limita a obras tratadas o mencionadas en la grabación. Se refuerza por pedido del estudiante en AGENTS/README y el contrato compartido que una clase en partes produce **un solo TXT y un solo MD**, no uno por archivo recibido.

El tema previsto en el cronograma no se toma como prueba de lo efectivamente dictado. Los títulos y las notas finales deben establecerse a partir de la grabación. No se generan clases separadas por cada parte ni se inventa contenido en el punto de corte (1:33:29,216).

## Control del video y subtítulos

MP4 final: **2090,004 s (34:50), 49.744.251 bytes, H.264 1920×1080 + AAC**. El flujo normalizó conjuntamente imagen y sonido desde los 2137,788 s de narración original; no se modificaron los audios de clase. Se verificaron las 60 escenas y su continuidad en `timings.json`, la decodificación completa del MP4 sin errores y fotogramas del inicio, medio y cierre sin texto recortado. Capturas de QA guardadas fuera de CURSADA.

Para el sidecar se reemplazó la pasada automática Whisper small/CPU por MLX large-v3-turbo sobre el **MP4 final**, reutilizando el motor que había mejorado la calidad de esta grabación. Se interrumpió únicamente el proceso de subtitulado iniciado por esta tarea, después de concluir y verificar el video. No se rehízo el TTS ni se generaron tiempos a partir del apunte. La primera pasada alineada mostró errores de términos y pequeñas omisiones; se repitió sin descarte por umbral de silencio y con vocabulario técnico como pista, alineación por palabras y máximo dos líneas de 64 caracteres. El VTT definitivo quedó congelado antes del control lingüístico; los diagnósticos anteriores no se publican.

## Resultado del control final

Control final completado con el prompt compartido de QA como criterio editorial: **27 correcciones de alta confianza** (Descartes, Schwarzböck, Alcibíades, adjetivos foucaultiano/deleuziano/derridiano, cogito, dividuos y errores de segmentación/concordancia). Propuestas con justificación en `qa/lecture_subtitles_corrections.json`; copia temporal congelada en `qa/lecture_before_linguistic_qa.vtt`. No se resumió ni reformuló la narración.

**239 cues**, máximo **dos líneas** por cue (máximo 65 caracteres de línea tras las correcciones); UTF-8 y cabecera WEBVTT, inicios menores que finales, orden temporal y settings `position:50% size:90% align:center` verificados por `sk.lecture_subtitles.validate_lecture_subtitles`. Último cue: **34:42.080 → 34:49.540**, dentro de los 34:50.004 del video. Líneas temporales idénticas antes/después: SHA-256 `a39217224ce22f0cb8dcdaf62ed1199850ae6311c34b22afcef2cc52187e0cd6`. Un único MP4 con un único VTT homónimo; links agregados a las dos tablas de CURSADA, README, cronograma y notas. CURSADA verificada en Chrome: una sola clase el 09/09, audio y desgrabado únicos.

## Contratos aplicables

- [Apuntes de clase y control de grabaciones/subtítulos](../../../uba-filo-base/docs/agent-contratos/apuntes-clase.md).
- [Prompt del apunte](../../prompts/TRANSCRIPT_PROMPT.md).
- [Prompt de lecture](../../prompts/LECTURE_PROMPT.md).
- [QA lingüístico de subtítulos](../../../uba-filo-base/prompts/LECTURE_SUBTITLES_QA_PROMPT.md).
