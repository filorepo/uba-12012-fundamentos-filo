# Notas — práctico 2026-08-10

Clase: práctico · Comisión 1 (Zeller) · «¿Pueden pensar las máquinas?»  
Apunte desgrabado: [`2026-08-10_practico_pueden_pensar_las_maquinas.md`](2026-08-10_practico_pueden_pensar_las_maquinas.md) · [lecture](2026-08-10_practico_pueden_pensar_las_maquinas.mp4)  
Ficha de clase: TBD  

Estas notas **no** reemplazan el apunte: cruzan lecturas y desarrollan el contraste Turing ↔ Searle sobre inteligencia / comprensión.

---

## Material de la clase

### Turing (eje principal)

Hablamos principalmente de Turing y del texto de *El ojo de la mente*:

| Recurso | Link |
| --- | --- |
| PDF pack práctico | [`turing_los_aparatos_de_computacion_y_la_inteligencia_ojo_de_la_mente.pdf`](../../../bibliografia/practica/turing_los_aparatos_de_computacion_y_la_inteligencia_ojo_de_la_mente.pdf) |
| Traducción ES (md) | [`turing_maquinaria_computacional_e_inteligencia_es.md`](../../../bibliografia/practica/turing_maquinaria_computacional_e_inteligencia_es.md) |
| Resumen-tutor (artículo 1950) | [`resumenes/turing_maquinas/turing_maquinas.md`](../../../resumenes/turing_maquinas/turing_maquinas.md) |
| SEP (inglés) | [`turing_test_stanford_encyclopedia_english.pdf`](../../../bibliografia/practica/turing_test_stanford_encyclopedia_english.pdf) |
| SEP traducción ES (parte 1) | [`turing_test_stanford_encyclopedia_traduccion_parte1.pdf`](../../../bibliografia/practica/turing_test_stanford_encyclopedia_traduccion_parte1.pdf) |
| Resumen-tutor (SEP parte 1) | [`2026-08-11_sep_turing_test_parte1.md`](../../../resumenes/turing_test_stanford_encyclopedia_traduccion_parte1/2026-08-11_sep_turing_test_parte1.md) |

#### SEP (parte 1) en el marco de la clase

La entrada SEP (traducción) ordena el gesto de Turing: sustituir la pregunta vaga “¿pueden pensar las máquinas?” por el **juego de imitación** como prueba conversacional bajo restricciones (canal textual, juez humano). Eso fija el eje **conductual/epistémico** de la clase: no se exige una definición metafísica de “pensar”, sino un criterio público de atribución. El texto también separa la *validez del test como prueba* de la *predicción empírica* de Turing, y recorre objeciones clásicas (teológica, matemática/Gödel, conciencia, Lady Lovelace, etc.) mostrando que muchas atacan la deseabilidad, la metafísica o la biología humana más que el criterio mismo.

En el contraste con Searle, esa lectura es decisiva: si el test solo certifica **indistinguibilidad conductual**, Searle puede conceder que una máquina lo pase y negar, con la habitación china, que eso baste para **comprensión** (sintaxis ≠ semántica; IA fuerte). La SEP, al mapear objeciones tipo “conciencia” / “solo hace lo programado”, anticipa el terreno donde Searle desplaza el debate: de “¿pasa el juez?” a “¿hay contenidos intencionales o solo manipulación formal?”. Para el parcial, conviene leer el artículo 1950 + esta parte 1 de SEP como armado del criterio turingiano, y el capítulo de Searle como límite conceptual de ese criterio cuando se lo eleva a ontología de la mente.

### Searle (mencionado / puente a clase 2)

También mencionamos Searle, «Mentes y cerebros sin programas» (crítica al funcionalismo / IA fuerte; habitación china):

| Recurso | Link |
| --- | --- |
| PDF (extracto Rabossi 1995) | [`searle_mentes_y_cerebros_sin_programas.pdf`](../../../bibliografia/practica/searle_mentes_y_cerebros_sin_programas.pdf) |
| Resumen-tutor | [`2026-08-11_mentes_cerebros_sin_programas.md`](../../../resumenes/searle_mentes_y_cerebros_sin_programas/2026-08-11_mentes_cerebros_sin_programas.md) |
| Anclas PDF N | [`anclas.md`](../../../resumenes/searle_mentes_y_cerebros_sin_programas/anclas.md) |

Cronograma: clase 2 — crítica de Searle al funcionalismo ([`CRONOGRAMA.md`](../../../CRONOGRAMA.md)).

---

## Mapa visual: Turing vs Searle

![Contraste Turing (juego de imitación) vs Searle (sintaxis ≠ semántica)](assets/turing_vs_searle.png)

*Figura 1.* Turing propone un **criterio conductual** (juego de imitación). Searle acepta que una máquina pueda *pasar* ese criterio y niega que eso baste para atribuir **comprensión** / estados mentales con contenido.

---

## Cómo Searle responde críticamente a Turing (sobre inteligencia)

### 1. Qué concede y qué discute

Searle **no** necesita negar el logro técnico ni la utilidad predictiva de los programas que “pasan” pruebas tipo Turing. Su blanco es más preciso:

> La tesis de la **IA fuerte**: un computador adecuadamente programado, con los inputs y outputs correctos, **tiene literalmente** una mente / comprensión — en el mismo sentido en que nosotros la tenemos.

Esa tesis se apoya, históricamente, en una lectura ambiciosa del movimiento turingiano: si la pregunta “¿pueden pensar las máquinas?” se sustituye por un criterio de **indistinguibilidad conductual**, entonces —parece sugerirse— lo que queda por demostrar es empírico-ingenieril. Searle corta esa inferencia: el criterio conductual puede ser **necesario** para atribuir inteligencia en la práctica cotidiana, pero **no es suficiente** para la atribución de comprensión semántica genuina.

En términos filosóficos:

| Movimiento de Turing (1950) | Respuesta de Searle |
| --- | --- |
| Sustituye “¿piensan?” por un test operacional (juego de imitación) | Acepta el valor del test como *evidencia conductual*, no como *definición* de comprensión |
| Privilegia el desempeño externo observable | Privilegia el punto de vista **interno** del sistema (¿hay semántica o solo sintaxis?) |
| Evita definiciones metafísicas de “pensar” | Mantiene una distinción conceptual: **sintaxis ≠ semántica**; la semántica no se reduce a reglas formales |

### 2. El experimento de la habitación china (núcleo)

![Habitación china: reglas sintácticas, símbolos in/out, sin comprensión](assets/habitacion_china.png)

*Figura 2.* El ocupante implementa un programa (libro de reglas) que produce salidas en chino correctas desde fuera. Desde dentro, no hay comprensión del chino: solo manipulación formal de símbolos.

Esquema del argumento (forma informal):

1. Un programa es una especificación **sintáctica** (reglas sobre formas de símbolos, sin referencia intrínseca a significados).
2. La comprensión de un lenguaje (y, más en general, la intencionalidad / semántica mental) requiere **contenidos** — no solo correlación input–output.
3. Es posible implementar el programa de “comprensión del chino” de modo que el comportamiento externo sea indistinguible del de un hablante (condición tipo Turing) **sin** que el implementador comprenda chino.
4. Por tanto: satisfacer el criterio conductual **no implica** comprensión. Luego la IA fuerte es falsa.

La fuerza del contraejemplo no es “psicológica” (“a mí me parece que no entiendo”), sino **conceptual**: muestra que la identificación *mente = programa correctamente ejecutado* confunde dos niveles de descripción.

### 3. Contra qué tesis de “inteligencia” apunta

Turing desplaza la inteligencia hacia un **criterio público de atribución** (¿podría un juez competente distinguir máquina de humano?). Searle responde que esa estrategia, si se eleva a tesis ontológica sobre la mente, comete un error de categoría:

- **Simular** la evidencia de comprensión ≠ **instanciar** comprensión.
- Un sistema puede ser *inteligente* en el sentido débil de la IA (herramienta útil, predictor, solucionador de tareas) sin ser un sujeto de estados intencionales.
- El test de Turing es, en el mejor de los casos, un **indicio epistémico** para terceros; no una definición de lo que *es* tener una mente.

De ahí la distinción IA fuerte / IA débil que Searle vuelve operativa en el debate: la IA débil usa computadoras como herramientas para estudiar la mente; la fuerte identifica mente y programa.

### 4. Objeciones típicas y por qué no “salvan” a Turing-como-IA-fuerte

| Réplica | Idea | Respuesta searleana (resumida) |
| --- | --- | --- |
| *Systems reply* | “La persona no entiende, pero el sistema entero sí” | Internalizá las reglas: seguís sin semántica; agrupar cajas no crea significado |
| *Robot reply* | Añadir sensores/cuerpo da anclaje semántico | El anclaje causal puede importar, pero entonces ya no basta el **programa solo**; se concede algo más que sintaxis |
| *Brain simulation* | Simular neuronas produciría mente | Si se reproducen los **poderes causales** del cerebro, tal vez; pero eso abandona la IA fuerte *qua* tesis de que el programa basta |

En todos los casos, o bien se reintroduce magia semántica sin explicación, o bien se concede lo que Searle quiere: la sintaxis formal, por sí sola, no alcanza.

### 5. Tesis positiva (para no dejar solo la negativa)

Searle no se queda en la demolición del criterio turingiano elevado a ontología. Propone (en el mismo capítulo) una alternativa **biológica**:

- Los cerebros **causan** mentes (procesos neurofisiológicos suficientes para fenómenos mentales).
- Los estados mentales son propiedades de **nivel alto** realizadas en el cerebro (analogía micro/macro: solidez / estructura molecular).
- Por tanto: cualquier artefacto con mente necesitaría poderes causales **equivalentes** (al menos) a los del cerebro — no meramente un programa.

Eso reubica el debate post-Turing: de “¿pasa el test?” a “¿qué tipo de realización causal sostiene la semántica?”.

### 6. Para el parcial (puente)

- No caricaturizar: Searle **no** dice “las máquinas nunca pensarán”. Dice: **el programa por sí solo no es mente**.
- Relacionar con la clase: Turing ofrece el marco del juego de imitación; Searle muestra el límite conceptual de leer ese marco como definición de inteligencia-con-comprensión.
- Lectura siguiente en cronograma: respuestas a Searle (p. ej. Dennett) — conviene tener clara la cadena axiomas → conclusiones del capítulo de Searle ([resumen](../../../resumenes/searle_mentes_y_cerebros_sin_programas/2026-08-11_mentes_cerebros_sin_programas.md)).

---

## Referencias rápidas en el repo

- Bibliografía del programa: [`BIBLIOGRAFIA.md`](../../../BIBLIOGRAFIA.md)
- Índice de clases: [`cursada/README.md`](../../README.md)
