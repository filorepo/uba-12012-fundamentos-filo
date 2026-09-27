# Incorporación de clase — Fundamentos · Teórico · 23/09/2026

## Fuente y unión

Materia, tipo y fecha indicados expresamente por el estudiante. Las cuatro partes pertenecen a **una única clase** y se concatenaron en el orden numérico, sin recomprimir. Originales conservados en `/Users/jcancela/Downloads/23-09/`.

| Orden | Archivo | Duración | SHA-256 |
| --- | --- | ---: | --- |
| 1 | `parte1.m4a` | 3642.048 s | `f1e6daf9a62c86483b794f8d86a0c2585afec261138a08e3ea720dbfba7b31f3` |
| 2 | `parte2.m4a` | 1311.296 s | `c802b5b4d632d423aceb14b2a197740cabc7b6fa247d7003133cfd23fd892465` |
| 3 | `parte3.m4a` | 1847.552 s | `ec827f52a67da408cf5b4416b7d6cb8bc6983c0ad7ae72210509920a6ca3fea0` |
| 4 | `parte4.m4a` | 4324.651 s | `1c7ce386b3c232fc5da2ccede1f0ea186ee69057e1e4ae4ee9837b7a8fc23eed` |

Audio canónico: `teorico_clase_completa.m4a`, duración **11125,546667 s (3:05:25,547)**. Coincide con la suma de las partes al redondeo del contenedor. SHA-256: `440eedf30d376a05344ce899c0e2030aa7932caf3c8a064a9ed609fa8abde015`. AAC mono, 48 kHz en las cuatro partes.

## Procesamiento y control

El audio unido se transcribió con MLX Whisper large-v3-turbo, español, sin arrastre de texto entre ventanas. La pasada completa contiene **3124 segmentos** y **27508 palabras**; el último segmento termina a los 11125,14 s, junto al final del audio. Se revisaron la apertura, muestras intermedias, los tres cortes en 3642,048 / 4953,344 / 6800,896 s y el cierre. No se detectaron huecos mayores a 30 s.

Se identificaron dos fallos de reconocimiento. En torno a 604–608 s, el audio registra una autocorrección entre el nombre de dos obras de Kant; el texto conserva la secuencia y el apunte usa *Crítica de la razón pura*, confirmada por lo que sigue. En 1587,52–1617,52 s, el reconocimiento repite artificialmente «muy»; una retranscripción de un recorte físico con alineación por palabras repitió el fallo. Ese tramo permanece **marcado como no recuperado**, sin inventar su contenido. También se verificó el recorte de Kant. Se corrigieron solo deformaciones inequívocas de nombres del contexto (por ejemplo, *Fenomenología del espíritu* y Kojève). El audio original conserva íntegro el tramo incierto.

El TXT es único y completo en secuencia. Los archivos técnicos JSON/SRT/VTT de diagnóstico y los recortes de QA permanecen fuera de CURSADA en `tmp/fundamentos-23-09/`; no se publican como clases o subtítulos de una lecture. Enriquecimiento con `sk transcribe --enrich-only`, prompt local y `SK_LLM_MODEL=gpt-5.4`. Se comprobó que TRANSCRIPT aparece una sola vez en el prompt renderizado y que no quedan variables sin sustituir.

## Artefactos y referencias

Un solo audio, un solo TXT y un solo apunte MD para la clase completa. No generar lecture por indicación del estudiante.

## QA final y referencias

Apunte final: **7868 palabras**, con todas las secciones del prompt. Se verificó la secuencia conceptual, la distinción entre contenido dictado y tema anunciado, la procedencia de la docente y la bibliografía local. El ejemplo de amo y siervo **no se presenta como desarrollado**. Se corrigió una referencia secundaria no respaldada por el desgrabado.

Actualizados `README.md`, `cursada/README.md` en Por fecha y Por tipo, `CRONOGRAMA.md` y `notas.md`. Se comprobaron enlaces locales y la existencia de exactamente un audio, un TXT y un apunte MD en esta clase, sin MP4 ni VTT.
