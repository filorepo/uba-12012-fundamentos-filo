# Lecture de clase — Fundamentos de Filosofía

Usar con `sk lecture <apunte.md> --target-minutes 35 --prompt prompts/LECTURE_PROMPT.md`.

Construir la lecture a partir del apunte final revisado. La narración es una clase de repaso autónoma, no una lectura de sus encabezados. Preservar las distinciones, los argumentos, las objeciones y los ejemplos relevantes sin añadir doctrina externa ni convertir una hipótesis discutida en conclusión establecida.

Apuntar a **4.300–4.800 palabras de voiceover total**, distribuidas en secciones claras. Comprobar la suma antes de responder: evitar que repeticiones de introducciones, transiciones y recapitulaciones excedan ese rango. La duración objetivo es aproximadamente 35 minutos; la duración real debe medirse después de sintetizar la voz.

Planificar **60 escenas**, con un presupuesto de **72–80 palabras por escena**, incluidas apertura y cierre. No agregar escenas extra para repetir el resumen ni alargar cada escena a 100–150 palabras: respetar el presupuesto global antes de entregar.

El presupuesto se cuenta sobre `voiceover`, sin títulos ni texto visual: **60 escenas de 75 palabras dan 4.500 palabras**. Una apertura breve no justifica que todas las escenas queden en 50–65 palabras. Antes de entregar, revisar cada escena y completar las que queden cortas con una distinción, explicación o ejemplo ya presente en el apunte, sin relleno ni información externa. Comprobar además el total: el validador rechaza narraciones de menos de 4.200 palabras para 35 minutos.

Explicar términos técnicos al introducirlos y distinguir explícitamente la posición de un autor de la respuesta que recibe. Ante una incertidumbre marcada en el apunte, conservar la cautela; no inventar nombres o ejemplos para resolverla. Las visuales complementan la voz con relaciones o contrastes claros y poco texto. Conservar el contrato JSON y los tipos visuales del prompt base de `sk`.

Cada video final debe acompañarse de subtítulos WebVTT obtenidos del audio renderizado y pasar los controles técnicos y lingüísticos del contrato compartido de apuntes.
