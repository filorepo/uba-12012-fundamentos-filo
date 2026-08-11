# Maquinaria computacional e inteligencia

**Alan M. Turing (1950)**\
Publicado originalmente en *Mind*, vol. 59, n.º 236, pp. 433--460.

> **Nota de esta edición:** traducción al español preparada a partir del
> PDF en inglés adjunto. Se ha conservado la estructura argumental y la
> terminología técnica del artículo, normalizando el formato para
> Markdown.

## 1. El juego de la imitación

Me propongo considerar la pregunta: **«¿Pueden pensar las máquinas?»**.
Parecería que deberíamos comenzar definiendo el significado de los
términos «máquina» y «pensar». Podríamos formular las definiciones de
modo que reflejaran, en la medida de lo posible, el uso corriente de
esas palabras, pero esta actitud es peligrosa. Si el significado de
«máquina» y «pensar» ha de determinarse examinando cómo se emplean
normalmente, resulta difícil escapar a la conclusión de que el
significado y la respuesta a la pregunta «¿Pueden pensar las máquinas?»
deben buscarse mediante una encuesta estadística, como una encuesta
Gallup. Pero esto es absurdo. En vez de intentar semejante definición,
sustituiré la pregunta por otra estrechamente relacionada con ella y
expresada en términos relativamente inequívocos.

La nueva forma del problema puede describirse mediante un juego al que
llamaremos **«juego de la imitación»**. Participan tres personas: un
hombre (A), una mujer (B) y un interrogador (C), que puede ser de
cualquier sexo. El interrogador permanece en una habitación separada de
los otros dos. Su objetivo consiste en determinar cuál de ellos es el
hombre y cuál la mujer. Los conoce mediante las etiquetas X e Y y, al
final del juego, dice «X es A e Y es B» o «X es B e Y es A». El
interrogador puede formular preguntas a A y B, por ejemplo:

**C:** ¿Podría X decirme qué largo tiene su cabello?

Supongamos ahora que X es en realidad A. Entonces A debe responder. El
objetivo de A es inducir a C a realizar una identificación equivocada.
Su respuesta podría ser:

> «Llevo el cabello cortado en capas y los mechones más largos tienen
> unos veintitrés centímetros.»

Para impedir que el tono de voz ayude al interrogador, las respuestas
deberían darse por escrito o, mejor aún, mecanografiadas. La disposición
ideal sería contar con un teletipo que comunicara ambas habitaciones.
Como alternativa, un intermediario podría transmitir las preguntas y las
respuestas. El objetivo del tercer jugador, B, es ayudar al
interrogador. Probablemente su mejor estrategia sea responder con la
verdad. Puede añadir cosas como «Yo soy la mujer, ¡no le haga caso!»,
pero esto no servirá de mucho, pues el hombre puede hacer afirmaciones
semejantes.

Preguntamos ahora: **«¿Qué ocurrirá cuando una máquina ocupe el lugar de
A en este juego?»**. ¿Se equivocará el interrogador con la misma
frecuencia que cuando el juego se desarrolla entre un hombre y una
mujer? Estas preguntas sustituyen nuestra pregunta original: **«¿Pueden
pensar las máquinas?»**

## 2. Crítica del nuevo problema

Además de preguntar cuál es la respuesta a esta nueva formulación, cabe
preguntar: «¿Es esta nueva pregunta digna de investigación?».
Examinaremos esta segunda cuestión directamente, evitando así una
regresión infinita.

El nuevo problema tiene la ventaja de establecer una separación bastante
nítida entre las capacidades físicas y las capacidades intelectuales de
una persona. Ningún ingeniero ni químico afirma poder producir un
material indistinguible de la piel humana. Tal vez algún día pueda
hacerse, pero aun suponiendo disponible tal invento, tendría poco
sentido intentar volver más humana una «máquina pensante» recubriéndola
de carne artificial. La forma en que hemos planteado el problema refleja
esto al impedir que el interrogador vea, toque u oiga a los otros
participantes.

Algunas otras ventajas del criterio propuesto pueden mostrarse mediante
preguntas y respuestas de ejemplo:

**Pregunta:** Por favor, escriba un soneto sobre el puente del Forth.\
**Respuesta:** En eso no cuente conmigo. Nunca he sabido escribir
poesía.

**Pregunta:** Sume 34.957 y 70.764.\
**Respuesta:** *(Pausa de unos treinta segundos.)* 105.621.

**Pregunta:** ¿Juega al ajedrez?\
**Respuesta:** Sí.

**Pregunta:** Tengo el rey en R1 y ninguna otra pieza. Usted sólo tiene
el rey en R6 y una torre en T1. Le toca jugar. ¿Qué juega?\
**Respuesta:** *(Después de una pausa de quince segundos.)* T-T8 mate.

El método de preguntas y respuestas parece adecuado para introducir casi
cualquier ámbito de la actividad humana que deseemos incluir. No
queremos penalizar a la máquina por su incapacidad para destacar en
concursos de belleza, ni a una persona por perder una carrera contra un
avión. Las condiciones del juego vuelven irrelevantes estas
incapacidades. Los «testigos» pueden presumir cuanto quieran de su
belleza, fuerza o heroísmo, si lo consideran conveniente, pero el
interrogador no puede exigir demostraciones prácticas.

Podría criticarse el juego diciendo que las probabilidades están
demasiado inclinadas contra la máquina. Si un hombre intentara fingir
que es una máquina, su actuación sería muy mala: la lentitud y la
inexactitud en la aritmética lo delatarían inmediatamente. ¿No podrían
las máquinas realizar algo que mereciera llamarse pensamiento, aunque
fuera muy diferente de lo que hace una persona? Esta objeción es muy
fuerte; pero al menos podemos decir que, si pese a ello puede
construirse una máquina capaz de jugar satisfactoriamente al juego de la
imitación, la objeción deja de preocuparnos.

También podría sostenerse que, al jugar al «juego de la imitación», la
mejor estrategia de la máquina quizá no consista en imitar el
comportamiento humano. Puede ser así, aunque considero improbable que
esto produzca un efecto importante. En cualquier caso, aquí no
intentaremos investigar la teoría del juego y supondremos que la mejor
estrategia consiste en tratar de proporcionar las respuestas que daría
naturalmente una persona.

## 3. Las máquinas que intervienen en el juego

La pregunta planteada en la sección 1 no será completamente precisa
hasta que especifiquemos qué entendemos por «máquina». Es natural que
deseemos permitir el empleo de toda clase de técnicas de ingeniería.
También queremos admitir la posibilidad de que un ingeniero, o un equipo
de ingenieros, construya una máquina que funcione aunque sus propios
constructores no puedan describir satisfactoriamente su modo de
operación porque hayan empleado un método en gran medida experimental.
Finalmente, queremos excluir de la categoría de máquinas a los seres
humanos nacidos del modo habitual.

Es difícil formular definiciones que satisfagan simultáneamente estas
tres condiciones. Podría exigirse, por ejemplo, que todo el equipo de
ingenieros fuese de un mismo sexo, pero esto tampoco resultaría
satisfactorio, pues probablemente sea posible desarrollar un individuo
completo a partir de una sola célula de la piel de un hombre. Hacerlo
constituiría una proeza de técnica biológica digna de los mayores
elogios, pero no estaríamos inclinados a considerarla un caso de
«construcción de una máquina pensante».

Esto nos lleva a abandonar el requisito de admitir cualquier clase de
técnica. Estamos tanto más dispuestos a hacerlo cuanto que el interés
actual por las «máquinas pensantes» ha sido suscitado por un tipo
particular de máquina, denominada habitualmente **«computadora
electrónica»** o **«computadora digital»**. Siguiendo esta sugerencia,
permitiremos que sólo las computadoras digitales participen en nuestro
juego.

Esta restricción puede parecer, a primera vista, muy drástica. Intentaré
mostrar que en realidad no lo es. Para ello será necesario describir
brevemente la naturaleza y las propiedades de estas computadoras.

También puede decirse que esta identificación de las máquinas con las
computadoras digitales, al igual que nuestro criterio de «pensamiento»,
sólo resultará insatisfactoria si ---contra lo que creo--- las
computadoras digitales son incapaces de desempeñarse bien en el juego.

Ya existen varias computadoras digitales en funcionamiento y podría
preguntarse: «¿Por qué no realizar inmediatamente el experimento? Sería
sencillo satisfacer las condiciones del juego. Podrían utilizarse varios
interrogadores y reunir estadísticas que mostraran con qué frecuencia se
realizó la identificación correcta». La respuesta breve es que no
estamos preguntando si todas las computadoras digitales se desempeñarían
bien, ni si lo harían las actualmente disponibles, sino si **existen
computadoras imaginables que podrían hacerlo**. Pero ésta es sólo la
respuesta breve. Más adelante veremos la cuestión desde otra
perspectiva.

## 4. Computadoras digitales

La idea que subyace a las computadoras digitales puede explicarse
diciendo que estas máquinas están destinadas a realizar cualquier
operación que pudiera efectuar un **computador humano**. Se supone que
el computador humano sigue reglas fijas y no tiene autoridad para
apartarse de ellas en ningún detalle. Podemos imaginar que estas reglas
se le proporcionan en un libro que se modifica cada vez que recibe una
nueva tarea. Dispone además de una cantidad ilimitada de papel para
realizar sus cálculos. También podría efectuar multiplicaciones y sumas
con una máquina de escritorio, aunque esto no es importante.

Si tomáramos esta explicación como definición correríamos el riesgo de
caer en circularidad. Lo evitaremos describiendo esquemáticamente los
medios mediante los cuales se obtiene el efecto deseado. Normalmente
puede considerarse que una computadora digital consta de tres partes:

1.  **Memoria o almacenamiento.**
2.  **Unidad ejecutiva.**
3.  **Control.**

La memoria almacena información y corresponde al papel del computador
humano, tanto al papel en el que realiza los cálculos como al que
contiene su libro de reglas. En la medida en que el computador humano
haga cálculos mentalmente, una parte de la memoria de la máquina
corresponderá a su memoria humana.

La unidad ejecutiva es la parte que realiza las distintas operaciones
individuales implicadas en un cálculo. La naturaleza de estas
operaciones varía de una máquina a otra. Normalmente pueden efectuarse
operaciones bastante extensas, como «multiplicar 3540675445 por
7076345687», aunque en algunas máquinas sólo son posibles operaciones
muy sencillas, como «escribir 0».

Hemos dicho que el «libro de reglas» suministrado al computador humano
es sustituido en la máquina por una parte de la memoria. Esta parte
recibe el nombre de **«tabla de instrucciones»**. La función del control
es garantizar que las instrucciones sean obedecidas correctamente y en
el orden adecuado. El control está construido de modo que esto ocurra
necesariamente.

La información almacenada suele dividirse en paquetes de tamaño
relativamente pequeño. En una máquina, por ejemplo, un paquete podría
constar de diez dígitos decimales. Se asignan números, de manera
sistemática, a las posiciones de memoria en las que se almacenan los
distintos paquetes. Una instrucción típica podría decir:

> «Sume el número almacenado en la posición 6809 al almacenado en la
> posición 4302 y coloque el resultado nuevamente en esta última
> posición.»

Naturalmente, la instrucción no aparecería en la máquina expresada en
castellano. Sería más probable que estuviera codificada en una forma
como `6809430217`. Aquí `17` indica cuál de las posibles operaciones
debe efectuarse sobre los dos números: en este caso, la suma indicada
anteriormente. Obsérvese que la instrucción ocupa diez dígitos y
constituye así, muy convenientemente, un paquete de información.

El control normalmente toma las instrucciones en el orden de las
posiciones en las que están almacenadas, aunque ocasionalmente puede
encontrarse una instrucción como:

> «Obedezca ahora la instrucción almacenada en la posición 5606 y
> continúe desde allí.»

O bien:

> «Si la posición 4505 contiene 0, obedezca a continuación la
> instrucción almacenada en 6707; en caso contrario, continúe
> normalmente.»

Las instrucciones de este último tipo son muy importantes porque
permiten repetir una secuencia de operaciones una y otra vez hasta que
se cumpla determinada condición, utilizando en cada repetición las
mismas instrucciones y no instrucciones nuevas.

Tomemos una analogía doméstica. Supongamos que una madre quiere que
Tommy pase cada mañana por la zapatería, camino de la escuela, para
comprobar si sus zapatos están listos. Puede pedírselo nuevamente cada
mañana. Como alternativa, puede colocar una nota en el vestíbulo que
Tommy verá al salir hacia la escuela, indicándole que pase a buscar los
zapatos y que destruya la nota al regresar si los trae consigo.

El lector deberá aceptar como hecho que las computadoras digitales
pueden construirse ---y de hecho han sido construidas--- según los
principios que hemos descrito, y que pueden imitar muy de cerca las
acciones de un computador humano.

El libro de reglas que atribuimos al computador humano es, naturalmente,
una ficción conveniente. Los computadores humanos reales recuerdan lo
que tienen que hacer. Si queremos que una máquina imite el
comportamiento de un computador humano en alguna operación compleja,
debemos preguntarle cómo la realiza y traducir luego su respuesta a una
tabla de instrucciones. La construcción de tablas de instrucciones se
denomina normalmente **«programación»**. «Programar una máquina para
realizar la operación A» significa introducir en ella la tabla de
instrucciones apropiada para que realice A.

Una variante interesante de la computadora digital es una **«computadora
digital con elemento aleatorio»**. Sus instrucciones pueden implicar
lanzar un dado o realizar algún proceso electrónico equivalente. Una
instrucción podría decir, por ejemplo: «Lance el dado y coloque el
número resultante en la posición 1000». A veces se describe una máquina
semejante como poseedora de libre albedrío, aunque yo no utilizaría esa
expresión.

Normalmente no es posible determinar mediante la mera observación si una
máquina posee un elemento aleatorio, pues puede producirse un efecto
semejante haciendo que las elecciones dependan, por ejemplo, de los
dígitos de la expansión decimal de π.

La mayoría de las computadoras digitales reales poseen una memoria
finita. No existe dificultad teórica en concebir una computadora con
memoria ilimitada. Naturalmente, en un momento dado sólo podría haberse
utilizado una parte finita de ella y sólo podría haberse construido una
cantidad finita, pero podemos imaginar que se añade más memoria a medida
que se necesita. Estas computadoras poseen un interés teórico especial y
las denominaremos **computadoras de capacidad infinita**.

La idea de la computadora digital es antigua. Charles Babbage, profesor
lucasiano de Matemáticas en Cambridge entre 1828 y 1839, proyectó una
máquina de esta clase llamada **Máquina Analítica**, aunque nunca fue
terminada. Babbage poseía todas las ideas esenciales, pero su máquina no
resultaba entonces especialmente atractiva desde el punto de vista
práctico. La velocidad disponible habría sido sin duda superior a la de
un computador humano, pero aproximadamente cien veces inferior a la de
la máquina de Manchester, que era a su vez una de las máquinas modernas
más lentas. Su almacenamiento habría sido puramente mecánico, mediante
ruedas y tarjetas.

El hecho de que la Máquina Analítica de Babbage fuese enteramente
mecánica nos ayuda a desprendernos de una superstición. A menudo se
concede importancia al hecho de que las computadoras digitales modernas
sean eléctricas y de que el sistema nervioso también lo sea. Puesto que
la máquina de Babbage no era eléctrica y todas las computadoras
digitales son, en cierto sentido, equivalentes, vemos que el empleo de
electricidad no puede tener importancia teórica.

La electricidad interviene naturalmente cuando se requiere transmitir
señales con rapidez, por lo que no resulta sorprendente encontrarla en
ambos contextos. En el sistema nervioso, los fenómenos químicos son al
menos tan importantes como los eléctricos. En ciertas computadoras el
sistema de almacenamiento es principalmente acústico. Por tanto, el uso
de electricidad sólo constituye una semejanza muy superficial. Si
queremos encontrar semejanzas significativas, deberíamos buscar más bien
**analogías matemáticas de función**.

## 5. Universalidad de las computadoras digitales

Las computadoras digitales consideradas en la sección anterior pueden
clasificarse entre las **«máquinas de estados discretos»**. Son máquinas
que pasan mediante saltos o transiciones súbitas de un estado
perfectamente definido a otro. Los estados son lo suficientemente
distintos como para poder ignorar la posibilidad de confundirlos.

En sentido estricto, no existen máquinas de esta clase: en realidad todo
se mueve continuamente. Pero hay muchos tipos de máquinas que pueden ser
tratadas provechosamente como máquinas de estados discretos. Por
ejemplo, al considerar los interruptores de un sistema de iluminación
resulta conveniente suponer que cada interruptor está definitivamente
encendido o apagado. Deben existir posiciones intermedias, pero para la
mayoría de los fines podemos ignorarlas.

Como ejemplo, imaginemos una rueda que avanza con un clic por una de
tres posiciones una vez por segundo, pero que puede detenerse mediante
una palanca accionada desde el exterior; además, una lámpara se enciende
en una de las posiciones. El estado interno de la máquina ---descrito
por la posición de la rueda--- puede ser `q1`, `q2` o `q3`. Existe una
señal de entrada `i0` o `i1`, correspondiente a la posición de la
palanca. El estado interno en cada momento queda determinado por el
estado anterior y la señal de entrada mediante una tabla de transición.
Las señales de salida, única indicación externamente visible del estado
interno ---la luz---, pueden representarse así:

  Estado     q1   q2   q3
  -------- ---- ---- ----
  Salida     o0   o0   o1

Este ejemplo es típico de una máquina de estados discretos. Tales
máquinas pueden describirse mediante tablas siempre que posean un número
finito de estados posibles.

Dado el estado inicial de la máquina y las señales de entrada, parecería
siempre posible predecir todos sus estados futuros. Esto recuerda la
concepción de Laplace según la cual, a partir del estado completo del
universo en un instante ---descrito por las posiciones y velocidades de
todas las partículas---, debería ser posible predecir todos sus estados
futuros.

La predicción que estamos considerando se encuentra, sin embargo, mucho
más cerca de ser practicable que la de Laplace. El sistema constituido
por «el universo en su conjunto» es tal que errores muy pequeños en las
condiciones iniciales pueden producir efectos enormes posteriormente. El
desplazamiento de un solo electrón en una milmillonésima de centímetro
podría determinar que un hombre muriera en una avalancha un año después
o escapara de ella. Una propiedad esencial de los sistemas mecánicos que
hemos denominado máquinas de estados discretos es que este fenómeno no
se produce de esa manera. Incluso al considerar máquinas físicas reales
en lugar de máquinas idealizadas, un conocimiento razonablemente preciso
del estado en un momento permite obtener un conocimiento razonablemente
preciso muchos pasos después.

Las computadoras digitales pertenecen a esta clase, pero el número de
estados que pueden adoptar suele ser enormemente grande. La máquina que
funcionaba entonces en Manchester tenía aproximadamente ($2^{165{,}000}$)
estados, es decir, alrededor de ($10^{50{,}000}$).

No es difícil comprender por qué el número es tan inmenso. La
computadora incluye una memoria correspondiente al papel utilizado por
un computador humano. Debe ser posible escribir en ella cualquiera de
las combinaciones de símbolos que podrían escribirse en ese papel.
Supongamos, para simplificar, que sólo se emplean los dígitos del 0 al 9
y que ignoramos las variaciones de escritura. Si la computadora
dispusiera de 100 hojas, cada una con 50 líneas y 30 posiciones por
línea, el número de estados sería:

$$
10^{100 \times 50 \times 30} = 10^{150{,}000}.
$$

El logaritmo en base dos del número de estados se denomina habitualmente
**«capacidad de almacenamiento»** de la máquina. Así, la máquina de
Manchester tenía una capacidad aproximada de 165.000, mientras que la
rueda de nuestro ejemplo tenía una capacidad cercana a 1,6. Si se
combinan dos máquinas, sus capacidades deben sumarse para obtener la
capacidad de la máquina resultante.

Dada la tabla correspondiente a una máquina de estados discretos, es
posible predecir qué hará. No existe razón para que este cálculo no
pueda ser realizado por una computadora digital. Siempre que pueda
hacerlo con suficiente rapidez, la computadora digital puede imitar el
comportamiento de cualquier máquina de estados discretos.

Esta propiedad especial de las computadoras digitales ---su capacidad de
imitar cualquier máquina de estados discretos--- se expresa diciendo que
son **máquinas universales**. La existencia de máquinas con esta
propiedad tiene una consecuencia importante: dejando de lado
consideraciones de velocidad, no es necesario diseñar una máquina nueva
para cada proceso de cálculo. Todos pueden realizarse mediante una única
computadora digital adecuadamente programada para cada caso. Como
consecuencia, todas las computadoras digitales son, en cierto sentido,
equivalentes.

Podemos volver ahora al punto planteado al final de la sección 3.
Propusimos tentativamente sustituir «¿Pueden pensar las máquinas?» por:

> **«¿Existen computadoras digitales imaginables que puedan desempeñarse
> bien en el juego de la imitación?»**

Si queremos, podemos generalizar superficialmente la pregunta: «¿Existen
máquinas de estados discretos que puedan desempeñarse bien?». Pero, dada
la propiedad de universalidad, ambas preguntas son equivalentes a ésta:

> **Fijemos nuestra atención en una computadora digital particular C.
> ¿Es verdad que, modificándola para proporcionarle almacenamiento
> suficiente, aumentando adecuadamente su velocidad y suministrándole un
> programa apropiado, puede hacerse que C desempeñe satisfactoriamente
> el papel de A en el juego de la imitación, mientras el papel de B es
> desempeñado por una persona?**

## 6. Opiniones contrarias sobre la cuestión principal

Podemos considerar despejado el terreno y proceder al debate sobre
nuestra pregunta «¿Pueden pensar las máquinas?» y sobre la variante
formulada al final de la sección anterior. No podemos abandonar por
completo la formulación original, pues habrá desacuerdo acerca de la
legitimidad de la sustitución y debemos escuchar lo que pueda decirse al
respecto.

Facilitaré las cosas al lector exponiendo primero mis propias creencias.
Consideremos la formulación más precisa. Creo que dentro de unos
cincuenta años será posible programar computadoras con una capacidad de
almacenamiento del orden de ($10^{9}$) para que jueguen al juego de la
imitación tan bien que un interrogador promedio no tendrá más de un 70 %
de probabilidades de realizar la identificación correcta después de
cinco minutos de interrogatorio.

Considero que la pregunta original, «¿Pueden pensar las máquinas?»,
carece demasiado de significado como para merecer discusión. Sin
embargo, creo que hacia finales de siglo el uso de las palabras y la
opinión general de las personas educadas habrán cambiado tanto que será
posible hablar de máquinas que piensan sin esperar ser contradicho.

No creo que ocultar estas convicciones sirva para ningún propósito útil.
La opinión popular según la cual los científicos avanzan inexorablemente
de un hecho bien establecido a otro, sin verse nunca influidos por
conjeturas no demostradas, es completamente errónea. Siempre que se
distinga claramente entre hechos demostrados y conjeturas, no se produce
ningún daño. Las conjeturas son de gran importancia porque sugieren
líneas de investigación útiles.

Paso ahora a considerar las opiniones contrarias a la mía.

### 6.1. La objeción teológica

> Pensar es una función del alma inmortal del hombre. Dios ha dado un
> alma inmortal a cada hombre y a cada mujer, pero no a ningún otro
> animal ni a las máquinas. Por tanto, ningún animal ni ninguna máquina
> puede pensar.

No puedo aceptar ninguna parte de este argumento, pero intentaré
responder en términos teológicos. Me parecería más convincente si los
animales fueran clasificados junto con los seres humanos, pues, a mi
juicio, existe una diferencia mayor entre lo típicamente animado y lo
inanimado que entre el ser humano y los demás animales.

El carácter arbitrario de la concepción ortodoxa se vuelve más claro si
pensamos cómo podría parecerle a un miembro de otra comunidad religiosa.
¿Cómo consideran los cristianos la opinión musulmana de que las mujeres
no tienen alma? Dejemos, sin embargo, este punto y volvamos al argumento
principal.

Me parece que el argumento anterior impone una seria restricción a la
omnipotencia del Todopoderoso. Se admite que existen ciertas cosas que
Él no puede hacer, como hacer que uno sea igual a dos; pero ¿no
deberíamos creer que tiene libertad para otorgar un alma a un elefante
si así lo considera conveniente? Podríamos esperar que ejerciera este
poder junto con una mutación que proporcionara al elefante un cerebro
adecuadamente mejorado para atender las necesidades de semejante alma.

Puede formularse un argumento exactamente análogo respecto de las
máquinas. Puede parecer diferente porque resulta más difícil de
«tragar», pero esto sólo significa que consideramos menos probable que
Dios juzgara apropiadas las circunstancias para concederles un alma.
Esas circunstancias serán discutidas en el resto de este artículo.

Al intentar construir tales máquinas no estaríamos usurpando
irreverentemente el poder divino de crear almas, del mismo modo que
tampoco lo hacemos al procrear hijos: en ambos casos seríamos
instrumentos de Su voluntad, proporcionando moradas para las almas que
Él crea.

Todo esto, sin embargo, es mera especulación. Los argumentos teológicos
no me impresionan demasiado, cualquiera que sea la tesis que pretendan
sostener. Con frecuencia han resultado insatisfactorios. En tiempos de
Galileo se sostuvo que ciertos pasajes bíblicos constituían una
refutación adecuada de la teoría copernicana. Con nuestros conocimientos
actuales, semejante argumento parece inútil; cuando esos conocimientos
no estaban disponibles, producía una impresión muy distinta.

### 6.2. La objeción de «la cabeza en la arena»

> Las consecuencias de que las máquinas pensaran serían demasiado
> terribles. Esperemos y creamos que no pueden hacerlo.

Este argumento rara vez se expresa de manera tan abierta, pero afecta a
la mayoría de quienes reflexionamos sobre la cuestión. Nos gusta creer
que el ser humano es, de algún modo sutil, superior al resto de la
creación. Mejor aún si puede demostrarse que es **necesariamente**
superior, pues entonces no existe peligro de que pierda su posición
dominante.

La popularidad del argumento teológico está claramente relacionada con
este sentimiento. Probablemente sea particularmente intenso entre los
intelectuales, porque valoran el poder del pensamiento más que otras
personas y están más inclinados a fundar en él su creencia en la
superioridad humana.

No considero que este argumento sea lo suficientemente sustancial como
para requerir una refutación. Sería más apropiado ofrecer consuelo;
quizá pueda encontrarse en la transmigración de las almas.

### 6.3. La objeción matemática

Existen varios resultados de la lógica matemática que pueden utilizarse
para demostrar que hay limitaciones en las capacidades de las máquinas
de estados discretos. El más conocido es el **teorema de Gödel** (1931),
que muestra que en todo sistema lógico suficientemente potente pueden
formularse enunciados que no pueden demostrarse ni refutarse dentro del
sistema, salvo quizá que el propio sistema sea inconsistente.

Existen otros resultados, semejantes en ciertos aspectos, debidos a
Church (1936), Kleene (1935), Rosser y Turing (1937). El resultado de
Turing es el más conveniente para nuestra discusión porque se refiere
directamente a máquinas; los demás sólo pueden emplearse mediante
argumentos comparativamente indirectos.

El resultado se refiere a un tipo de máquina que es esencialmente una
computadora digital de capacidad infinita. Afirma que existen ciertas
cosas que una máquina semejante no puede hacer. Si está preparada para
responder preguntas como en el juego de la imitación, habrá preguntas a
las que dará una respuesta equivocada o no responderá en absoluto, por
mucho tiempo que se le conceda.

Puede haber muchas preguntas de este tipo, y una pregunta que no pueda
ser respondida por una máquina puede ser respondida satisfactoriamente
por otra. Estamos suponiendo por ahora preguntas apropiadas para
respuestas «sí» o «no», y no preguntas como «¿Qué piensa de Picasso?».

Las preguntas que sabemos que las máquinas deben fallar tienen una forma
semejante a:

> «Considere la máquina especificada de la siguiente manera...
> ¿Responderá alguna vez "sí" esta máquina a alguna pregunta?»

Los puntos suspensivos se sustituyen por una descripción de una máquina
en alguna forma estándar. Cuando la máquina descrita mantiene cierta
relación comparativamente sencilla con la máquina interrogada, puede
demostrarse que la respuesta será equivocada o no llegará.

Se argumenta entonces que este resultado demuestra una incapacidad de
las máquinas a la que el intelecto humano no está sujeto.

La respuesta breve es que, aunque se ha establecido que existen
limitaciones para las capacidades de **cualquier máquina particular**,
simplemente se ha afirmado, sin prueba alguna, que el intelecto humano
no posee limitaciones semejantes.

No creo, sin embargo, que esta posición pueda descartarse tan
fácilmente. Cada vez que formulamos a una de estas máquinas la pregunta
crítica apropiada y ella da una respuesta definida, sabemos que la
respuesta debe ser incorrecta, lo que nos proporciona cierta sensación
de superioridad. ¿Es ilusoria? Sin duda es una sensación genuina, pero
no creo que debamos concederle demasiada importancia. Nosotros mismos
damos respuestas equivocadas con demasiada frecuencia como para
sentirnos muy satisfechos ante semejante evidencia de falibilidad de las
máquinas.

Además, nuestra superioridad sólo puede experimentarse en relación con
**esa máquina particular** sobre la que hemos obtenido nuestra pequeña
victoria. No se plantea la posibilidad de triunfar simultáneamente sobre
todas las máquinas. En resumen: puede haber personas más inteligentes
que una máquina determinada, pero también puede haber otras máquinas
todavía más inteligentes, y así sucesivamente.

### 6.4. El argumento de la conciencia

Este argumento fue expresado con mucha claridad por el profesor Geoffrey
Jefferson en su conferencia Lister de 1949. Su idea central es que no
podríamos aceptar que una máquina equivale a un cerebro hasta que
pudiera producir una obra ---por ejemplo, un soneto o un concierto--- a
causa de pensamientos y emociones realmente experimentados, y no
simplemente como consecuencia de una manipulación fortuita de símbolos;
tendría que saber, además, que la produjo. Según esta posición, ningún
mecanismo podría sentir genuinamente placer, tristeza, halago,
atracción, enojo o depresión.

Este argumento parece negar la validez de nuestra prueba. En su forma
más extrema, la única manera de estar seguros de que una máquina piensa
sería **ser la máquina y sentirse pensando**. Uno podría entonces
describir esas sensaciones al mundo, aunque nadie estaría obligado a
creerlas.

Pero, de acuerdo con el mismo criterio, la única forma de saber que otro
ser humano piensa sería ser esa persona concreta. Es, en efecto, el
punto de vista solipsista. Puede ser la posición lógicamente más
rigurosa, pero dificulta la comunicación de ideas: A puede creer «A
piensa, pero B no», mientras B cree «B piensa, pero A no». En lugar de
discutir permanentemente este punto, acostumbramos adoptar la convención
cortés de que todo el mundo piensa.

Estoy seguro de que el profesor Jefferson no desea adoptar una posición
solipsista extrema. Probablemente estaría dispuesto a aceptar el juego
de la imitación como prueba. Una modalidad semejante ---omitiendo al
jugador B--- se utiliza habitualmente en los exámenes *viva voce* para
determinar si alguien comprende realmente algo o simplemente lo ha
aprendido de memoria.

Consideremos parte de uno de esos interrogatorios:

**Interrogador:** En el primer verso de su soneto, «¿He de compararte
con un día de verano?», ¿no serviría igual o mejor «un día de
primavera»?\
**Testigo:** No tendría la métrica adecuada.\
**Interrogador:** ¿Y «un día de invierno»? Eso sí encajaría
métricamente.\
**Testigo:** Sí, pero nadie quiere ser comparado con un día de
invierno.\
**Interrogador:** ¿Diría usted que el señor Pickwick le recuerda a la
Navidad?\
**Testigo:** En cierto modo.\
**Interrogador:** Pero la Navidad ocurre en invierno, y no creo que al
señor Pickwick le molestara la comparación.\
**Testigo:** No creo que hable en serio. Por «un día de invierno» se
entiende un día de invierno típico, no uno especial como Navidad.

Y así sucesivamente. ¿Qué diría Jefferson si una máquina capaz de
escribir sonetos respondiera de esta manera durante el examen? No sé si
consideraría que la máquina está «señalizando artificialmente» esas
respuestas, pero si fueran tan satisfactorias y sostenidas como las
anteriores, no creo que pudiera describir el procedimiento como un mero
artificio sencillo.

En resumen, creo que la mayoría de quienes apoyan el argumento de la
conciencia podrían ser persuadidos de abandonarlo antes que verse
obligados a adoptar una posición solipsista. Probablemente estarían
entonces dispuestos a aceptar nuestra prueba.

No quiero dar la impresión de que considero que la conciencia carece de
misterio. Existe, por ejemplo, cierta paradoja relacionada con cualquier
intento de localizarla. Pero no creo que estos misterios tengan
necesariamente que resolverse antes de responder la cuestión que nos
ocupa.

### 6.5. Argumentos basados en diversas incapacidades

Estos argumentos adoptan la forma:

> «Admito que puede hacer que las máquinas realicen todas las cosas que
> ha mencionado, pero nunca conseguirá que una máquina haga X.»

Se han propuesto numerosas posibilidades para X: ser amable, ingeniosa,
bella o amistosa; tener iniciativa o sentido del humor; distinguir el
bien del mal; cometer errores; enamorarse; disfrutar de las fresas con
crema; hacer que alguien se enamore de ella; aprender de la experiencia;
utilizar correctamente las palabras; ser objeto de su propio
pensamiento; poseer tanta diversidad de comportamiento como una persona;
hacer algo verdaderamente nuevo.

Normalmente no se ofrece evidencia en favor de estas afirmaciones. Creo
que en su mayoría se basan en el principio de **inducción científica**.
Una persona ha visto miles de máquinas durante su vida y, a partir de
ellas, extrae ciertas conclusiones generales: son feas; cada una está
diseñada para un propósito muy limitado; cuando se necesita una
finalidad ligeramente distinta resultan inútiles; la variedad de
comportamiento de cada una es muy pequeña, etc. Naturalmente concluye
que éstas son propiedades necesarias de las máquinas en general.

Muchas de estas limitaciones están relacionadas con la reducida
capacidad de almacenamiento de la mayoría de las máquinas. Hace pocos
años, cuando apenas se había oído hablar de computadoras digitales,
mencionar sus propiedades sin explicar su construcción podía suscitar
una gran incredulidad. Presumiblemente esto se debía a una aplicación
semejante de la inducción científica.

Estas aplicaciones del principio son en gran medida inconscientes.
Cuando un niño que se ha quemado teme al fuego y lo evita, diría que
está aplicando inducción científica, aunque naturalmente su conducta
puede describirse de muchas otras maneras.

Las obras y costumbres humanas no parecen un material especialmente
apropiado para aplicar la inducción científica. Para obtener resultados
confiables habría que investigar una porción muy grande del
espacio-tiempo. De otro modo podríamos decidir ---como muchos niños
ingleses--- que todo el mundo habla inglés y que aprender francés es
absurdo.

Algunas de las incapacidades mencionadas merecen comentarios
particulares. La incapacidad de disfrutar de las fresas con crema puede
parecer frívola. Quizá pudiera construirse una máquina que disfrutara de
ese delicioso plato, aunque intentarlo sería absurdo. Lo importante es
que esta incapacidad contribuye a otras, como la dificultad para que
entre una persona y una máquina surja el mismo tipo de amistad que entre
dos personas.

La afirmación de que «las máquinas no pueden cometer errores» es
curiosa. Uno siente la tentación de responder: «¿Y son peores por eso?».
Pero intentemos comprender qué significa realmente la crítica.

En términos del juego de la imitación, podría sostenerse que el
interrogador distinguiría a la máquina planteándole una serie de
problemas aritméticos. La máquina quedaría desenmascarada por su
precisión mortal. La respuesta es sencilla: una máquina programada para
jugar no intentaría necesariamente dar respuestas correctas a esos
problemas. Introduciría deliberadamente errores destinados a confundir
al interrogador.

Sin embargo, existe aquí una confusión entre dos clases de error, que
podemos llamar **«errores de funcionamiento»** y **«errores de
conclusión»**.

Los errores de funcionamiento se deben a una falla mecánica o eléctrica
que hace que la máquina se comporte de manera distinta de aquella para
la que fue diseñada. En las discusiones filosóficas suele ignorarse la
posibilidad de tales errores; hablamos entonces de «máquinas
abstractas». Estas máquinas son ficciones matemáticas, no objetos
físicos, y por definición son incapaces de errores de funcionamiento. En
este sentido podemos afirmar verdaderamente que «las máquinas nunca
cometen errores».

Los errores de conclusión sólo aparecen cuando atribuimos significado a
las señales de salida. Una máquina puede imprimir ecuaciones matemáticas
o frases en castellano. Cuando imprime una proposición falsa decimos que
ha cometido un error de conclusión. No existe ninguna razón para
sostener que una máquina no puede cometer errores de esta clase. Podría
limitarse a imprimir repetidamente `0 = 1`. O, como ejemplo menos
perverso, podría disponer de algún método para extraer conclusiones por
inducción científica; debemos esperar que semejante método produzca
ocasionalmente resultados erróneos.

La afirmación de que una máquina no puede ser objeto de su propio
pensamiento sólo podría responderse plenamente demostrando que posee
pensamientos con algún objeto. Sin embargo, la expresión «objeto de las
operaciones de una máquina» parece tener algún significado. Si una
máquina intentara resolver la ecuación

$$
x^{2} - 40x - 11 = 0,
$$

nos sentiríamos inclinados a decir que esa ecuación forma parte del
objeto de sus operaciones en ese momento.

En este sentido, una máquina puede indudablemente ser su propio objeto.
Puede emplearse para ayudar a elaborar sus propios programas o para
predecir los efectos de modificaciones en su propia estructura.
Observando los resultados de su propio comportamiento puede modificar
sus programas para alcanzar algún objetivo con mayor eficacia. Éstas son
posibilidades del futuro cercano, no sueños utópicos.

La crítica de que una máquina no puede presentar una gran diversidad de
comportamiento equivale, en buena medida, a decir que no puede poseer
mucha capacidad de almacenamiento. Hasta hace relativamente poco, una
capacidad de apenas mil dígitos era muy poco frecuente.

Las críticas que estamos examinando suelen ser formas disfrazadas del
argumento de la conciencia. Cuando uno sostiene que una máquina puede
hacer alguna de estas cosas y describe el método que podría utilizar,
normalmente no produce una gran impresión. Se considera que el método
---sea cual sea, pues necesariamente debe ser mecánico--- es en cierto
modo demasiado vulgar.

### 6.6. La objeción de Lady Lovelace

Nuestra información más detallada sobre la Máquina Analítica de Babbage
procede de una memoria de **Lady Lovelace** (1842). Allí afirma, en
esencia, que la Máquina Analítica no pretende originar nada: puede hacer
aquello que sepamos ordenarle que haga.

Hartree (1949), al citarla, observa que esto no implica que sea
imposible construir equipos electrónicos que «piensen por sí mismos» o
que desarrollen, en términos biológicos, algo semejante a un reflejo
condicionado que sirva de base para el aprendizaje. Que esto sea posible
en principio es una cuestión estimulante sugerida por los desarrollos
recientes, aunque las máquinas construidas o proyectadas entonces no
parecían poseer esa propiedad.

Estoy completamente de acuerdo con Hartree. Obsérvese que no afirma que
las máquinas en cuestión carecieran de esa propiedad, sino que la
evidencia disponible para Lady Lovelace no la alentaba a creer que la
poseyeran.

Es perfectamente posible que, en cierto sentido, aquellas máquinas sí la
tuvieran. Supongamos que alguna máquina de estados discretos posee la
propiedad en cuestión. La Máquina Analítica era una computadora digital
universal; por tanto, si su capacidad de almacenamiento y su velocidad
hubieran sido adecuadas, mediante la programación apropiada habría
podido imitar a aquella máquina.

Probablemente este argumento no se les ocurrió ni a la condesa ni a
Babbage. En cualquier caso, no estaban obligados a afirmar todo lo que
podía afirmarse.

Volveremos sobre esta cuestión al tratar las máquinas que aprenden.

Una variante de la objeción de Lady Lovelace afirma que una máquina
**«nunca puede hacer nada verdaderamente nuevo»**. Podemos responder
provisionalmente con el proverbio: «No hay nada nuevo bajo el sol».
¿Quién puede estar seguro de que el «trabajo original» que ha realizado
no fue simplemente el crecimiento de una semilla plantada en él por la
enseñanza o el resultado de seguir principios generales bien conocidos?

Una versión mejor de la objeción afirma que una máquina nunca puede
**«sorprendernos»**. Éste es un desafío más directo y puede responderse
directamente: las máquinas me sorprenden con gran frecuencia.

Esto ocurre en gran parte porque no realizo los cálculos suficientes
para decidir qué debería esperar que hicieran; o, mejor dicho, porque
aunque haga algún cálculo, lo hago de manera apresurada y descuidada,
asumiendo riesgos. Naturalmente me equivoco con frecuencia y el
resultado me sorprende, pues para cuando termina el experimento ya he
olvidado las suposiciones que había realizado.

No espero que esta respuesta silencie al crítico. Probablemente dirá que
las sorpresas se deben a algún acto mental creativo de mi parte y no
constituyen mérito alguno de la máquina. Esto nos devuelve al argumento
de la conciencia y nos aleja de la idea de sorpresa.

Vale la pena señalar que apreciar algo como sorprendente requiere tanto
de un «acto mental creativo» cuando el acontecimiento sorprendente
procede de una persona como cuando procede de un libro, una máquina o
cualquier otra cosa.

La opinión de que las máquinas no pueden producir sorpresas se debe,
creo, a una falacia a la que filósofos y matemáticos son particularmente
propensos: la suposición de que, tan pronto como un hecho se presenta a
una mente, **todas sus consecuencias aparecen simultáneamente en ella**.
Es una suposición útil en muchas circunstancias, pero olvidamos con
demasiada facilidad que es falsa. Una consecuencia natural de ese olvido
es suponer que no existe mérito alguno en el simple desarrollo de las
consecuencias de ciertos datos y principios generales.

### 6.7. El argumento de la continuidad del sistema nervioso

El sistema nervioso ciertamente no es una máquina de estados discretos.
Un pequeño error en la información acerca de la intensidad de un impulso
nervioso que llega a una neurona puede producir una gran diferencia en
la intensidad del impulso saliente. Podría argumentarse que, siendo así,
no podemos esperar imitar el comportamiento del sistema nervioso
mediante un sistema de estados discretos.

Es verdad que una máquina de estados discretos debe ser diferente de una
máquina continua. Pero, si respetamos las condiciones del juego de la
imitación, el interrogador no podrá aprovechar esa diferencia.

La situación se vuelve más clara si consideramos una máquina continua
más sencilla, por ejemplo un **analizador diferencial**, una máquina no
discreta utilizada para ciertos tipos de cálculo. Algunos analizadores
proporcionan sus respuestas por escrito y, por tanto, pueden participar
en el juego.

Una computadora digital no podría predecir exactamente qué respuesta
produciría el analizador diferencial ante un problema, pero sí podría
proporcionar el tipo adecuado de respuesta. Por ejemplo, si se le
pidiera el valor de π ---aproximadamente 3,1416--- podría elegir
aleatoriamente entre 3,12; 3,13; 3,14; 3,15 y 3,16 con probabilidades
apropiadas. En tales circunstancias sería muy difícil para el
interrogador distinguir el analizador diferencial de la computadora
digital.

### 6.8. El argumento de la informalidad del comportamiento

No es posible producir un conjunto de reglas que pretenda describir qué
debe hacer una persona en **todas las circunstancias concebibles**.
Podríamos tener, por ejemplo, la regla de detenernos ante una luz roja y
avanzar ante una verde. ¿Pero qué ocurre si, debido a una falla, ambas
aparecen simultáneamente? Tal vez decidamos que lo más seguro es
detenernos. Pero esa decisión puede provocar posteriormente alguna
dificultad adicional.

Intentar proporcionar reglas de conducta que cubran todas las
eventualidades, incluso las relacionadas con semáforos, parece
imposible. Estoy de acuerdo con todo esto.

A partir de ello se argumenta que no podemos ser máquinas. Intentaré
reconstruir el argumento, aunque temo no hacerle justicia:

> «Si cada persona tuviera un conjunto definido de reglas de conducta
> mediante las cuales regulara su vida, no sería mejor que una máquina.
> Pero no existen tales reglas; por tanto, los seres humanos no pueden
> ser máquinas.»

El término medio no distribuido es evidente.

Probablemente exista una confusión entre **«reglas de conducta»** y
**«leyes del comportamiento»**. Por reglas de conducta entiendo
preceptos como «deténgase si ve una luz roja», sobre los cuales podemos
actuar y de los cuales podemos ser conscientes. Por leyes del
comportamiento entiendo leyes naturales aplicadas al cuerpo humano, como
«si lo pellizcan, gritará».

Si sustituimos en el argumento «leyes del comportamiento que regulan su
vida» por «reglas de conducta mediante las cuales regula su vida», el
problema lógico desaparece. Creemos no sólo que estar regulado por leyes
del comportamiento implica ser algún tipo de máquina ---aunque no
necesariamente una máquina de estados discretos---, sino también que ser
una máquina semejante implica estar regulado por tales leyes.

Sin embargo, no podemos convencernos tan fácilmente de la inexistencia
de leyes completas del comportamiento como de la inexistencia de reglas
completas de conducta. El único método que conocemos para descubrir esas
leyes es la observación científica, y no conocemos ninguna circunstancia
en la que pudiéramos afirmar justificadamente: «Hemos investigado lo
suficiente; tales leyes no existen».

Podemos mostrar con mayor fuerza por qué una afirmación semejante sería
injustificada. Supongamos que pudiéramos estar seguros de encontrar esas
leyes si existieran. Entonces, dada una máquina de estados discretos,
debería ser posible descubrir mediante observación lo suficiente acerca
de ella como para predecir su comportamiento futuro dentro de un tiempo
razonable, digamos mil años.

Pero no parece ser así. He preparado en la computadora de Manchester un
pequeño programa que utiliza sólo mil unidades de almacenamiento y que,
al recibir un número de dieciséis cifras, responde con otro en dos
segundos. Desafiaría a cualquiera a aprender de esas respuestas lo
suficiente acerca del programa como para poder predecir sus respuestas
ante valores aún no ensayados.

### 6.9. El argumento de la percepción extrasensorial

Supongo que el lector conoce la idea de **percepción extrasensorial
(PES)** y sus cuatro formas: telepatía, clarividencia, precognición y
psicocinesis. Estos fenómenos perturbadores parecen contradecir nuestras
ideas científicas habituales. ¡Cuánto nos gustaría desacreditarlos!
Desgraciadamente ---afirma Turing en el contexto científico de 1950---
la evidencia estadística, al menos para la telepatía, sería abrumadora.

Resulta muy difícil reorganizar nuestras ideas para acomodar estos
nuevos hechos. Una vez aceptados, no parece un paso demasiado grande
creer en fantasmas y otras entidades semejantes. La idea de que nuestros
cuerpos se mueven simplemente según las leyes conocidas de la física,
junto con otras todavía no descubiertas pero semejantes, sería una de
las primeras en desaparecer.

Este argumento me parece bastante fuerte. Puede responderse que muchas
teorías científicas continúan funcionando en la práctica pese a entrar
en conflicto con la PES y que, de hecho, podemos desenvolvernos
perfectamente si la olvidamos. Pero esto proporciona poco consuelo, pues
cabe temer que el pensamiento sea precisamente el tipo de fenómeno en el
que la PES pudiera resultar especialmente relevante.

Un argumento más específico podría formularse así. Juguemos al juego de
la imitación utilizando como testigos a un hombre con buenas capacidades
telepáticas y a una computadora digital. El interrogador puede formular
preguntas como: «¿De qué palo es la carta que tengo en la mano
derecha?». El hombre, mediante telepatía o clarividencia, responde
correctamente 130 veces sobre 400. La máquina sólo puede adivinar al
azar y quizá acierta 104 veces; por tanto, el interrogador consigue
identificar correctamente a los participantes.

Aquí aparece una posibilidad interesante. Supongamos que la computadora
digital contiene un generador de números aleatorios y lo utiliza para
decidir qué respuesta dar. El generador podría entonces quedar sujeto a
los poderes psicocinéticos del interrogador. Quizá la psicocinesis
hiciera que la máquina acertara más veces de las esperables según el
cálculo de probabilidades y el interrogador siguiera sin poder realizar
la identificación correcta. Por otra parte, mediante clarividencia quizá
pudiera identificarla sin formular pregunta alguna. Con la PES,
cualquier cosa podría ocurrir.

Si admitimos la telepatía, será necesario hacer más estricta nuestra
prueba. La situación sería análoga a aquella en la que el interrogador
hablara consigo mismo mientras uno de los competidores escuchara con el
oído pegado a la pared. Colocar a los participantes en una **«habitación
a prueba de telepatía»** satisfaría los requisitos.

## 7. Máquinas que aprenden

El lector habrá anticipado que no dispongo de argumentos positivos muy
convincentes para sostener mis opiniones. Si los tuviera, no habría
dedicado tanto esfuerzo a señalar las falacias de las posiciones
contrarias. Presentaré ahora la evidencia de la que dispongo.

Volvamos por un momento a la objeción de Lady Lovelace, según la cual la
máquina sólo puede hacer aquello que le ordenamos. Podría decirse que
una persona puede «inyectar» una idea en la máquina, que ésta responderá
hasta cierto punto y luego volverá a la quietud, como una cuerda de
piano golpeada por un martillo.

Otra analogía sería una pila atómica de tamaño inferior al crítico. Una
idea inyectada correspondería a un neutrón que entra en la pila desde el
exterior. Cada neutrón produciría una perturbación que finalmente se
extinguiría. Pero si el tamaño de la pila aumentara suficientemente, la
perturbación provocada por un neutrón entrante probablemente crecería
cada vez más hasta destruir toda la pila.

¿Existe un fenómeno correspondiente en las mentes? ¿Y en las máquinas?
Parece existir en la mente humana. La mayoría de las mentes parecen ser
**«subcríticas»**: una idea presentada a una mente semejante produce, en
promedio, menos de una idea como respuesta. Una pequeña proporción es
**supercrítica**: una idea presentada a una de ellas puede originar toda
una «teoría» compuesta por ideas secundarias, terciarias y más remotas.
Las mentes de los animales parecen ser claramente subcríticas. Siguiendo
esta analogía preguntamos:

> **¿Puede construirse una máquina que sea supercrítica?**

También resulta útil la analogía de la **piel de cebolla**. Al
considerar las funciones de la mente o del cerebro encontramos ciertas
operaciones que podemos explicar en términos puramente mecánicos.
Decimos entonces que eso no corresponde a la mente verdadera: es una
especie de capa que debemos retirar para encontrar la mente real. Pero
en lo que queda encontramos otra capa que también debe retirarse, y así
sucesivamente. Si continuamos de este modo, ¿llegamos alguna vez a la
«mente real» o terminamos encontrando una capa tras la cual no hay nada?
En este último caso, toda la mente sería mecánica, aunque no
necesariamente una máquina de estados discretos.

Estos dos últimos párrafos no pretenden ser argumentos convincentes.
Sería mejor describirlos como **«recitaciones destinadas a producir
creencia»**.

El único apoyo verdaderamente satisfactorio para la posición expresada
al comienzo de la sección 6 consistiría en esperar hasta el final del
siglo y realizar entonces el experimento descrito. Pero ¿qué podemos
decir mientras tanto? ¿Qué pasos debemos dar ahora para que el
experimento tenga éxito?

Como he explicado, el problema es principalmente de **programación**.
También deberán producirse avances de ingeniería, pero parece improbable
que éstos no lleguen a satisfacer las necesidades.

Las estimaciones de la capacidad de almacenamiento del cerebro varían
entre ($10^{10}$) y ($10^{15}$) dígitos binarios. Me inclino hacia los
valores inferiores y creo que sólo una fracción muy pequeña se utiliza
para las formas superiores de pensamiento. La mayor parte probablemente
se emplea en conservar impresiones visuales. Me sorprendería que hiciera
falta más de ($10^{9}$) para jugar satisfactoriamente al juego de la
imitación, al menos frente a un interrogador ciego. Como comparación,
Turing señala que la capacidad de la undécima edición de la
*Encyclopaedia Britannica* es aproximadamente ($2 \times 10^{9}$).

Una capacidad de almacenamiento de ($10^{7}$) sería una posibilidad muy
práctica incluso con las técnicas disponibles entonces. Probablemente
tampoco sea necesario aumentar la velocidad de operación de las
máquinas. Algunas partes de las máquinas modernas que pueden
considerarse análogas a células nerviosas trabajan aproximadamente mil
veces más rápido que éstas. Esto proporciona un «margen de seguridad»
capaz de compensar pérdidas de velocidad de diversos tipos.

Nuestro problema consiste, pues, en averiguar **cómo programar estas
máquinas para que jueguen**. A mi ritmo actual de trabajo produzco
alrededor de mil dígitos de programa por día; unos sesenta trabajadores,
trabajando continuamente durante cincuenta años, quizá podrían completar
la tarea, siempre que nada terminara en la papelera. Parece deseable un
método más rápido.

Al intentar imitar una mente humana adulta estamos obligados a pensar
detenidamente en el proceso que la llevó a su estado actual. Podemos
distinguir tres componentes:

1.  El estado inicial de la mente, por ejemplo al nacer.
2.  La educación a la que ha sido sometida.
3.  Otras experiencias, no clasificadas como educación, a las que ha
    sido sometida.

En lugar de intentar producir un programa que simule la mente adulta,
¿por qué no intentar producir uno que simule **la mente de un niño**? Si
después se lo sometiera a un proceso educativo apropiado, obtendríamos
el cerebro adulto.

Presumiblemente, el cerebro infantil se parece a un cuaderno recién
comprado: poco mecanismo y muchas hojas en blanco. Desde nuestro punto
de vista, mecanismo y escritura son casi sinónimos. Nuestra esperanza es
que haya tan poco mecanismo en el cerebro infantil que algo semejante
pueda programarse fácilmente. Como primera aproximación, podemos suponer
que la cantidad de trabajo requerida para educarlo será aproximadamente
la misma que para un niño humano.

Así hemos dividido el problema en dos partes estrechamente relacionadas:

-   **el programa-niño**;
-   **el proceso educativo**.

No podemos esperar encontrar una buena máquina-niño en el primer
intento. Debemos experimentar enseñando a una máquina y observar qué tan
bien aprende; después probar otra y comprobar si es mejor o peor.

Existe una conexión evidente entre este proceso y la evolución:

  Proceso en la máquina-niño      Proceso evolutivo
  ------------------------------- ----------------------
  Estructura de la máquina-niño   Material hereditario
  Cambios en la máquina-niño      Mutaciones
  Juicio del experimentador       Selección natural

Podemos esperar, sin embargo, que este proceso sea más rápido que la
evolución. La supervivencia del más apto es un método lento para medir
ventajas. El experimentador, mediante el ejercicio de la inteligencia,
debería poder acelerarlo. Igualmente importante es que no está limitado
a mutaciones aleatorias. Si puede localizar la causa de una debilidad,
probablemente pueda imaginar qué clase de mutación la mejoraría.

No será posible aplicar exactamente el mismo proceso educativo a la
máquina que a un niño normal. Por ejemplo, quizá no tenga piernas y no
pueda pedírsele que vaya a llenar el cubo de carbón. Tal vez tampoco
tenga ojos. Pero, por bien que la ingeniería pudiera superar estas
deficiencias, no podríamos enviar a la criatura a la escuela sin que los
demás niños se burlaran excesivamente de ella. Tendrá que recibir
enseñanza particular.

No debemos preocuparnos demasiado por las piernas, los ojos, etc. El
ejemplo de Helen Keller demuestra que la educación puede producirse
siempre que exista algún medio de comunicación bidireccional entre
maestro y alumno.

Normalmente asociamos **castigos y recompensas** con el proceso de
enseñanza. Algunas máquinas-niño sencillas pueden construirse o
programarse según este principio. La máquina debe estar construida de
modo que los acontecimientos inmediatamente anteriores a una señal de
castigo tengan menor probabilidad de repetirse, mientras que una señal
de recompensa aumente la probabilidad de repetición de los
acontecimientos que la precedieron.

Estas definiciones no presuponen ningún sentimiento por parte de la
máquina. He realizado algunos experimentos con una máquina-niño de este
tipo y conseguí enseñarle unas pocas cosas, aunque el método de
enseñanza era demasiado poco ortodoxo como para considerar el
experimento realmente satisfactorio.

El empleo de castigos y recompensas sólo puede constituir, en el mejor
de los casos, una parte del proceso educativo. Si el maestro no dispone
de ningún otro medio de comunicación, la cantidad de información que
puede llegar al alumno no supera aproximadamente el número total de
recompensas y castigos aplicados.

Cuando un niño hubiera aprendido a recitar «Casabianca» utilizando
únicamente una técnica de «veinte preguntas» en la que cada «NO»
adoptara la forma de un golpe, probablemente estaría bastante dolorido.
Por tanto, necesitamos otros canales de comunicación **«no
emocionales»**.

Si éstos están disponibles, es posible enseñar a una máquina, mediante
recompensas y castigos, a obedecer órdenes dadas en algún lenguaje, por
ejemplo un lenguaje simbólico. Las órdenes se transmiten a través de
esos canales no emocionales y el uso del lenguaje reduce enormemente el
número de castigos y recompensas necesarios.

Las opiniones pueden variar respecto de la complejidad apropiada para
una máquina-niño. Podríamos intentar hacerla tan simple como fuera
compatible con los principios generales. Alternativamente, podríamos
incorporar un sistema completo de inferencia lógica.

En este último caso, la memoria estaría ocupada en gran medida por
definiciones y proposiciones. Las proposiciones podrían poseer distintos
estados: hechos bien establecidos, conjeturas, teoremas matemáticamente
demostrados, afirmaciones dadas por una autoridad, expresiones con forma
lógica de proposición pero sin valor de creencia, etc.

Ciertas proposiciones podrían describirse como **«imperativos»**. La
máquina debería construirse de tal manera que, en cuanto un imperativo
fuera clasificado como «bien establecido», se produjera automáticamente
la acción correspondiente.

Supongamos que el maestro dice a la máquina: «Haz ahora tus deberes».
Esto puede hacer que «El maestro dice "Haz ahora tus deberes"» quede
incluido entre los hechos bien establecidos. Otro hecho podría ser «Todo
lo que dice el maestro es verdadero». La combinación de ambos podría
llevar finalmente a que el imperativo «Haz ahora tus deberes» se
incluyera entre los hechos bien establecidos y, debido a la construcción
de la máquina, los deberes comenzarían efectivamente.

Los procesos de inferencia utilizados por la máquina no necesitan
satisfacer a los lógicos más exigentes. Podría no existir, por ejemplo,
una jerarquía de tipos. Pero eso no significa necesariamente que se
produzcan falacias de tipos, del mismo modo que no estamos obligados a
caer por un precipicio simplemente porque carezca de valla.

Imperativos adecuados, expresados dentro del sistema y no como parte de
sus reglas, como «No utilices una clase salvo que sea subclase de otra
mencionada por el maestro», pueden producir un efecto semejante a «No te
acerques demasiado al borde».

Los imperativos que puede obedecer una máquina sin extremidades serán
necesariamente de carácter bastante intelectual. Entre los más
importantes estarán los que regulen el orden en que deben aplicarse las
reglas del sistema lógico.

En cada etapa del uso de un sistema lógico existe un número muy grande
de pasos alternativos permitidos por las reglas. Estas elecciones marcan
la diferencia entre un razonador brillante y uno mediocre, no entre uno
correcto y uno falaz. Las proposiciones que conducen a imperativos de
esta clase podrían ser, por ejemplo: «Cuando se mencione a Sócrates,
utilice el silogismo en Barbara» o «Si se ha demostrado que un método es
más rápido que otro, no utilice el método más lento». Algunos de estos
imperativos podrían proceder de una autoridad, pero otros podrían ser
producidos por la propia máquina, por ejemplo mediante inducción
científica.

La idea de una **máquina que aprende** puede parecer paradójica. ¿Cómo
pueden cambiar las reglas de funcionamiento de la máquina? Se supone que
deberían describir completamente cómo reaccionará cualquiera que sea su
historia y cualesquiera cambios que experimente; por tanto, las reglas
serían invariantes en el tiempo.

Esto es correcto. La explicación de la paradoja es que las reglas que
cambian durante el aprendizaje son de una clase menos pretenciosa: sólo
reclaman una validez efímera. El lector puede establecer una analogía
con la Constitución de los Estados Unidos.

Una característica importante de una máquina que aprende es que su
maestro ignorará a menudo en gran medida qué ocurre exactamente en su
interior, aunque todavía pueda predecir hasta cierto punto el
comportamiento de su alumno. Esto debería ser especialmente cierto
durante las etapas posteriores de la educación de una máquina derivada
de un diseño de máquina-niño bien probado.

Esto contrasta claramente con el procedimiento normal al utilizar una
máquina para efectuar cálculos, donde el objetivo consiste en poseer en
cada momento una imagen mental clara del estado de la máquina. Incluso
entonces este objetivo sólo se alcanza con dificultad.

Frente a esto, la afirmación de que **«la máquina sólo puede hacer
aquello que sabemos ordenarle que haga»** resulta extraña. La mayoría de
los programas que podemos introducir en una máquina harán que ésta
realice algo cuyo sentido no podemos comprender plenamente, o que
consideramos comportamiento completamente aleatorio.

El comportamiento inteligente consiste presumiblemente en apartarse del
comportamiento completamente disciplinado propio del cálculo, pero sólo
en una medida relativamente pequeña: no hasta el punto de producir
comportamiento aleatorio o ciclos repetitivos carentes de finalidad.

Otra consecuencia importante de preparar a nuestra máquina para
participar en el juego de la imitación mediante enseñanza y aprendizaje
es que la **«falibilidad humana»** probablemente aparecerá de una manera
bastante natural, sin necesidad de entrenamiento especial. Los procesos
aprendidos no producen una certeza del cien por ciento; si lo hicieran,
no podrían desaprenderse.

Probablemente sea conveniente incluir un **elemento aleatorio** en una
máquina que aprende. La aleatoriedad resulta útil cuando buscamos una
solución a un problema.

Supongamos, por ejemplo, que queremos encontrar un número entre 50 y 200
que sea igual al cuadrado de la suma de sus dígitos. Podríamos comenzar
por 51, después probar 52 y continuar hasta encontrar uno que funcione.
Como alternativa, podríamos elegir números al azar hasta hallar uno
adecuado.

El método aleatorio tiene la ventaja de que no necesitamos llevar un
registro de los valores ya probados, aunque presenta la desventaja de
que podemos probar dos veces el mismo valor. Esto no es demasiado
importante si existen varias soluciones. El método sistemático tiene la
desventaja de que puede haber un bloque enorme sin ninguna solución en
la región que debe investigarse primero.

Ahora bien, el proceso de aprendizaje puede considerarse una búsqueda de
una forma de comportamiento que satisfaga al maestro ---o algún otro
criterio---. Puesto que probablemente existe un número muy grande de
soluciones satisfactorias, el método aleatorio parece preferible al
sistemático.

Obsérvese que también se utiliza en el proceso análogo de la
**evolución**. Allí el método sistemático ni siquiera es posible. ¿Cómo
podríamos llevar un registro de todas las combinaciones genéticas ya
ensayadas para evitar repetirlas?

Podemos esperar que las máquinas lleguen finalmente a competir con los
seres humanos en todos los campos puramente intelectuales. Pero ¿cuáles
son los mejores para comenzar? Incluso esto es difícil de decidir.

Muchas personas creen que lo mejor sería comenzar por una actividad muy
abstracta, como jugar al ajedrez. También puede sostenerse que conviene
dotar a la máquina de los mejores órganos sensoriales que el dinero
pueda comprar y enseñarle después a comprender y hablar inglés. Este
proceso podría seguir la educación normal de un niño: se señalarían
objetos, se les darían nombres, etc.

Una vez más, no sé cuál es la respuesta correcta, pero creo que deberían
intentarse ambos enfoques.

> **«Sólo podemos ver una corta distancia hacia adelante, pero podemos
> ver que allí hay mucho por hacer.»**
