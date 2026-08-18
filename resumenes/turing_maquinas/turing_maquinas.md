# Turing — *Computing Machinery and Intelligence* (1950)

Fuente: [PDF pack práctico](../../bibliografia/practica/turing_los_aparatos_de_computacion_y_la_inteligencia_ojo_de_la_mente.pdf) · [trad. ES (md)](../../bibliografia/practica/turing_maquinaria_computacional_e_inteligencia_es.md) · <a class="ocr-md" href="../../bibliografia/practica/externos/a_m_turing/computing_machinery_and_intelligence.md"><img src="../../assets/ai-sparkle.svg" alt="" width="14" height="14"> MD</a> (EN).  
Cursada: [README](../../README.md) · [Bibliografía](../../BIBLIOGRAFIA.md) · [apunte práctico 10/08](../../cursada/practico/2026-08-10/practico_pueden_pensar_las_maquinas.md).

---

# 1. ¿Cuál es realmente el problema de Turing?

El artículo comienza con:

> “I propose to consider the question, ‘Can machines think?’”

Pero inmediatamente Turing **desconfía de esa pregunta**.

¿Por qué?

Porque contiene dos términos problemáticos:

* **máquina**
* **pensar**

Una estrategia filosófica tradicional sería definir primero ambos términos:

> ¿qué es exactamente una máquina?
> ¿qué significa exactamente pensar?

Y después preguntar si alguna cosa que pertenece a la categoría “máquina” satisface la propiedad “pensar”.

Turing rechaza esa estrategia.

Dice, aproximadamente: si determinamos qué significan las palabras simplemente observando cómo las utiliza la gente común, entonces decidir si “las máquinas piensan” terminaría pareciéndose a una encuesta de opinión. Y eso sería absurdo. Por eso propone **sustituir la pregunta original por otra más precisa**. 

Esta maniobra es filosóficamente fundamental.

Turing no dice:

> “Voy a demostrar qué es el pensamiento.”

Dice:

> **No necesitamos resolver primero qué es metafísicamente el pensamiento para investigar científicamente la inteligencia artificial.**

Este movimiento atraviesa todo el artículo.

---

# 2. La gran sustitución

La estructura es:

> **¿Pueden pensar las máquinas?**

↓

Turing considera que esta pregunta es demasiado vaga.

Entonces propone:

> **¿Puede una máquina desempeñarse adecuadamente en el juego de imitación?**

Este cambio es muchísimo más profundo de lo que parece.

La primera pregunta exige conocer la **esencia del pensamiento**.

La segunda permite establecer un **criterio observable**.

En términos filosóficos podríamos decir:

**pregunta ontológica**

> ¿la máquina realmente piensa?

se transforma en una pregunta aproximadamente **operacional/epistémica**:

> ¿qué razones tendríamos para atribuirle inteligencia?

Pero atención: esto **no significa necesariamente que Turing esté afirmando que “pensar = comportarse como humano”**.

Esa interpretación conductista fuerte es demasiado simple.

Lo que Turing sostiene es algo más prudente:

> podemos investigar la cuestión de la inteligencia sin resolver previamente el problema metafísico de qué constituye internamente el pensamiento.

---

# 3. El juego de imitación original

Acá aparece una cuestión que frecuentemente se explica mal.

El juego original de Turing **no comienza con una computadora**.

Hay tres participantes:

* A: un hombre
* B: una mujer
* C: un interrogador

El interrogador está separado físicamente de A y B.

No puede:

* verlos,
* tocarlos,
* escuchar sus voces.

La comunicación es escrita.

El interrogador debe determinar:

> ¿cuál es el hombre y cuál es la mujer?

Pero A intenta **engañar** al interrogador, mientras que B intenta ayudarlo a descubrir la respuesta correcta. 

Entonces Turing hace la modificación decisiva:

> **¿Qué ocurriría si una máquina ocupara el lugar de A?**

Es decir:

> **A = máquina**

> **B = humano**

> **C = interrogador**

Ahora la cuestión pasa a ser:

> ¿el interrogador se equivocaría con una frecuencia comparable?

Eso sustituye operativamente:

> **“¿piensa la máquina?”**

por

> **“¿puede participar convincentemente en este intercambio intelectual?”**

---

# 4. ¿Por qué eliminar el cuerpo?

Esto es muy importante filosóficamente.

¿Por qué Turing impide que el interrogador vea la máquina?

Porque quiere separar:

> **capacidad intelectual**

de

> **constitución corporal**

Una máquina podría no:

* tener piel humana,
* correr,
* tener cabello,
* poseer una voz humana,
* tener aspecto humano.

Pero nada de eso parece relevante para determinar si **razona inteligentemente**.

Turing dice explícitamente que no queremos castigar a una máquina porque no pueda competir en un concurso de belleza, del mismo modo que no juzgamos intelectualmente a una persona porque pierda una carrera contra un avión. 

Por eso el diálogo escrito funciona como una especie de **filtro epistemológico**.

El evaluador solamente recibe:

> **conducta lingüística e intelectual**

y no información acerca del sustrato físico que la produce.

Esto anticipa un problema central de la filosofía de la mente contemporánea:

> ¿importa el material del que está constituido un sistema para que tenga una mente?

---

# 5. No se trata simplemente de responder preguntas correctamente

Otra confusión frecuente.

Una computadora que respondiera perfectamente todas las preguntas matemáticas podría, paradójicamente, resultar **demasiado mecánica**.

Turing imagina preguntas como:

* escribir poesía,
* realizar cálculos,
* jugar ajedrez,
* discutir cuestiones generales.

Incluso presenta una suma en la que la máquina espera deliberadamente antes de responder. 

Lo que se evalúa no es simplemente:

> **cantidad de respuestas correctas**

sino algo muchísimo más amplio:

> **competencia intelectual general**

Esto incluye:

* comprensión contextual,
* conversación,
* memoria,
* inferencia,
* sentido común,
* adaptación,
* errores,
* interpretación,
* posiblemente humor,
* explicación.

Por eso el juego está mucho más cerca de una evaluación de **inteligencia general** que de un examen de cálculo.

---

# 6. ¿Qué clase de máquinas permite Turing?

Después aparece una cuestión técnica.

“Máquina” podría significar cualquier cantidad de cosas.

Turing termina concentrándose en las **computadoras digitales de estados discretos**.

Una computadora digital puede entenderse conceptualmente como formada por tres grandes elementos:

> **almacenamiento + unidad ejecutiva + control**

Hoy diríamos aproximadamente:

* memoria,
* procesamiento,
* control/programa.

Pero lo filosóficamente importante aparece después.

---

# 7. La computadora universal

Turing introduce una idea proveniente de su trabajo anterior sobre computabilidad.

Una computadora digital suficientemente potente puede **simular cualquier otra máquina de estados discretos**, siempre que disponga de:

* suficiente memoria,
* suficiente tiempo/velocidad,
* el programa apropiado.

Esta propiedad es la **universalidad**. 

Por eso no necesitamos construir:

* una máquina para ajedrez,
* otra para álgebra,
* otra para lenguaje,
* otra para lógica.

Podemos tener una misma arquitectura:

> computadora universal + programa A

y después:

> misma computadora + programa B

Esto conduce a una reformulación todavía más precisa:

> ¿Existe un programa que, ejecutado en una computadora digital con suficientes recursos, le permita desempeñarse satisfactoriamente en el juego de imitación?

La pregunta deja entonces de ser principalmente:

> ¿podemos construir físicamente un cerebro artificial?

y se aproxima a:

> **¿podemos encontrar el programa apropiado?**

Ese desplazamiento hacia el software es central.

---

# 8. La predicción de Turing

Turing hace una predicción concreta.

Considera que aproximadamente cincuenta años después sería posible programar computadoras de tal manera que, después de cinco minutos de interrogatorio, un interrogador promedio no tuviese **más de un 70 % de probabilidades de identificar correctamente** quién era la máquina. 

Ojo con esto.

No significa:

> “la computadora engañará al 70 %”.

Significa aproximadamente:

> **P(identificación correcta) ≤ 0.70**

por lo que:

> **P(error) ≥ 0.30**

Este dato suele citarse incorrectamente.

Pero inmediatamente Turing hace una afirmación filosóficamente todavía más importante:

> la pregunta “¿pueden pensar las máquinas?” es demasiado carente de significado para merecer una discusión directa.

Su expectativa era que nuestra manera de hablar cambiaría hasta que resultase completamente natural decir:

> “las máquinas piensan”.

Es una concepción bastante wittgensteiniana en espíritu, aunque Turing no construye aquí un argumento wittgensteiniano: **el uso lingüístico puede evolucionar junto con nuestras prácticas tecnológicas**.

---

# 9. La sección filosófica central: las objeciones

A partir de aquí Turing hace algo extraordinario.

Se pregunta:

> Supongamos que alguien afirma que las máquinas nunca podrán pensar. ¿Qué razones podría ofrecer?

Y pasa revista prácticamente a todas las objeciones importantes que todavía aparecen hoy.

Son **nueve grandes objeciones**.

---

# 10. Objeción 1: el argumento teológico

La forma es aproximadamente:

1. Pensar requiere alma.
2. Dios da alma a los seres humanos.
3. Las máquinas no poseen alma.
4. Por tanto:

> **las máquinas no pueden pensar**

Turing no acepta la premisa.

Pero además responde desde dentro del propio argumento religioso.

Si Dios es omnipotente:

> ¿por qué Dios no podría otorgarle un alma a una máquina?

Prohibirlo sería curiosamente limitar el poder divino. 

La respuesta profunda es:

> teología ⇏ imposibilidad de inteligencia artificial

Aunque uno acepte una concepción religiosa del alma, no se sigue lógicamente que:

> **máquina sin alma**

---

# 11. Objeción 2: “esconder la cabeza en la arena”

Esta es psicológica más que lógica.

El argumento sería:

> Sería terrible que las máquinas pensaran; esperemos que no puedan hacerlo.

Turing observa que existe un fuerte deseo humano de conservar una posición privilegiada.

Queremos creer:

> **ser humano > resto de la creación**

y solemos situar nuestra superioridad precisamente en la inteligencia. 

Pero de:

> **“sería desagradable que P”**

no se sigue:

$$\neg P$$

Es prácticamente una versión de:

> **wishful thinking no constituye argumento.**

---

# 12. Objeción 3: la objeción matemática

Esta es una de las partes intelectualmente más importantes del artículo.

Turing conocía perfectamente resultados como:

* Gödel,
* Church,
* Kleene,
* Rosser,
* y su propio resultado sobre computabilidad.

Sabemos que existen límites fundamentales para los sistemas formales y las máquinas.

Simplificando mucho, para cualquier máquina suficientemente determinada pueden construirse problemas ante los cuales:

* dará una respuesta incorrecta,
* o no llegará a responder.

Entonces alguien podría decir:

> “Ahí está la diferencia. La máquina tiene límites matemáticos que el pensamiento humano puede superar.”

Turing acepta la primera mitad:

> **las máquinas tienen limitaciones formales**

Pero rechaza el salto:

> **la máquina M tiene una limitación**

por tanto

> **la mente humana no posee esa limitación**

Eso **no está demostrado**. 

Además, podemos superar a **una máquina particular** en determinado problema.

Pero quizá exista otra máquina que nos supere a nosotros.

Esquemáticamente:

$$M_1 < H$$

no implica:

> **H > toda máquina posible**

Puede ocurrir:

$$M_1 < H < M_2$$

Y eventualmente:

$$M_2 < H_2 < M_3 < \ldots$$

Este punto es crucial.

Turing **no niega los teoremas de incompletitud ni sus propios resultados de incomputabilidad**.

Niega que esos resultados establezcan automáticamente:

> **mente humana > toda máquina**

---

# 13. Objeción 4: la conciencia

Esta probablemente sea la objeción filosófica más profunda.

Geoffrey Jefferson sostiene aproximadamente:

> una máquina no será comparable con una mente mientras no escriba un poema porque realmente sienta algo, se alegre, sufra, comprenda lo que ha hecho, etc.

En otras palabras:

> **conducta inteligente experiencia consciente**

Una máquina podría escribir:

> “estoy triste”

sin **sentir tristeza**.

Y este problema sigue absolutamente vigente.

---

# 14. La brillante respuesta epistemológica de Turing

Turing no demuestra que las máquinas sean conscientes.

Hace algo mucho más interesante.

Pregunta:

> ¿Cómo sé que otra persona es consciente?

Yo no tengo acceso directamente a tu experiencia subjetiva.

Tengo acceso a:

* lo que decís,
* cómo actuás,
* cómo reaccionás,
* tus explicaciones,
* tus comportamientos.

Si exigimos:

> “Para saber que X piensa tengo que experimentar directamente los pensamientos de X”

entonces solamente puedo estar seguro de que:

> **yo pienso**

y no puedo saber que **ninguna otra persona piensa**.

Eso conduce al:

> **solipsismo**

Turing dice que normalmente adoptamos la convención razonable de atribuir pensamiento a otros humanos a partir de su conducta. 

Entonces aparece una pregunta demoledora:

> Si una máquina conversara de manera tan rica, contextual, flexible y sostenida como una persona, ¿por qué deberíamos exigirle una evidencia de conciencia que no exigimos a otros seres humanos?

---

# 15. El ejemplo del soneto

Turing imagina un interrogatorio acerca de un poema.

No basta con que la máquina produzca:

> “Shall I compare thee to a summer's day?”

El interrogador pregunta:

> ¿Por qué no “spring day”?

La máquina responde que no funcionaría métricamente.

Después:

> ¿Y “winter's day”?

Y la respuesta tiene que discutir las asociaciones semánticas de invierno, Navidad, Pickwick, etc. 

Esto es extraordinariamente moderno.

Turing parece comprender que el desafío no es:

> **producir una oración**

sino:

> **sostener una red coherente de razones acerca de ella**

Es decir:

> poder ser interrogado sobre lo que uno dijo.

---

# 16. Turing NO dice que la conciencia sea una ilusión

Este detalle es crucial.

Después de responder a Jefferson, Turing aclara que **no está diciendo que no haya un misterio de la conciencia**.

Admite explícitamente que hay un misterio.

Lo que sostiene es:

> **no necesitamos resolver el problema de la conciencia antes de estudiar IA**

Esta distinción es fundamental.

Una cosa es:

> ¿una máquina puede exhibir inteligencia?

Otra:

> ¿una máquina tiene experiencia fenomenológica?

Turing deliberadamente no pretende resolver la segunda para avanzar sobre la primera.

---

# 17. Objeción 5: “una máquina nunca podrá hacer X”

Esta familia de argumentos tiene esta forma:

> De acuerdo, quizá las máquinas calculen, pero nunca podrán…

y X puede ser:

* ser amable,
* tener iniciativa,
* ser creativas,
* tener humor,
* distinguir el bien del mal,
* cometer errores,
* enamorarse,
* disfrutar frutillas con crema,
* aprender de la experiencia,
* utilizar palabras correctamente,
* pensar acerca de sí mismas,
* tener diversidad de comportamiento,
* hacer algo verdaderamente nuevo.

Turing proporciona una lista muy parecida a esta. 

Su crítica es metodológica.

Quien afirma eso normalmente hace una inducción:

> **máquinas que conozco son limitadas**

por tanto:

> **todas las máquinas posibles serán limitadas**

Pero es como observar los automóviles de 1900 y concluir:

> ningún vehículo puede superar cierta velocidad.

Estás confundiendo:

> **limitaciones de la tecnología actual**

con

> **limitaciones necesarias de toda máquina posible**

---

# 18. ¿Las máquinas pueden equivocarse?

Turing distingue algo muy fino:

### Error de funcionamiento

La máquina funciona de manera distinta a como fue construida para funcionar.

Por ejemplo:

* componente roto,
* fallo eléctrico.

### Error de conclusión

La máquina funciona perfectamente, pero concluye algo falso.

Por ejemplo:

$$2+2=5$$

como resultado de algún procedimiento defectuoso de inferencia.

Una máquina abstracta ideal puede ser incapaz de cometer **errores de funcionamiento**, pero perfectamente capaz de cometer:

> **errores de conclusión**

Esto anticipa extraordinariamente bien lo que hoy vemos en sistemas de IA:

> una computadora puede funcionar exactamente conforme a su arquitectura y, aun así, producir una respuesta falsa.

---

# 19. Objeción 6: Lady Lovelace

Esta es probablemente la objeción más famosa después de la conciencia.

Ada Lovelace había escrito acerca de la máquina analítica de Babbage que la máquina:

> no pretende originar nada; hace aquello que sabemos ordenarle hacer.

Turing reconstruye esto como:

> **una máquina nunca puede hacer algo verdaderamente nuevo**

Es una objeción tremendamente relevante para IA.

Todavía hoy escuchamos:

> “El modelo solamente hace lo que fue programado para hacer.”

o:

> “Solamente recombina información existente.”

---

# 20. Respuesta de Turing: la sorpresa

Turing responde:

> las máquinas me sorprenden continuamente.

¿Pero cómo puede sorprendernos algo determinístico?

Porque existe una diferencia entre:

> **conocer las reglas del sistema**

y:

> **conocer todas las consecuencias de esas reglas**

Esto es profundísimo.

Supongamos un programa:

$$P$$

Yo escribí P.

Eso no significa que posea mentalmente:

> **todos los estados futuros posibles de P**

La complejidad puede hacer que las consecuencias sean epistemológicamente imprevisibles para mí.

Turing denuncia una falacia:

> creer que cuando conocemos unas premisas, automáticamente conocemos todas sus consecuencias.

Eso es falso. 

Entonces:

> programado por humanos ⇏ previsible para humanos

Y mucho menos:

> programado ⇏ incapaz de producir novedades

---

# 21. Una conexión con lógica que es muy importante

Esto conecta directamente con la distinción entre:

$$\Gamma$$

y

$$Cn(\Gamma)$$

es decir, entre un conjunto de premisas y **todo el conjunto de consecuencias que se desprende de ellas**.

Que yo conozca:

$$\Gamma$$

no significa que tenga cognitivamente disponibles todas:

> fórmulas $\varphi$ tales que $\Gamma \vdash \varphi$

Un sistema computacional puede derivar consecuencias que su programador nunca anticipó concretamente.

Por eso la frase:

> “la máquina sólo hace lo que le dijimos”

es ambigua.

Sí, en un sentido causal/formal.

Pero no significa:

> “sólo produce resultados que el programador ya conocía.”

Son afirmaciones completamente distintas.

---

# 22. Objeción 7: el cerebro es continuo

Alguien puede decir:

> una computadora digital funciona mediante estados discretos, pero el cerebro es un sistema continuo.

Por tanto:

> **cerebro digital**

Turing acepta:

> sí, el sistema nervioso no tiene por qué ser literalmente una máquina digital de estados discretos.

Pero eso no resuelve el problema.

Porque:

> **estructura física diferente**

no implica:

> **conducta imposible de imitar**

Una computadora digital podría simular suficientemente bien los resultados relevantes de un sistema continuo como para que un interrogador no pudiera diferenciarlos en el juego. 

Esto anticipa la distinción:

> **simulación funcional identidad física**

No hace falta que una computadora **sea físicamente un cerebro** para producir una conducta equivalente en determinados dominios.

---

# 23. Objeción 8: la informalidad del comportamiento humano

La objeción dice:

> El comportamiento humano no puede reducirse a un conjunto completo de reglas.

Ejemplo:

> Si el semáforo está rojo → detenerse.

Pero:

> ¿qué ocurre si aparecen simultáneamente rojo y verde?

Introducimos una nueva regla.

Pero después puede aparecer otra situación no prevista.

Entonces parece imposible escribir:

> **R = todas las reglas para toda situación humana posible**

Turing acepta:

> probablemente no podamos formular todas las **reglas explícitas de conducta**.

Pero distingue:

### Reglas de conducta

Normas que una persona conoce y puede seguir.

de

### Leyes del comportamiento

Regularidades causales que describen cómo funciona el sistema.

Esta diferencia es esencial.

Que yo no pueda escribir:

> “estas son las reglas conscientes mediante las que Juan actúa”

no demuestra que:

> “no exista ninguna estructura causal que produzca la conducta de Juan.”

---

# 24. Objeción 9: percepción extrasensorial

Esta es la parte más rara del artículo desde nuestra perspectiva.

Turing toma bastante en serio la investigación contemporánea sobre:

* telepatía,
* clarividencia,
* psicokinesis.

Incluso imagina que un humano telepático podría obtener información inaccesible a la computadora y de esa manera revelar quién es humano.

Su solución humorística es algo así como:

> entonces habrá que colocar a los participantes en una habitación protegida contra la telepatía.

Hoy esta sección suele interesar más históricamente que como argumento científico vigente.

Pero metodológicamente muestra algo curioso sobre Turing: está intentando considerar **todas las objeciones empíricamente concebibles**, incluso algunas que hoy no tomaríamos como científicamente establecidas.

---

# 25. Después de destruir las objeciones aparece el verdadero programa de Turing

Acá, para mí, empieza la parte más visionaria del artículo.

Turing reconoce:

> Refutar argumentos contra la IA no demuestra que la IA sea posible.

Entonces pregunta:

> ¿Cómo podríamos realmente construirla?

Y su respuesta es sorprendente.

No dice:

> escribamos millones de reglas que describan exactamente cómo piensa un adulto.

Dice:

> **construyamos una máquina capaz de aprender.**

---

# 26. El problema de programar directamente una mente adulta

Una mente adulta contiene el resultado de tres factores:

> **mente adulta**  
> = estado inicial + educación + experiencia

Turing los enumera explícitamente:

1. estado inicial al nacer;
2. educación recibida;
3. otras experiencias.

Entonces razona:

¿Por qué intentar escribir directamente:

> **P_adulto**

si la naturaleza tampoco construye directamente adultos?

La naturaleza produce:

> **P_niño**

y después:

> P_niño + aprendizaje → P_adulto

---

# 27. La “máquina-niño”

Ésta es una de las ideas más importantes de todo el artículo:

> **Child Machine**

Turing propone construir algo parecido a un cerebro infantil:

* arquitectura inicial relativamente simple,
* gran capacidad disponible,
* capacidad de modificarse,
* proceso educativo.

Después:

> máquina-niño —educación→ máquina adulta inteligente

Pensá lo radical que era esta idea en **1950**.

No:

> “programemos inteligencia”.

Sino:

> **“programemos la capacidad de adquirir inteligencia”.**

Ahí hay ya una intuición fundamental del machine learning.

---

# 28. Turing y la evolución

Después propone otra analogía extraordinariamente moderna:

> **estructura de máquina-niño material hereditario**

> **cambio en la máquina mutación**

> **evaluación del experimentador selección natural**

En otras palabras:

crear una arquitectura → entrenarla → evaluarla → modificarla → volver a entrenarla.

Algo semejante a:

> M_0 → M_1 → M_2 → → M_n

Esto anticipa ideas de:

* aprendizaje automático,
* búsqueda de arquitecturas,
* algoritmos evolutivos,
* optimización,
* entrenamiento iterativo.

---

# 29. Premio y castigo

Turing propone además mecanismos donde las acciones anteriores a:

> **recompensa**

incrementan su probabilidad de repetición, mientras que las asociadas a:

> **castigo**

disminuyen su probabilidad.

En lenguaje contemporáneo recuerda inmediatamente a:

> **reinforcement learning**

No es todavía la teoría moderna formal del aprendizaje por refuerzo, por supuesto.

Pero la estructura conceptual es clarísima:

> acción → feedback → modificación de conducta

---

# 30. Pero Turing advierte algo muy inteligente

No podemos educar un sistema **solamente mediante premios y castigos**.

¿Por qué?

Porque la cantidad de información transmitida sería bajísima.

Tiene que existir además un canal:

> profesor → lenguaje → máquina

La máquina puede recibir:

* instrucciones,
* proposiciones,
* ejemplos,
* reglas,
* conocimiento.

Y las recompensas/castigos sirven para modificar la conducta. 

De nuevo, esto resulta sorprendentemente familiar desde la IA contemporánea.

---

# 31. Aprender significa modificar reglas

Aparece entonces una aparente paradoja.

Si una máquina está completamente determinada por sus reglas:

> ¿cómo puede cambiar esas reglas al aprender?

Turing responde distinguiendo niveles.

Puede haber:

> **R_fundamentales**

que permanecen invariantes,

mientras que el sistema modifica:

> **R_aprendidas**

dependiendo de la experiencia.

Entonces:

> sistema regido por reglas ⇏ reglas internas inmutables

Un programa puede contener una regla como:

> “modificá el parámetro X según los resultados obtenidos”.

La modificación forma parte de la regla de nivel superior.

---

# 32. El programador puede no saber qué está ocurriendo internamente

Esto es particularmente impresionante.

Turing dice que en una máquina que aprende puede ocurrir que el maestro:

> no sepa exactamente qué está ocurriendo dentro del sistema,

aunque pueda predecir parcialmente su conducta. 

Eso destruye una interpretación ingenua de:

> “la computadora únicamente hace aquello que su programador conoce”.

El programador puede conocer:

> **algoritmo de aprendizaje**

sin conocer exactamente:

> **estructura aprendida final**

ni anticipar:

> **cada respuesta particular**

Es una distinción esencial también hoy.

---

# 33. Turing incluso introduce azar

Otro aspecto notable.

Turing considera que puede ser útil incluir:

> **un elemento aleatorio**

en la máquina que aprende.

¿Por qué?

Porque aprender puede concebirse como:

> **búsqueda en un enorme espacio de comportamientos posibles**

Una búsqueda completamente sistemática podría ser demasiado costosa.

El azar permite explorar regiones diferentes. 

Conceptualmente:

> **estado actual**

↓

variaciones

↓

evaluación

↓

selección de mejores alternativas

Esto nuevamente anticipa métodos fundamentales de IA y optimización.

---

# 34. Disciplina e iniciativa

Turing introduce además una tensión muy interesante:

> **disciplina iniciativa**

Una máquina completamente disciplinada:

> sigue rígidamente determinadas instrucciones.

Una máquina completamente libre:

> produce comportamiento aleatorio e inútil.

La inteligencia estaría en alguna región intermedia:

> **inteligencia** ≈ ≈ + estructura + flexibilidad + exploración

El sistema tiene reglas, pero puede encontrar maneras nuevas de operar dentro de ellas.

Turing señala precisamente que la conducta inteligente parece implicar cierta desviación de una computación completamente disciplinada, pero sin degenerar en azar incoherente. 

---

# 35. Entonces, ¿cuál es la tesis de Turing?

Si tuviera que condensar **todo el artículo** en una sola secuencia argumental, sería ésta:

> **“¿Pueden pensar las máquinas?”**

es una pregunta conceptualmente problemática.

↓

Sustituyámosla por:

> **“¿Puede una máquina sostener una conducta intelectual indistinguible de la humana?”**

↓

No conocemos ningún argumento:

* teológico,
* matemático,
* psicológico,
* neurológico,
* lógico

que demuestre una imposibilidad de principio.

↓

Y las computadoras universales permiten implementar una enorme variedad de procesos.

↓

Pero probablemente no lograremos inteligencia escribiendo explícitamente una mente adulta.

↓

Debemos construir:

> **máquinas capaces de aprender**

↓

y mediante:

> arquitectura inicial + educación + experiencia + feedback + exploración

obtener sistemas cuya conducta intelectual sea progresivamente más compleja.

---

# 36. El argumento completo como mapa

Podemos representarlo así:

```text
            ¿PUEDEN PENSAR LAS MÁQUINAS?
                       │
                       ▼
          Pregunta demasiado ambigua
                       │
                       ▼
              JUEGO DE IMITACIÓN
                       │
          ┌────────────┴────────────┐
          ▼                         ▼
   Humano conversando        Máquina conversando
          │                         │
          └────────────┬────────────┘
                       ▼
        ¿Puede el interrogador distinguirlas?
                       │
                       ▼
             COMPUTADORA DIGITAL
                       │
                       ▼
          UNIVERSALIDAD COMPUTACIONAL
                       │
                       ▼
              ¿Hay una imposibilidad?
                       │
        ┌──────────────┼───────────────┐
        ▼              ▼               ▼
     Gödel         conciencia       Lovelace
        │              │               │
        └──────────────┼───────────────┘
                       ▼
          Ninguna demuestra que sea
             imposible en principio
                       │
                       ▼
            ¿Cómo construirla?
                       │
                       ▼
               MÁQUINA-NIÑO
                       │
                       ▼
                 APRENDIZAJE
                       │
       ┌───────────────┼──────────────┐
       ▼               ▼              ▼
   educación       recompensa       experiencia
                       │
                       ▼
              modificación interna
                       │
                       ▼
              CONDUCTA INTELIGENTE
```

---

# 37. Lo más profundo filosóficamente

Para mí hay **cuatro desplazamientos conceptuales** que son la auténtica grandeza del artículo.

### 1. De esencia a criterio

Turing pasa de:

> **¿qué ES pensar?**

a:

> **¿qué justificaría ATRIBUIR pensamiento?**

Eso transforma radicalmente el problema.

### 2. Del sustrato a la función

No pregunta:

> ¿la máquina tiene neuronas?

sino:

> ¿qué puede hacer?

Por eso abre la posibilidad de que:

> **estructuras físicas diferentes**

implementen:

> **capacidades cognitivas semejantes**

### 3. De programación explícita a aprendizaje

No necesitamos especificar:

> **cada conducta inteligente posible**

Podemos especificar:

> **un mecanismo que aprenda a producirlas**

### 4. De previsibilidad a emergencia de consecuencias

Aunque el sistema sea programado:

> **el programador puede desconocer sus consecuencias concretas**

Por eso “hecho por nosotros” no equivale a “intelectualmente trivial”.

---

# 38. Y hay una diferencia importantísima: inteligencia ≠ conciencia

Si estás leyendo este texto desde **Fundamentos de Filosofía** y no solamente desde informática, ésta probablemente sea una de las distinciones que más vale la pena conservar.

Turing permite separar:

> **inteligencia**

de

> **conciencia**

El juego de imitación investiga principalmente la primera.

No demuestra la segunda.

Una máquina podría, hipotéticamente:

* razonar,
* conversar,
* explicar,
* aprender,
* corregirse,
* bromear,
* escribir poesía,

y todavía podríamos preguntar:

> **¿hay alguien ahí adentro?**

Es decir:

> ¿existe experiencia subjetiva?

Turing no resuelve esa pregunta.

Su movimiento es:

> **no necesitamos resolverla para avanzar sobre el problema de la inteligencia.**

Ese punto después va a ser absolutamente central en filosofía de la mente y desembocará en discusiones como Searle, la habitación china, funcionalismo, conductismo, computacionalismo, qualia, conciencia fenomenal, etc.

---

# 39. Por qué el artículo sigue siendo extraordinariamente actual

Lo sorprendente no es solamente que Turing haya anticipado “un chatbot que engaña a una persona”.

Eso sería reducir muchísimo el artículo.

En 1950 ya están allí, en forma embrionaria:

- computación universal
- IA general
- evaluación conductual
- machine learning
- reinforcement learning
- aprendizaje mediante lenguaje
- auto-modificación
- exploración estocástica
- algoritmos evolutivos
- problema de interpretabilidad
- emergencia de conducta no prevista
- problema de conciencia artificial

Y Turing termina con una modestia metodológica extraordinaria: no pretende conocer exactamente qué camino triunfará. Sugiere tanto desarrollar capacidades abstractas como el ajedrez como proporcionar a la máquina órganos sensoriales y enseñarle lenguaje de manera parecida a un niño. Dice, esencialmente, que habría que investigar ambos caminos. 

Ese es, en cierto sentido, el mensaje final del artículo:

> **no intentemos decidir a priori qué puede hacer una máquina; construyamos, enseñemos y experimentemos.**

Y ésa es una tesis bastante más profunda que el conocido **“si no distinguís al chatbot de una persona, pasó el test de Turing”**. El verdadero Turing de 1950 está proponiendo **un cambio metodológico completo para estudiar la mente artificial**.
