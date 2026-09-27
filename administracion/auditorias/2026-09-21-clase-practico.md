# Incorporación — Fundamentos · Práctico · 21/09/2026

## Fuente

Fecha, materia y tipo indicados por el estudiante. Docente: Maximiliano Zeller, según la comisión registrada, sin pretender identificación vocal. Original conservado en `/Users/jcancela/Downloads/21-09/Facultad de Filosofía y Letras (UBA) 9.m4a`. Copia canónica idéntica: SHA-256 `02b6aee4750981946c2fa16f6c966011cfd79cdba38943839230ef81e80348d5`. AAC mono, 48 kHz; duración **6248,298667 s (1:44:08,299)**.

Una clase, un audio, un TXT completo y un apunte MD; notas breves e índices. **No se genera lecture**, por instrucción expresa. Los segmentos técnicos no se indexan como clases ni como desgrabados separados.

## Desgrabado y límites

Se inició `sk transcribe --raw-only` con Whisper small en CPU y se interrumpió antes de obtener salida para utilizar el fallback acelerado del contrato: MLX Whisper large-v3-turbo, español, sin arrastre de texto. Primera pasada: 1568 segmentos y unas 13.315 palabras. Se revisaron inicio, intervalos intermedios y cierre, cobertura temporal y repeticiones.

Se contrastó el audio en 21 fragmentos consecutivos de hasta cinco minutos con la CLI de la skill `transcribe` y `gpt-4o-transcribe`. Ese contraste produjo numerosas intrusiones multilingües y pérdidas de contenido; **se descartó**, sin alimentar el apunte.

Se retranscribieron recortes físicos de 0–600 s, 1890–1980 s y 6120 s–fin con MLX y alineación por palabras. Se incorporaron las recuperaciones de los dos últimos recortes: el isomorfismo de una misma persona a través del tiempo y el cierre sobre cognición corporalizada y evaluación. En la apertura, el segundo intento continuó siendo inseguro; no se utilizó para completar por conjetura los tramos marcados.

El TXT publicado incluye **10 marcas explícitas de pasajes no recuperados**, de aproximadamente **258 segundos** en total. Son incertidumbre del reconocimiento, no silencios comprobados. El resto conserva oralidad y posibles deformaciones del ASR; no se presenta como transcripción diplomática exacta. El audio está íntegro. No se inventa el contenido faltante a partir de la bibliografía.

Diagnósticos, contraste rechazado y recortes: `../tmp/fundamentos-septiembre/` desde la raíz del repo (fuera del índice de lectura). Enriquecimiento con `sk transcribe --enrich-only`, `SK_LLM_MODEL=gpt-5.4` y el prompt vigente de la materia. Comprobado que el marcador TRANSCRIPT se sustituye una sola vez y no quedan variables pendientes.

## Referencias

Hofstadter, *Gödel, Escher, Bach*, capítulo XII, «Mente y pensamiento», en el pack de prácticos. Las referencias a otros autores se limitan a su función en esta clase. Se actualizan `cursada/README.md` (Por fecha y Por tipo), `README.md`, `CRONOGRAMA.md` y las notas de la clase. No se alteran estados de lectura, calificaciones ni fechas de evaluación.

## Cierre de QA

Apunte final: **7554 palabras**, con las 13 secciones requeridas por el prompt. Se cotejaron el problema semántico, símbolos activos, isomorfismo, mapas, traducción y cierre con la transcripción; se retiró una expresión deformada por ASR y se restituyeron el contraste suma/tormenta y la mención final de cognición corporalizada. Metadato docente con procedencia explícita; bibliografía separada de ficha no identificada. Enlaces locales de índices, cronograma y ambos apuntes/notas verificados sin destinos faltantes. Audio único y TXT único por clase.
