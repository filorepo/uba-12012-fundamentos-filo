



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">1</strong></p>



# 4 Conexionismo y sistemas dinámicos \*

Mariela Destéfano Abel Wajnerman Paz

En este capítulo presentaremos dos enfoques alternativos al cognitivismo clásico: conexionismo y sistemas dinámicos. El conexionismo consiste en una pluralidad de orientaciones computacionales que están inspiradas en las propiedades de las redes neuronales del cerebro. El enfoque dinámico nuclea modelos cognitivos que enfatizan factores como la temporalidad de los procesos. Ambas propuestas constituyen una alternativa al enfoque clásico, dado que proponen tipos de procesamiento diferentes a la clásica manipulación algorítmica de símbolos discretos. Aunque pueden ser analizados separadamente, ambos están estrechamente relacionados en la medida en que muchos modelos resultan de la combinación de herramientas conexionistas y dinámicas. Si bien mencionaremos modelos híbridos, no nos ocuparemos de ellos de manera exhaustiva.

En la primera parte del capítulo caracterizaremos las propiedades centrales de los modelos conexionistas (sección 4.1.), ejemplificándolas con el conocido modelo de adquisición de verbos en tiempo pasado de Rumelhart y McClelland (sección 4.1.1.). Discutiremos cuestiones filosóficas en torno a estos modelos (sección 4.1.2.), en particular, abordaremos en qué sentido involucran representaciones distribuidas y procesos en paralelo (sección 4.I.2.I.) así como también cuestiones referentes al fenómeno de la sistematicidad (sección 4.I.2.2.) y el nivel de la explicación en el que se formulan (sección 4.I.2.3.). En la segunda parte introduciremos los componentes centrales de un modelo

<sup>\*</sup> Para citar este capítulo: <https://d0i.0rg/10.51573/Andes.9789587985191.9789587985207.4>



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">2</strong></p>



dinámico (sección 4.2.1.) y algunos ejemplos paradigmáticos (sección 4.2.I.2.). Consideraremos básicamente dos cuestiones conceptuales en torno a su relación con el enfoque clásico: los límites y las ventajas computacionales de los sistemas dinámicos (secciones 4.2.2.1. y 4.2.2.2.) y la cuestión de si alguna noción de representación puede desempeñar un rol sustantivo en este enfoque (secciones 4.2.2.3., 4.2.2.4. y 4.2.2.5.)

#### 4.1. Conexionismo

En los años ochenta toma auge el conexionismo, cuyo objetivo es ofrecer modelos computacionales cognitivos que tengan mayor plausibilidad biológica en el sentido de que estén "inspirados" en las propiedades del cerebro (McClelland, Rumelhart y Hinton 1986). En vista de esto, los modelos conexionistas explican ciertas capacidades cognitivas a partir de redes neuronales. En tanto que dejan de lado la idea de que la cognición tiene las propiedades de la computación digital, prescinden de los elementos simbólicos de la computación clásica (capítulo 3) e incorporan, en cambio, unidades de procesamiento que se asemejan en algunos aspectos a las neuronas (Bermúdez 2014; Berkeley 2019).

McCulloch y Pitts (1943) fueron los primeros investigadores que conectaron la explicación de las capacidades cognitivas con el estudio matemático de las redes neuronales. Si bien el estudio matemático de las redes que utilizan técnicas biofísicas es anterior (Rashevsky 1938,1940), estos autores fueron los primeros en sugerir que la actividad de ciertas redes neuronales es útil para la explicación de fenómenos cognitivos. Aunque McCulloch y Pitts proponen redes neuronales idealizadas, las idealizaciones de su modelo fueron el producto de tomar en consideración evidencia neurofisiológica del cerebro (Piccinini 2012). A diferencia, muchos años después, el conexionismo centró la fuente evidencial de sus modelos en los datos psicológicos propios de la psicología del procesamiento de la información. Los modelos cognitivos así concebidos parecían ser especialmente exitosos en la explicación de capacidades como la percepción de objetos, el control motor, la memoria implícita, el aprendizaje, la percepción del lenguaje, la adquisición del lenguaje y el razonamiento estadístico, entre otras (McClelland; Rumelhart y Hinton 1986).

En un sentido general, que en el apartado siguiente veremos con mayor especificación, una red neuronal consiste en un conjunto de nodos o neuronas interconectadas que funcionan como unidades de procesamiento, y mantienen conexiones de excitación e inhibición entre sí. Cada nodo recibe señales de entrada y genera señales de salida en función del total de señales que recibió y el estado actual de la red. Desde el punto de vista de la arquitectura, los nodos se organizan en tres niveles: unidades de entrada, unidades de salida



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">3</strong></p>



y unidades ocultas que intermedian entre las anteriores. Las unidades de entrada reciben los *inputs* desde fuera de un sistema estudiado, las unidades de salida envían señales fuera del sistema y las unidades ocultas, cuyos *inputs* y *outputs* son internos al sistema, contribuyen a la propagación de la actividad del sistema (Skidelsky 2016). Si la red neuronal modelara el sistema nervioso humano en su totalidad, los nodos de entrada serían las neuronas sensoriales, los nodos de salida serían las neuronas motoras y los nodos ocultos serían el resto de las neuronas (Churchland 2007; Banan, Ridwan y Adisaputera 2020).

# *4.1.1. Modelos de redes neuronales: aprendizaje del tiempo pasado en inglés*

Rumelhart y McClelland (1986) ofrecieron un modelo pionero en la explicación conexionista de la adquisición de los verbos en tiempo pasado. Desde la psicolingüística suele aceptarse que los niños, antes de adquirir y utilizar correctamente las formas verbales mástempranas (e. *g., got,gave),* pasan por un estadio de sobrerregularización en el que tanto los primeros verbos aprendidos como las nuevas formas verbales regulares e irregulares son regularizados. En el idioma inglés esto significa que los niños utilizan de manera generalizada el sufijo *ed* para cualquier verbo en tiempo pasado. Esta etapa culmina con el uso correcto de las formas verbales.

El modelo de Rumelhart y McCleland no presenta un procesador lingüístico que extraiga el tiempo pasado de los verbos a partir de la exposición a oraciones de la vida cotidiana. Para dar cuenta de la adquisición del tiempo pasado, el modelo se limita a relacionar la estructura fonológica de la raíz de un verbo, que constituye el *input,* con la estructura fonológica del tiempo pasado, que es el *output.* El procesamiento de la información que conecta la raíz verbal (como *input)* con el tiempo pasado (como *output)* se organiza en una serie de nodos interconectados, y cada uno de ellos se corresponde con un rasgo fonológico particular. Estas unidades de procesamiento toman el nombre de rasgos Wickel y tienen la particularidad de codificar información fonológica sensible al contexto de aparición en la palabra (Wickelgren 1969). Cada nodo captura la posición de un rasgo en una secuencia de tres rasgos consecutivos. Por ejemplo, /n/ como fonema inicial, /n/ como fonema central o /n/ como fonema final. El objetivo de incorporar este tipo de unidades de procesamiento es permitir mayor detalle en la diferenciación de la forma fonética de las raíces verbales para facilitar la asociación con la forma pasada.

Como sucede en toda red conexionista, los nodos al conectarse con los demás tienen la posibilidad de activarse. La activación de las unidades de entrada se cuantifica con valores que se determinan en el diseño inicial del 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">4</strong></p>



sistema. La activación de los nodos en este modelo es discreta debido a que adopta un valor numérico binario de o (cuando el nodo no se activa) y i (cuando el nodo se activa). Otros modelos adoptan valores continuos de activación tomando cualquier número real como valor de activación (McClelland, Rumelhart y Hinton 1986). Suele caracterizarse matemáticamente la activación de los nodos a través de una variable, que representa su valor de activación, y una constante, que representa el umbral de activación particular que tiene esa unidad. El valor de activación de una unidad se calcula por la función activación que asigna un *output* de la actividad del nodo en función de los *inputs* totales que recibe (Bermúdez 2014). Las funciones de activación pueden ser de distinto tipo (e. *g.,* lineal, de umbral lineal, sigmoidea, de umbral binario), pero todas tienen en común que la activación resulta de la adición de los valores de las unidades *inputs.*

Si la suma total de los *inputs* excede el umbral del nodo que es afectado, entonces el nodo se activa y dicha activación se propaga hacia los otros con los que está conectado. En este modelo, la propagación es *feedforward* en el sentido de que el flujo de la activación va de los *inputs* a los *outputs* sin dar la posibilidad de que la activación se propague en sentido inverso. Otra manera de entender la propagación es la que muestran las redes recurrentes, que presentan retroalimentación en el transcurso del procesamiento. Las redes recurrentes son más difíciles de abordar matemáticamente, pero son importantes para modelar capacidades como la memoria, entre otras (Elman 1991).

La activación de los nodos se propaga hacia los otros generando un patrón de conectividad. Las conexiones tienen un peso o número que determina la cantidad de efecto que un nodo tiene sobre otro. En este sentido, los patrones de activación de una red están determinados por los pesos de las conexiones entre sus unidades. Los pesos pueden ser números positivos o negativos en el sentido que, dado el nivel de activación de una unidad y los pesos de sus conexiones con las otras unidades, dicha unidad puede excitar o inhibir a las demás. El hecho de que un nodo inhiba a los otros con los que está conectado puede entenderse en términos de una sustracción de la activación (McLaughlin 1993)- Los patrones de conectividad son importantes porque determinan qué representa la red a través de la activación simultánea de determinados nodos. En este modelo, el patrón de conectividad distribuido en la red que hay entre ciertos rasgos Wickel (e. *g., Id* como fonema inicial, /o/ como fonema central y /m/ como fonema final) determinan que la red represente las secuencias fonológicas de las raíces verbales (e. *g.,* /com/). En este modelo, las raíces verbales, así como también las formas pasadas, se representan por un patrón de conexión de unidades de rasgos.

El modelo de Rumelhart y McCleland se presenta bajo la modalidad de una red de patrones de asociación. Los patrones de asociación establecen las 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">5</strong></p>



correlaciones que hay entre el patrón de conectividad de un conjunto de unidades con el patrón de conectividad de otro conjunto de unidades (McClelland, Rumelhart y Hinton 1986). Por ejemplo, el patrón de activación del conjunto de nodos que dan lugar a la raíz /com/ se asociaría con el patrón de activación que subyace a la forma pasada /carne/. Ahora bien, ¿cómo generar los patrones correctos de asociación que van de la raíz del verbo a su forma pasada correspondiente? Alterar los pesos de las conexiones permitiría que ciertos patrones de conexiones se correlacionen con otros. Aunque los valores de activación de los nodos se mantienen estables es posible modificar los pesos de las conexiones por medio de reglas de aprendizaje. Diferentes reglas de aprendizaje se han propuesto para ajustarlos pesos. En este modelo, los patrones de conexión se modificaron según el procedimiento de convergencia del perceptrón de Rosenblatt (1962). Rosenblatt buscaba una regla de aprendizaje que permitiera configurar los pesos iniciales en vistas de que una red resuelva determinado problema. En este contexto resolver un problema consiste en producir el *output* correcto en relación con determinado *input.*

El procedimiento de convergencia del perceptrón es un algoritmo supervisado que concibe el aprendizaje como un proceso progresivo de reducción del error. En este proceso de reducción del error primero se comparan los *outputs* que de hecho se activan en la red con los que se consideran correctos. Cuando el patrón de activación de la red coincide con el patrón de activación esperado, entonces no se hace ninguna modificación al sistema. Los ajustes en los pesos son necesarios cuando no existe esta coincidencia. Por ejemplo, si el *output* computado tiene un valor o cuando debería tener valor 1, entonces se aumentan las probabilidades de que los nodos que configuran el *output* estén más activos en relación al *input.* Para esto se incrementan los pesos de las unidades correspondientes al patrón de activación del *output.* Al mismo tiempo se reduce el umbral de activación de estas unidades. Si el *output* computado tiene un valor 1 en lugar del valor esperado o, entonces se disminuyen las probabilidades de que los nodos del *output* estén activos cuando se presenta el *input.* En este caso, se reducen los valores de los pesos, así como también se aumenta el umbral de activación de ciertas unidades. Este método de aprendizaje requiere numerosas repeticiones para ajustar pesos hasta que la red aprende a producir el *output* deseado aún con *inputs* que son nuevos.

Una de las ventajas de la red neuronal de Rumelhart y McCleland es que extrae correctamente el tiempo pasado de verbos regulares e irregulares, así como también responde adecuadamente a nuevos verbos. Luego de un exhaustivo periodo de entrenamiento en el cual a la red se le presentaron numerosos verbos regulares e irregulares de alta frecuencia, esta logró identificar exitosamente la forma pasada de verbos regulares e irregulares a los que no había sido expuesta. Lo interesante es que la red pasó por las mismas etapas de 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">6</strong></p>



adquisición verbal que se ha observado en los niños, es decir que reprodujo el fenómeno de sobrerregularización en una instancia determinada del entrenamiento. Esto llevó al optimismo respecto del uso de las redes neuronales para la explicación de la adquisición del lenguaje.

Sin embargo, Pinker y Prince (1988) han remarcado las limitaciones de este modelo conexionista. Han ofrecido críticas metodológicas, sosteniendo que en el periodo de entrenamiento la red fue expuesta mayormente a verbos regulares. También han ofrecido críticas conceptuales relativas a la dificultad que tienen las redes neuronales para extraer las reglas generales que rigen la adquisición de formas verbales pasadas. Frente a esto, Rumelhart y McClelland sostienen que la actividad de la red conexionista que proponen sigue las reglas generales de adquisición verbal aun cuando dichas reglas no se representen de manera explícita en ninguna parte del mecanismo.

# *4.1.2. Cuestiones filosóficas sobre las redes conexionistas*

## 4.1.2.1. Representaciones y procesos en una red conexionista

Los modelos conexionistas, al igual que los clásicos, postulan representaciones mentales con el objetivo de explicar capacidades cognitivas. Existen modelos que asumen la idea de que cada representación se identifica localmente con un nodo de la red (Rowlands 1994). McClelland y Rumelhart (1981) han propuesto un modelo en el que cada unidad de la red representa un rasgo, letra o palabra. Por ejemplo, un nodo representa la letra L, otro nodo representa la letra Z y así sucesivamente. En este caso, puede decirse que la red cuenta con representaciones atómicas tal como sucede en el enfoque clásico. Sin embargo, esta no es la manera usual en la que las redes representan la información. Tampoco es una opción biológicamente realista dado que, si se asimilan los nodos de una red artificial con las neuronas del sistema nervioso, son contadas las neuronas que representan propiedades de manera puntualizada (Buckner y Garson 2019).

En general, los modelos conexionistas presentan de manera diferente las propiedadesrepresentacionales de una red. La particularidad que tienen las representaciones conexionistas es que consisten en patrones distribuidos de activación de un conjunto de unidades. Son los patrones de activación de ciertas unidades los que capturan lo que el sistema representa en un tiempo *t.* Estas representacionesson vectores en el sentido de que se especifican por *N*números reales que representan el patrón de activación de un conjunto de unidades de procesamiento. Cada elemento numérico del vector es la activación de un nodo en un tiempo *t.* Pueden distinguirse dos tipos de esquemas de representaciones 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">7</strong></p>



distribuidas. Por un lado, las representaciones localmente distribuidas. Supóngase que para representar la letra L el modelo emplea dos unidades de activación: una que es sensible a la forma | y otra que es sensible a \_ . Este esquema es localmente distribuido debido a que la representación de L siempre se encuentra en el par de unidades designadas y cuando estas unidades se activan detectan los rasgos L. Por otro lado, están las representacionestotalmente distribuidas. En este caso, no hay nodos particularmente destinados para la representación de rasgos específicos. En un esquema totalmente distribuido no habría unidades dedicadas especialmente a la detección de la letra L. Los nodos que se activan frente a las formas | y \_ también se activarían frente al reconocimiento de letras como F o Z. La distinción entre representaciones localmente distribuidas y totalmente distribuidas pone en evidencia que la distinción localizado-distribuido es una cuestión de grado (Rowlands 1994).

En el modelo de Rumelhart y McCleland presentado, las raíces verbales y las formas pasadas de los verbos se representan de manera distribuida a través de vectores que especifican patrones de activación de rasgos Wickel. La postulación de representaciones distribuidas parece tener ventajas para explicar cómo se establecen generalizaciones automáticas frente a nuevas situaciones, y cómo se modifica la conducta en un ambiente cambiante, entre otras (Hinton, McClelland y Rumelhart 1986). Asimismo, una ventaja de las arquitecturas que incorporan este tipo de representaciones es que, por ejemplo, en caso de sobrecarga o destrucción parcial de los nodos de la red, los vectores parecen preservar información, algo que no sucede en el caso de que haya algún tipo de degradación en una arquitectura clásica. Aun así, las representaciones distribuidas plantean nuevos interrogantes que no son fáciles de responder, por ejemplo, cuál es el tipo de vehículo que deberían tener (Shea 2007).

Las representaciones conexionistas se asemejan a las representaciones clásicas complejas en tanto que tienen estructura constitutiva y contenido semántico (Macdonald 1995; Buckner 2018). Siguiendo el ejemplo de Smolensky (1988), "taza de café" puede representarse de manera distribuida teniendo una estructura constitutiva que surge del patrón de activación de los nodos correspondientes con los "microrrasgos" de la descripción de una taza conteniendo café. Estos nodos excitados aluden a microrrasgos como "líquido marrón contactando porcelana", "olor a quemado", "líquido caliente", entre otros. Los microrrasgos son los que generan la estructura constitutiva de la representación compleja "taza de café". Asimismo, el estado del sistema que representa taza de café tiene contenido semántico en elsentido de tener tales y tales nodos excitados. El contenido de una representación distribuida se extrae de la activación de cierto conjunto de unidades de procesamiento, lo cual indica que la valuación semántica de la red radica en sus patrones de conectividad.

Aunque las representaciones distribuidas tengan estructura constitutiva y contenido semántico difieren de las representaciones clásicas complejas en 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">8</strong></p>



aspectos fundamentales. Primero, son representaciones que no tienen estructura sintáctica, ya que sus constituyentes no son independientes del contexto. Pues una representación sintácticamente estructurada demanda la composición de partes que sean semántica y sintácticamente estables. Esto no sucede en el caso de las representaciones conexionistas. En el ejemplo de "taza de café", la representación "café" es dependiente del contexto en el sentido de que tendrá determinados microrrasgos que dependen de que esta se extraiga de "taza de café" (Pylyshyn 1984). Por ejemplo, "líquido marrón contactando porcelana" sería un microrrasgo que se activaría considerando a café en el contexto de que se sirve en una taza. En un contexto en el que "café" se extrae de "vaso con café", tendría un microrrasgo distinto, como "líquido marrón contactando vidrio".

Otra razón por la que las representaciones distribuidas no tienen una estructura sintáctica es porque carecen de lo que Fodor (2008) denomina "constituyentes canónicos". En tanto canónicos, los constituyentes sintácticos no son arbitrarios debido a que la descomposición de la representación compleja a la que pertenecen siempre arroja los mismos componentes simples. Por ejemplo, en la representación lingüística "Juan ama a María", el ejercicio de descomposición siempre arroja *Juan, María* y *ama a María* como partes canónicas (Fodor 2008). Si la representación compleja pudiese descomponerse en partes arbitrarias, elementos como *Juan ama* o *Juan...María* podrían ser sus constituyentes. Esto esjustamente lo que sucede con la representación distribuida de "Juan ama a María". Siguiendo el análisis conexionista de Hinton, según el cual la estructura constitutiva de una representación está compuesta de microrrasgos, Fodor y Phylyshyn (1988) han propuesto la siguiente estructura de microrrasgos de "Juan ama a María": *{+Juan-sujeto; +ama-, Melaría-objeto}.* Este conjunto admite la formación arbitraria de subconjuntos como *{+Juan-sujeto-, +ama},* o *{+ama; +María-objeto},* reagrupaciones de microrrasgos que no podrían tener lugar si fueran constituyentes canónicos.

En segundo lugar, la estructura constitutiva de las representaciones distribuidas no tiene ningún rol causal en el procesamiento de la información. En el enfoque clásico, las transiciones de estados de una máquina (a la Turing) están causalmente determinadas por la estructura de las representaciones simples y complejas (Fodor y Pylyshyn 1988). La alteración de la estructura constitutiva de una representación compleja tiene un efecto causal diferencial en el comportamiento de la máquina. En cambio, las representaciones distribuidas con estructura de microrrasgos no parecen tener ningún rol causal computacional en la red. Las operaciones de un sistema conexionista no se ven afectadas por una alteración en los patrones de activación que den lugar a una representación con estructura constitutiva distinta. Si bien estas representaciones tienen un rol en la comprensión de cómo se comporta el sistema, no determinan



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">9</strong></p>



causalmente las operaciones de la red. Mientras que en el cognitivismo clásico las representaciones tienen tanto propiedades semánticas como rol causal, en el conexionismo no son las representaciones *(i. e.,* patrones de activación) las que tienen rol causal, dado que la causalidad está en el nivel subsimbólico de los nodos.

Por último, el contenido semántico de las representaciones distribuidas difiere del de las clásicas porque el contenido de las primeras es asociativo a diferencia del contenido de las segundas que es absoluto (Haugeland 1991). El contenido de las primeras es asociativo debido a que identifica una propiedad/ relación/individuo en el mundo a la luz de las relaciones de semejanza que tienen ciertas representaciones entre sí. Por ejemplo, "taza de café" identifica una taza de café en el mundo porque se establecen relaciones entre los pesos que subyacen a esta representación con lo pesos que subyacen a representaciones semejantes como "taza de té". El contenido de las representaciones clásicas es absoluto dado que no alude a este tipo de relaciones con otrasrepresentaciones para identificar entidades en el mundo.

Respecto de los procesos, estos operan en paralelo en el sentido de que hay una activación simultánea e interactiva de las diferentes unidades de la red. Por ejemplo, en el modelo de Rumelhart y McCleland de la sección anterior, los patrones de activación de las raíces de las palabras se activan simultáneamente con los patrones de activación de las formas verbales pasadas. Las operaciones computacionales consisten en algoritmos de propagación de la actividad que funcionan en paralelo. Con esto el conexionismo se aleja del enfoque clásico, el cual asume la idea de que el procesamiento de la información es serial. En parte, los modelos conexionistas están "neurológicamente inspirados" en el sentido que incorporan procesos que, operando en paralelo, son más veloces que los procesos secuenciales, logrando así dar cuenta de la rapidez del procesamiento de la información neuronal.

Ahora bien, suele sostenerse que los procesos de un sistema conexionista no solo operan en paralelo, sino que también son procesos de asociación. El conexionismo es un enfoque asociacionista según el cual las unidades de una red son asociadas con otras a partir de conexiones excitatorias e inhibitorias (McLaughlin 1993). En el modelo de Rumelhart y McClelland, los procesos son asociativos en términos de que correlacionan, por ejemplo, el patrón de activación de las unidades correspondientes al *input* /com/ con el patrón de activación de las unidades correspondientes al *output /carne/.* Estos procesos asociacionistas pueden entenderse tanto de manera sincrónica como diacrónica. Se entienden de manera sincrónica si se atiende a cómo se distribuyen los pesos de una red neuronal en un tiempo t, de modo de determinar qué patrones de activación *outputs* tienen lugar dados determinados *inputs.* Los procesos diacrónicos son, en cambio, los mecanismos de aprendizaje de una 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">10</strong></p>



red mediante los cuales se alteran los pesos de las conexiones en función de un entrenamiento que tiene como objetivo correlacionar determinados patrones de activación *input-output.*

Como otros asociacionismos, el conexionismo asume una arquitectura cognitiva reducida constituida solamente por elementos mínimos relacionados entre sí según relaciones de atracción, repulsión, asimilación, etc. (Fodor 1983). Una de las críticas que suele hacerse al conexionismo es que, si se entiende la estructura de lo mental de manera asociacionista, no podría dar cuenta de capacidades cognitivas de nivel superior, como razonamiento, toma de decisiones, entre otras (Fodor y Pylyshyn 1988). Sin embargo, algunos consideran que el conexionismo asume una modalidad adecuada de asociacionismo para explicar las capacidades cognitivas de nivel superior (Smolensky 1991). Sin entrar en estas cuestiones que retomaremos en la siguiente sección, cabe destacar en qué sentido los procesos asociacionistas de los modelos conexionistas difieren de los algoritmos de la computación clásica.

En primer lugar, los procesos asociacionistas no son sensibles a la sintaxis (formato, vehículo, código) de las representaciones. El enfoque clásico concibe los procesos desde una perspectiva formal en el sentido de que los algoritmos son sensibles a la estructura sintáctica de las representaciones. En este caso, la forma/vehículo/código/formato de las representaciones determina el tipo de procesos que puede llevar a cabo un sistema. Los procesos asociacionistas no son sensibles a la sintaxis de las representaciones distribuidas, algo de lo cual carecen, tal como vimos. Es decir que la sintaxis no determina la selección del *output,* sino que esta selección depende de otros factores. La asociación entre diferentes patrones de activación *input-output* más bien es sensible a la frecuencia con la que se dan ciertos eventos del medioambiente (Fodor y Pylyshyn 1988). Los pesos de una red se asocian en función de ciertas propiedades estadísticas, razón por la cual se dice que los procesos de asociación son sensibles a la estadística y se describen matemáticamente.

En segundo lugar, los procesos asociacionistas no operan sobre representaciones simbólicas, sino sobre representaciones subsimbólicas que son los nodos de una red, son estas unidades las que interactúan causalmente en los procesos de un sistema conexionista (McDonald 1995). Aunque los nodos tengan poder causal en las computaciones, no puede decirse que son símbolos debido a que no tienen interpretación semántica. Como vimos, son los patrones de representaciones distribuidas los que tienen interpretación semántica. En un sistema conexionista, las propiedades causales y semánticas recaen sobre distintas entidades. Las primeras pertenecen a los nodos y las segundas a los patrones de representaciones distribuidas. Si bien en los modelos conexionistas se pueden etiquetar los nodos de manera que tengan contenido semántico (por ejemplo, con microrrasgos), estas etiquetas son independientes de



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">11</strong></p>



la estructura causal del sistema (Skidelsky 2016). La etiqueta de un nodo no determina causalmente qué operaciones podrán llevarse a cabo. Si esto es así, no puede decirse que los procesos causales de una red respetan la coherencia semántica en las transiciones de un estado a otro y, por esta razón, no son procesos simbólicos.

# 4.1.2.2. Sistematicidad del pensamiento

Según lo que vimos, en las redes pueden identificarse representaciones que no tienen estructura sintáctica y procesos que no son sensibles a la sintaxis de las representaciones. Esta caracterización de los sistemas conexionistas parece entrar en conflicto con la posibilidad de explicar una de las propiedades centrales del pensamiento: la sistematicidad. Tal vez este sea el mayor desafío que se le ha presentado al conexionismo, puesto que toda teoría cognitiva adecuada debería poder dar cuenta de la misma (Fodor y Pylyshyn 1888). Gracias a la sistematicidad de nuestro pensamiento no tenemos pensamientos puntuales. Así, si un sujeto tiene pensamientos como Helena es salvaje (Fa) y Arístides es mimoso (Gb), entonces también podría tener pensamientos como Helena es mimosa (Ga) y Arístides es salvaje (Fb). Puesto que el contenido de las creencias, deseos y pensamientos proposicionales en general tiene estructura, y esta estructura tiene constituyentes, estos pueden recombinarse de tal manera que den lugar a nuevos pensamientos (Evans 1983). La idea es que tener algunos pensamientos está intrínsecamente relacionada (por una cuestión empírica acerca de la estructura de nuestros pensamientos) con tener otros (Fodor 1998).

El enfoque clásico explica satisfactoriamente la sistematicidad postulando representaciones del lenguaje del pensamiento, es decir, representaciones que tienen estructura constitutiva con sintaxis y semántica composicional (capítulo 3). El hecho de que ciertas expresiones estén sistemáticamente relacionadas se debe a que los sujetos poseen representaciones mentales estructuradas sintácticamente y con una semántica composicional. Representaciones como "Helena es salvaje" y "Arístides es mimoso" tienen constituyentes sintácticos, como "Helena", "es", "salvaje", "Arístides" y "mimoso", los cuales pueden recombinarse sistemáticamente. Estas recombinaciones son posibles porque, a diferencia de otro tipo de constituyentes, estos hacen un aporte sintáctico y semántico a la representación compleja de manera independiente del contexto. El desafío del conexionismo es dar cuenta de la sistematicidad haciendo uso de representaciones complejas que no disponen de constituyentes sintácticos, y sin implementar una arquitectura clásica.

Smolensky (1988, 1991) ha propuesto un sistema "integrado conexionista/ simbólico" (íes), cuyo objetivo es dar cuenta de la sistematicidad, entre otras propiedades del pensamiento (e. *g.,* productividad, inferencialidad). Smolensky 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">12</strong></p>



entiende que esta arquitectura es genuinamente simbólica porque incorpora constituyentesrepresentacionales que poseen propiedadessintácticas y semánticas, y se combinan entre sí para formar representaciones complejas. Sin embargo, el sistema íes no sería una mera implementación conexionista de una arquitectura clásica debido a que los símbolos emergen del procesamiento estadístico sobre vectores, los cuales son entidades matemáticas que no pertenecen al nivel implementacional.

Las representaciones en el sistema íestienen estructura constitutiva en términos de que mapean los constituyentes de expresiones discretas con estructura de árbol. Para dar un ejemplo, dada la representación Juan ama a María, sus constituyentes, [a [J,M]] (los cuales pueden organizarse en una estructura de árbol), se mapean uno a uno con constituyentes de una representación compleja en el sistema íes. En un sistema íes, representaciones como Juan ama a María se presentan como vectores complejos que se descomponen en subvectores constituyentes. En este caso, el vector complejo correspondería a Juan ama a María y los subvectores corresponderían a Juan, ama y María. Las representaciones complejas se generan por el producto tensor, que es una operación mediante la cualse unen los constituyentes, superponiéndose dos patrones de actividad de la red. El primero es el vector que da lugar a los roles de una estructura representacional compleja. Partiendo de una estructura de árbol con ramas binarias, el vector que refleja los roles de "Juan ama a María" podría informalmente presentarse como [rama izquierda del árbol \_], [rama derecha; [rama izquierda \_ ], [rama derecha \_ ]]. El segundo vector sobre el que opera el producto tensor es el que asigna ocupantes a esos roles de la estructura. Siguiendo la notación anterior, el primer ocupante sería "ama", el segundo "Juan" y el tercero "María". De esta manera, el sistema íes asume la composicionalidad de las representaciones complejas. Esta se genera por el producto tensor que opera sobre los vectores de los ocupantes de una estructura. Estos subvectores incorporan constituyentes independientes del contexto y con interpretación semántica.

Fodor y McLaughlin (1988) argumentan que Smolensky no ha dado una verdadera explicación de la sistematicidad que sea alternativa a la del enfoque clásico. Entienden que una genuina explicación debería abordar la cuestión de por qué *es posible* tener ciertos pensamientos relacionados estrechamente entre sí. Debería explicarse por qué la arquitectura de un sistema soporta *conexiones necesarias* entre las habilidades de representar Fa, Fb, Ga, Gb. Esta es una cuestión relativa al mecanismo cognitivo que subyace a la sistematicidad que no resuelve Smolensky con su propuesta del producto tensor. Los vectores que propone no tienen ningún rol causal en el sistema íes debido a que, como vimos en la sección anterior, en una red conexionista las representaciones no tienen ningún impacto causal sobre el procesamiento. Aun así, Smolensky 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">13</strong></p>



podría sostener que las representaciones del producto tensor tienen un rol explicativo en relación al fenómeno de la sistematicidad.

# 4.1.2.3. La explicación conexionista en relación a la clásica

La pregunta que surge es cómo interpretarlas diferencias que tienen los modelos conexionistas respecto de los clásicos en relación con la explicación de la cognición. Una opción es el aproximacionismo de Bechtel y Abrahamsen (1991), quienes entienden que el conexionismo está en franca competencia con el cognitivismo clásico debido a que, retomando la distinción de niveles explicativos de Marr (1982), ambos tipos de modelos pertenecen al nivel algorítmico de la explicación cognitiva, en el cual se postulan procesos que operan sobre representaciones. Esto significa que ambos tipos de modelos pretenden explicar el mismo tipo de fenómenos cognitivos apelando a arquitecturas que plantean modalidades distintas del procesamiento de la información.

El cognitivismo clásico pretende dar cuenta de fenómenos intencionales como la estructura de las actitudes proposicionales, la productividad y sistematicidad de las actitudes, las relaciones racionales e irracionales entre estas, la estabilidad conceptual, la eficacia causal de las actitudes, entre otros. Si el conexionismo está en el nivel algorítmico de la explicación, propio del cognitivismo clásico, entonces debería poder explicar fenómenos como los mencionados apelando a procesos y representaciones. Más allá de los problemas que el conexionismo pueda tener para explicar ciertas propiedades del pensamiento como la sistematicidad (véase sección 4.I.2.I.) sus explicaciones están en el nivel de la psicología del procesamiento de la información y parecen tener éxito para dar cuenta de ciertos rasgos de la inteligencia humana, como la degradación gradual de ciertas funciones, la representación holista de ciertos datos, las generalizaciones espontáneas y la apreciación del contexto, entre otros.

Quienes tienen esta concepción del conexionismo suelen ilustrar el cambio teórico que significa pasar del cognitivismo clásico al conexionismo en analogía con el cambio teórico sucedido en otras ciencias. Sugieren, por ejemplo, que el conexionismo es para el cognitivismo clásico lo que la mecánica cuántica significó para la mecánica clásica (Ramsey, Stich y Garon 1990). En ambos casos, la nueva teoría es más profunda, más general y más precisa en relación a un rango más amplio de fenómenos. En ambos casos, la nueva teoría compite con la anterior en el mismo nivel explicativo. Desde un punto de vista ontológico existen diferentes maneras de entender el cambio teórico. Este cambio puede ser retentivo en el sentido de que se conservan los mismos compromisos ontológicos a través de las teorías en competencia. Según Ramsey, Stich y Garon (1990), este sería el caso del cambio sucedido de la mecánica clásica a la mecánica cuántica, dado que puede pensarse que en algún sentido fue 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">14</strong></p>



ontológicamente conservador. Sin embargo, hay autores que entienden que el cambio teórico que va del cognitivismo clásico al conexionismo no es ontológicamente retentivo, en el sentido de que hay una eliminación de entidades en el pasaje de un enfoque a otro. Ramsey, Stich y Garon (1990) creen que una mejor analogía para entender el pasaje del cognitivismo clásico al conexionismo es el cambio de la teoría calórica a la teoría cinética, en el cual hubo una alteración en los compromisos teóricos de la nueva teoría.

Churchland (1989), Rumelhart y McClelland (1986), Horgan y Tienson (1989, 1996) sostienen un conexionismo eliminativista, el cual se caracteriza por deshacerse de ciertos compromisos ontológicos característicos del enfoque clásico. Las teorías del enfoque clásico se suelen comprometer ontológicamente con la existencia de entidades, procesos y propiedades de la psicología del sentido común y el conexionismo eliminativista plantea la eliminación de este tipo de ontología. Esta eliminación es posible debido a que las descripciones propias de un modelo conexionista no parecen dar lugar a inferir que existen entidades tales como las actitudes proposicionales, entre otras. Por su parte, Clark (1990) debilita los argumentos eliminativistas sosteniendo que solo tienen éxito si se toman en consideración algunos tipos muy puntuales de descripciones de una red neuronal.

En oposición a lo anterior, existe un conexionismo más ecuménico que no se posiciona en franca competencia con el enfoque clásico. En esta línea, el conexionismo implementacionista plantea que no hay competencia porque ambos enfoques pertenecen a distintos niveles explicativos (Marcus 1998,2001; McLaughlin 1993). Para afirmar que una teoría constituye la implementación de otra habría que aceptar que la teoría implementada es de "orden superior" respecto de la teoría que la implementa y que tienen objetivos explicativos diferentes (McDonald 1995). En este sentido, los modelos a la Turing se ubican en un nivel superior respecto de los modelos de redes neuronales. Estos últimos se concebirían de manera no representacional, si las representaciones se ubican en el nivel de la explicación clásica.

La idea que tiene el implementacionismo es que las redes neuronales iluminan la manera en la que el cerebro realiza un modelo computacional clásico, de la misma manera que una descripción en términos de compuertas lógicas iluminaría cómo es que una computadora personal ejecuta un programa en un lenguaje de programación de orden superior. Cabe aclarar que, según el implementacionismo, un modelo conexionista es de orden inferior en el sentido de que explica capacidades mentales en un nivel no cognitivo. Esto puede entenderse en términos de que las redes neuronales artificiales pueden ubicarse en un nivel de explicación que media entre el nivel neuronal y el de la psicología del procesamiento simbólico de la información.

El conexionismo implementacionista ha sido objeto de críticas de aquellos que adoptan una versión más radical del conexionismo que pretende 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">15</strong></p>



presentarse como una alternativa explicativa en el mismo nivel cognitivo que las explicaciones del enfoque clásico. Si se acepta que un modelo conexionista solamente implementa aspectos de una arquitectura clásica, entonces no hay verdadero debate entre estos enfoques que parecían ser inicialmente antagónicos. Sin embargo, el hecho de que el conexionismo implemente aspectos de una teoría clásica no es un logro menor cuando se trabaja en arquitecturas cognitivas (McLaughlin 1993).

## 4.2. Sistemas dinámicos

El enfoque dinámico sobre la cognición es un programa de investigación motivado por la idea de que la teoría matemática de los sistemas dinámicos (tsd) puede iluminar aspectos de los fenómenos cognitivos que están más allá del alcance del enfoque cognitivista clásico. Los dinamicistas consideran que la cognición no opera sobre representaciones simbólicas (o no solo sobre ellas), sino sobre estructuras que pueden entenderse en términos de la tsd, por ejemplo, los parámetros y las ecuaciones que definen el espacio de fases, la trayectoria de fases y los atractores.

Si bien las ecuaciones diferenciales de Newton para el movimiento de los cuerpos constituyen un precedente importante de los modelos dinámicos, el tipo específico de ecuaciones que llevaron al desarrollo de la tsd surgen del trabajo de Poincaré (1899) sobre mecánica de cuerpos celestes, que sentó las bases para el análisis de las ecuaciones diferenciales no lineales (Feserraz-Mello 2009). Ahora bien, el uso de esta herramienta en ciencias cognitivas estuvo más directamente motivada por su aplicación exitosa a fenómenos biológicos y conductuales. Uno de los modelos centrales en biología es el proporcionado por Hodgkin y Huxley (1952) para dar cuenta de fenómenos neuronales en términos de la dinámica de diferentes variables en la membrana celular.

Estos autores propusieron un conjunto de ecuaciones diferenciales que describen el flujo de iones de sodio y potasio a través del axón de la neurona durante la generación de un potencial de acción. Inspirado por este trabajo, Ashby (1952) propuso que los fenómenos cognitivos podrían ser entendidos como el resultado de sistemas dinámicos. Sin embargo, su propuesta no dio lugar a un programa sostenido en la medida en que los métodos matemáticos y las herramientas computacionales para llevarlo adelante no estaban aún desarrollados. Fue recién a partir de la década de los ochenta que empezaron a desarrollarse, por ejemplo, modelos dinámicos conexionistas (Rumelhart y McClelland 1986) y de oscilaciones neuronales (Kopell 1995).

Por ejemplo, dentro de este esquema se considera que cada célula o grupo de células en una red se rige por una ecuación de la siguiente forma:



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">16</strong></p>



$$(1) \quad \frac{dA}{dT} = -\gamma A(t) + \delta (aE(t) - bI(t) + cS(t)) + k$$

Esta ecuación indica cómo la tasa de cambio de activación *A* en un tiempo *t* depende del deterioro *y* de *A,* los *inputs* de otras células excitatorias *E* (t), que incrementan la tendencia de activación de *A,* e inhibitorias *I* (t) y los *inputs* externos físicos S(t). La función no lineal d(x) determina un comportamiento de todo o nada y el término *k* ajusta el valor del umbral de disparo. En términos generales, un sistema dinámico está definido por un conjunto de variables cuantitativas que cambian simultáneamente en tiempo real debido a su mutua influencia (Port 2003). Estos cambios se describen por medio de ecuaciones diferenciales. Hasta la década de los cincuenta, el análisis de los modelos dinámicos estaba restringido a sistemas lineales. Desde la década de los setenta, el desarrollo matemático y computacional permitió modelar y estudiar sistemas no lineales con muchas más variables (Strogatz 1994).

Además de este tipo de modelos, la adopción de un enfoque dinámico en biología tiene una motivación más general. Se trata de lo que Bechtel y Abrahamsen (2012) llaman el paso de una concepción reactiva a una intrínsecamente activa de los mecanismos biológicos. El enfoque computacional clásico basado en procesos seriales y lineales también tuvo su lugar en biología antes del advenimiento de los modelos dinámicos. Diversas explicaciones paradigmáticas caracterizan los mecanismos biológicos como teniendo condiciones de inicio o *input* bien definidas, las cuales llevan al mecanismo a ejecutar una secuencia fija de pasos hasta llegar a ciertas condiciones finales o de terminación. Estos mecanismos son reactivos en la medida en que su activación depende de la aparición de las condiciones de inicio, las cuales los llevan a actuar hasta que se dan las condiciones de terminación. Procesos biológicos como la expresión de genes han sido caracterizados de este modo.

Un primer paso para abandonar esta perspectiva estuvo dado por el descubrimiento de la retroalimentación negativa como principio de diseño, que fue aceptado recién un poco antes de mediados del siglo xx. En la formulación de Walter Cannon (1929), la "homeostasis" es el modo en el que el sistema se mantiene en un estado constante. Una manera común de caracterizar la homeostasis es considerar que involucra mantener un estado de equilibrio entre un organismo y su entorno. Esto es equivocado porque el modo más fundamental de equilibro con un entorno (el equilibrio termodinámico) involucra la muerte del organismo. Como sistemas organizados, los organismos están lejos del equilibrio termodinámico con sus entornos y para perpetuar su organización deben sostener esta relación de no equilibrio empleando materia y energía del entorno para construirse y repararse. Esta caracterización de los organismos como sistemas que mantienen una relación de no equilibrio motivó la idea de que estos deben ser entendidos como sistemas autónomos.



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">17</strong></p>



Dado que los procesos que permiten llevar a un organismo a un estado de equilibrio termodinámico son constantes, todo organismo debe ser endógenamente activo, esto es, debe ejecutar regularmente las actividades que lo mantienen en un estado de no equilibrio. Esto implica que los mecanismos biológicos no son reactivos, sino que están constantemente llevando a cabo operaciones, son activos por defecto. Si los procesos cognitivos son en última instancia procesos biológicos realizados en el cerebro parece razonable esperar que estos deban ser modelados, como propone el enfoque dinámico, como procesos que no poseen condiciones de inicio, sino que deben ser descriptos como la modificación constante de un conjunto de variables entre sí por medio de alguna forma de retroalimentación.

Los modelos conexionistas frecuentemente describen sistemas dinámicos, en la medida en que algunos de los algoritmos de aprendizaje que emplean pertenecen a este marco. Sin embargo, algunos modelos conexionistas no modelan fenómenos que ocurren en tiempo real. A su vez, los modelos dinámicos no emplean siempre redes conexionistas. Ahora bien, a pesar de que son conceptualmente independientes, el desarrollo del conexionismo desde la década de los ochenta ayudó a orientar el campo de las ciencias cognitivas hacia el enfoque dinámico (Port 2003). Por otro lado, el enfoque dinámico estuvo frecuentemente asociado a la "cognición extendida", que caracteriza la cognición como el resultado de la interacción dinámica entre el mundo, el cuerpo y las funciones del cerebro. Aunque ejemplificaremos el enfoque dinámico por medio de un modelo en el que las variables centrales son internas a la mente/ cerebro, volveremos sobre la cuestión de la cognición extendida durante la presentación de las discusiones filosóficas.

# 4.2.1. *Modelos dinámicos*

# 4.2.I.I. Componentes de un modelo dinámico

Cuatro elementos centrales para entender el funcionamiento de un sistema dinámico son el espacio de fases o espacio fásico, la función de transición, la trayectoria fásica y los atractores (Garson 2006). El espacio de fases de un sistema son las dimensiones definidas por las variables que describen la dinámica de un sistema. Por ejemplo, el espacio fásico de un péndulo puede tener dos dimensiones, una para la posición del péndulo y otra para su velocidad. Un estado de un sistema dinámico está determinado por un punto en este espacio, el cual indica un valor para cada una de las dimensiones que constituyen su espacio fásico. Un sistema dinámico posee, además, una función de transición, que se emplea para actualizar y cambiar el estado del sistema de un momento a otro.



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">18</strong></p>



Una serie de transiciones generadas por esta función determina un conjunto de puntos en el espacio que definen una trayectoria. Por ejemplo, cuando un péndulo exhibe un movimiento oscilatorio, este se corresponde con el movimiento de un punto en el espacio fásico, en la medida en que el péndulo cambia de posición y velocidad. El camino que traza dicho punto es la trayectoria fásica del sistema. Por ejemplo, si no hay fricción, la trayectoria del péndulo es un círculo cerrado, pero, si hay fricción, la trayectoria será un espiral que tiende hacia el punto de reposo de velocidad o y posición vertical.

Una función de transición en un sistema dinámico es una función continua de tiempo *T* que mapea un estado *X* (t) en un tiempo *t* a otro estado posterior*X (t* + h), de manera tal que *X (t+h) -T(X*(t), t, t+h). Cuando la transición es una función diferencial del tiempo se define un generador local como la derivada de tiempo:

$$(2) \frac{dT}{dt} = \lim_{h \rightarrow 0} \frac{X(t+h) - X(t)}{h} = f(X(t), t)$$

Dado un estado inicial *X* (o), el generador local es empleado para producir una trayectoria *X* (t) para toda *t >* o. Dadas ciertas condiciones, el generador local produce una única trayectoria a partir de cualquier estado inicial. El objetivo del análisis de sistemas dinámicos es entender todas las posibles trayectorias producidas por un generador local.

Un modo de entender sucintamente el funcionamiento de un generador local es a partir de la noción de atractor. Los atractores son puntos, líneas o superficies de más dimensiones en el espacio fásico que representan movimiento estable del sistema. Un sistema que es perturbado de manera tal que su trayectoria fásica es desviada de su atractor, volverá rápidamente a este. Hay diferentes tipos de atractores. En el caso de un atractor estable, la trayectoria fásica evoluciona a un punto en el espacio fásico. El péndulo bajo efecto de la fricción es un ejemplo de este tipo de atractor (que en este caso está dado por la velocidad o y la posición vertical). Este tipo de atractor se conoce como punto fijo. Un segundo tipo de atractor es el ciclo límite. En este caso, la trayectoria que parte de ciertas condiciones iniciales es llevada a repetir una secuencia periódicamente. El péndulo sin fricción es un ejemplo de este tipo de atractor. El tercer tipo de atractor es el toro (una estructura con forma de dona) o toro límite. Una trayectoria fásica con esta forma es una curva que puede no cerrar nunca sobre sí misma. Por último, los atractores extraños tienden a llenar grandes regiones en el espacio fásico exhibiendo una trayectoria irregular o caótica, que resulta prácticamente imposible de predecir, en la medida en que desviaciones mínimas en las condiciones iniciales llevan rápidamente a grandes diferencias en la trayectoria resultante.



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">19</strong></p>



#### 4.2.I.2. Un ejemplo: teoría de la resonancia adaptativa

Un ejemplo muy conocido de modelo dinámico para la percepción es la teoría de la resonancia adaptativa (tra) de Grossberg (1995). Se trata de un modelo que representa una red neuronal definida por una serie de ecuaciones diferenciales similares a la ecuación (1), que describen cómo la activación de un nodo se incrementa o disminuye por los estímulos externos, la excitación e inhibición por parte de otros nodos y el decaimiento intrínseco. Esto depende de pesos que se van modificando con eventos perceptuales exitosos (que simulan aprendizaje a partir de la experiencia). El modelo permite descubrir características de bajo nivel que son útiles para distinguir patrones frecuentes en el entorno por medio de aprendizaje no supervisado.

Para reconocer un objeto, como una letra del alfabeto, a partir del *input* visual, una señal espacialmente organizada a la manera de una retina excita nodos de características de bajo nivel. El patrón de nodos activados excita, por medio de conexiones que poseen diferentes pesos, un conjunto de nodos superiores de identificación. Estos nodos compiten por medio de mutua inhibición para identificar el patrón. El patrón que mejor coincide gana suprimiendo a sus competidores. Este modelo perceptual es dinámico porque depende de ecuaciones diferenciales que muestran cómo se incrementa o disminuye en el tiempo la activación de nodos en la red a varias tasas. Una de dichas ecuaciones es la siguiente:

$$(3) \quad \frac{dx_i}{dT} = -Ax_i + (B - Cx_i) I_i + \sum_{k=1}^n f_k(x_k) y_k D_{ki} z_{ki} - (E + Fx_i) j_i + \sum_{k=1}^n g_k(x_k) y_k G_{ki} Z_{ki}$$

La ecuación (3) describe la actividad *xi* de la í-aba célula de una red de *n* neuronas que interactúan. Igual que la ecuación (1), incluye los *inputs* inhibitorios y excitatorios que afectan el comportamiento de *i* en *t.* Los parámetros C y *F* regulan los factores de normalización y ganancia que exhiben los mecanismos de inhibición por efecto corto circuito. El término excitatorio *n lc = Y^k^Xk*describe un *input* externo *Ii* más la señal total de *output* de otras poblaciones/^ *(xk).* El término *Dki* es la constante del peso de la conexión entre *k* e *i.* El término inhibitorio tiene una interpretación similar, y describe la inhibición lateral de las poblaciones que compiten por la



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">20</strong></p>



identificación del *input* externo (Grossberg 2013). El espacio fásico del sistema perceptual tiene dimensiones correspondientes a cada una de estas variables. Un punto en este espacio está determinado tanto por el valor de la actividad de *xi* como de las variables que describen los *inputs* excitatorios e inhibitorios. A su vez, la ecuación (3) constituye la función de transición que determina la trayectoria fásica dentro del espacio definido.

Esta trayectoria (junto con la descripta por otras ecuaciones complementarias) caracteriza el aprendizaje por correspondencia *(Match Learning).* Este ocurre cuando se da una correspondencia suficientemente alta entre el estímulo *input* abajo-arriba y las expectativas aprendidas, que son categorías activas de reconocimiento o clasificación que funcionan como *inputs* arriba-abajo. Cuando esto ocurre (esto es, cuando se alcanza el punto del espacio fásico definido por los valores que representan esta correspondencia), las funciones de transición generan un proceso de resonancia entre las características sensoriales del *input* y la unidad de clasificación que permite refinar a esta última.

Ahora bien, el aprendizaje por correspondencia es insuficiente por sí mismo para dar lugar al conocimiento de estímulos totalmente nuevos (dado que está restringido por las expectativas). La tra sostiene que el cerebro complementa el proceso de resonancia con el de reajuste. Se supone que el primero controla la atención y el segundo la búsqueda de memoria. Estos procesos permiten procesar, respectivamente, lo familiar y lo no familiar. La tra sostiene que cuando un *input* nuevo no corresponde con una categoría de reconocimiento conocida, se activa un proceso de búsqueda de memoria o prueba de hipótesis que permite al cerebro descubrir y aprender nuevas categorías de reconocimiento que coincidan mejor con objetos o eventos nuevos.

Se supone que el proceso de resonancia tiene lugar en la vía cortical ventral (la cual se cree comúnmente que subyace a la tarea de reconocimiento de objetos). Allí se lleva a cabo la correspondencia entre las expectativas arriba-abajo y los *inputs* abajo-arriba. Cuando una expectativa arriba-abajo alcanza una correspondencia suficientemente alta con la información abajo-arriba, la atención sobre los nodos relevantes ocurre por medio del proceso de resonancia mencionado, el cual normalmente consiste en una dinámica oscilatoria que sincroniza las propiedades de los disparos de las neuronas resonantes. Cuando la correspondencia no es suficiente en el sistema de atención se dispara un proceso de búsqueda en un sistema complementario de orientación, que responde a eventos no esperados. La tra sugiere que este sistema incluye el tálamo y el hipocampo. Carpenter y Grossberg (1993) y Grossberg y Versace (2008) resumen la evidencia que apoya esta propuesta. El *output* de este sistema de orientación rápidamente reajusta la categoría de reconocimiento que tuvo una baja coincidencia.

La causa del desacuerdo se remueve y de esta manera se libera al sistema para activar una categoría de reconocimiento diferente. El reajuste dispara un



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">21</strong></p>



proceso de búsqueda que automáticamente lleva a la selección de una categoría de reconocimiento que puede corresponder mejor con el *input.* Si no existe una categoría de este tipo porque, por ejemplo, el *input* abajo-arriba es totalmente nuevo, entonces el proceso de búsqueda automáticamente activa una población de células aún no empleadas, con las cuales aprende la nueva información. Para que la expectativa arriba-abajo coincida con las características que activaron una nueva categoría de reconocimiento, los pesos adaptativos de las conexiones arriba-abajo tienen inicialmente valores amplios, que son luego refinados por el aprendizaje de una expectativa particular. La tra es así un modelo que muestra cómo las capacidades cognitivas de bajo nivel pueden tener un funcionamiento dinámico. Ahora bien, el enfoque dinámico también puede aplicarse a capacidades de alto nivel como la toma de decisiones, por ejemplo, un modelo conocido (que no veremos aquí) es la teoría del campo de la decisión (Townsend y Busemeyer 1995).

# *4.2.2. Cuestionesfilosóficas sobre los sistemas dinámicos*

La discusión filosófica en torno al enfoque dinámico estuvo centrada principalmente en el problema de la relación de este con el enfoque clásico. Esto es, se ha discutido si el enfoque constituye una alternativa al enfoque clásico, si el enfoque clásico puede explicar la cognición por sí mismo o si ambos enfoques pueden (o deben) combinarse de alguna manera para enriquecer conjuntamente nuestra comprensión de la cognición.

En primer lugar, se ha considerado que el enfoque dinámico muestra que la arquitectura clásica no es necesaria para dar cuenta de los fenómenos cognitivos. Esta cuestión se ha discutido de dos maneras. Se ha considerado que el tipo de variables internas al organismo que figuran en muchos modelos dinámicos no son suficientemente robustas como para ser consideradas representaciones. Además, se ha sostenido que estos modelan los organismos como sistemas en contacto directo con el entorno, con lo cual la mediación de representaciones se hace innecesaria.

En segundo lugar, se ha sostenido que el enfoque dinámico no es suficiente para explicar muchos fenómenos cognitivos. Esto también puede discutirse a partir de dos cuestiones. Algunos autores han sostenido que hay ciertos tipos de problemas "hambrientos de representaciones" que solo pueden resolverse por medio de sistemas cognitivos que manipulen estados representacionales. A su vez, se ha sostenido que la sistematicidad, un fenómeno que los dinamicistas admiten como *explanandum* genuino del enfoque dinámico, no puede ser explicado sin apelar a representaciones internas.

En tercer lugar, se ha discutido si los sistemas dinámicos muestran que el enfoque clásico no es suficiente para dar cuenta de la cognición. Se ha sostenido 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">22</strong></p>



que el enfoque dinámico implica que los procesos cognitivos no ocurren solo en el cerebro, sino que se realizan en un sistema que comprende el cerebro, el cuerpo y el entorno (Van Gelder y Port 1995; Clark 2008). La cognición entendida de este modo extendido necesita las herramientas matemáticas de la teoría de los sistemas dinámicos.

# 4.2.2.1. Variables internas y vehículos representacionales

Si bien diversos modelos dinámicos (como el considerado en la sección anterior) hacen referencia explícita a representaciones mentales, se considera que frecuentemente esto es un aspecto opcional de la explicación dinámica. Algunos defensores del enfoque dinámico consideran que los estados internos que postulan muchos de estos modelos no se asemejan en ningún sentido a representaciones mentales. Shapiro (2013) considera que hay dos razones principales que motivan esta idea. La primera, que presentaremos en esta sección, es que estos estados internos no son suficientemente robustos como para serrepresentacionales, y la segunda, que consideraremos en la próxima sección, es que los sistemas dinámicos tienen una relación directa con el entorno que hace a las representaciones dispensables.

Beer (2003) afirma que una tarea de categorización que consiste en identificar diamantes y círculos puede ser explicada a partir de un modelo dinámico en el que las variables internas no tienen ninguna de las características comúnmente asociadas con las representaciones. Por ejemplo, no hay nada que pueda describirse como un proceso de transformación de un estado *input* a uno *output.* Las variables internas varían de modo continuo en función de las demás variables de acuerdo con las ecuaciones diferenciales relevantes.

Ahora bien, como vimos, el enfoque conexionista introdujo la posibilidad de entender la noción de representación de una manera más amplia. La cuestión de si un sistema implementa representaciones debe ser respondida teniendo en cuenta esta noción más inclusiva. Por ejemplo, Ward y Ward (2009) diseñaron un agente que lleva a cabo la misma tarea descripta por Beer a partir de una arquitectura conexionista que se comporta de manera dinámica. Ward y Ward aplican una técnica llamada análisis discriminante lineal para mostrar que la activación de las cinco unidades ocultas de su modelo refleja la combinación lineal de dos funciones fi y Í2. Los autores muestran que el *output* de la combinación de estas funciones indica si el último objeto presentado al agente es un círculo o un diamante. De esta manera, el comportamiento dinámico de estas unidades ocultas representa las categorías relevantes en el sentido de que diferentes patrones de activación permiten discriminar entre ellas.



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">23</strong></p>



## 4.2.2.2. Relación directa con el entorno

Una segunda línea de argumentación a favor de que el enfoque dinámico permite prescindir de representaciones está dada por el hecho de que la relación dinámica que el organismo tiene con el entorno es una relación directa que hace al entorno inmediatamente disponible. Los sujetos no necesitan representar al entorno porque pueden usar al mundo como modelo (Brooks 1991). Un ejemplo que toma Shapiro (2013) para contrastar en este sentido el enfoque clásico y el dinámico es la explicación de la capacidad de un beisbolista jardinero de ubicarse en la locación requerida para atrapar una pelota. Una teoría computacional sostendría, por ejemplo, que los jardineros llevan a cabo un proceso computacional representando (como *input)* la dirección y velocidad de la pelota, el viento, la resistencia del aire y la rotación de la pelota. Aplicando un algoritmo a estas variables computan la trayectoria de la pelota (como representación *output),* la que, a su vez, determina los comandos motores requeridos.

Por el contrario, una de las teorías que mejor permite predecir el comportamiento de los jardineros (Fink *et al.* 2009) es la teoría de la aceleración y cancelación óptica, según la cual la estrategia que emplea el jardinero es posicionarse de manera tal que la aceleración de la pelota hacia arriba debe estar fija en una tasa constante. Si la pelota parece adelantarse mientras sube, el jardinero debe moverse hacia adelante para atraparla. De manera semejante, si la pelota parece aumentar su velocidad, esto indica que debe moverse hacia atrás para atraparla. En este caso, en lugar de llevar a cabo un proceso computacional sobre un conjunto de representaciones *input,* el comportamiento del agente se regula directamente registrando la sola variable de la aceleración constante de la pelota. No hay un problema resuelto internamente, sino que el agente usa el sensor que registra la variable relevante para que esta ejerza un control directo sobre su comportamiento.

## 4.2.2.3. Problemas hambrientos de representaciones

Una línea de respuesta al argumento presentada en la sección anterior es notar que este tipo de interacción directa no parece ser posible para muchas capacidades cognitivas. Es decir, el enfoque dinámico no representacional es insuficiente para dar cuenta de diversos fenómenos cognitivos. Hay algunos problemas cognitivos que fueron llamados "hambrientos de representaciones" (Clark y Toribio 1994). Estos son problemas para los que la información inmediatamente presente en el entorno es insuficiente como guía para la acción. En particular, son problemas que requieren procesar información sobre propiedades abstractas y/o eventos ausentes o distantes en el tiempo o en el espacio. A diferencia de la aceleración de la pelota, estas son propiedades con las que 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">24</strong></p>



plausiblemente el agente no tiene relación directa y que, por lo tanto, ejercen control sobre la conducta de manera indirecta, por medio de representaciones.

Sin embargo, Degenaar y Myin (2014) han argumentado que estas tareas que involucran ítems ausentes o abstractos no requieren necesariamente el empleo de representaciones. Sostienen que casos que típicamente involucran ítems ausentes, como los de tareas que requieren emplear la imaginación (es decir, tareas que requieren imaginar un objeto que no está presente), se pueden modelar a partir de caracterizaciones no representacionales de capacidades más básicas como la percepción. Para casos de percepción como el del jardinero, diversos teóricos dinámicos han ofrecido caracterizaciones no representacionales de sistemas sensoriales.

Aún si acordamos con Degenaar y Myin (2014) en que no hay genuinos problemas hambrientos de representaciones, podría argumentarse que no hay buenas razones para considerar que los estados internos que comparten facultades como la percepción y la imaginación no pueden entenderse como representacionales. Aun cuando las variables internas relevantes para describir estas capacidades no sean cognitivas en el sentido de sersímbolos sobre los que se llevan a cabo operaciones de tipo inferencial, podrían ser representaciones en un sentido más deflacionado. Podrían tratarse de estados neuronales que representan propiedades del entorno y sobre las que se llevan a cabo ciertas operaciones matemáticas como las que se considera que llevan a cabo los mecanismos neuronales. Por ejemplo, Hatfield (2009) presenta dos algoritmos que describen cómo se combinan las actividades de los tres tipos de conos en la retina (que representan diferenteslongitudes de onda) para dar lugar a la experiencia de color. Shapiro (2013) también considera que este tipo de casos mina la idea de que este contacto directo con el entorno hace prescindibles a las representaciones. Boone y Piccinini (2016) describen en general la neurociencia cognitiva como una disciplina que se ocupa de caracterizar operaciones computacionales sobre representaciones (cuyos vehículos/formatos/códigos no son necesariamente simbólicos) en diferentes niveles de implementación (capítulo 7).

## 4.2.2.4. Sistematicidad

Ahora bien, hay un fenómeno cognitivo que, si bien no está ligado de un modo obvio con lo abstracto o lo ausente, exhibe características que parecen exigir una explicación computacional. El fenómeno de la sistematicidad se encuentra entre losfenómenos cognitivos presuntamente hambrientos de representaciones que los dinamicistas pretenden explicar sin apelar a representaciones (Horgan y Tienson 1994, pp. 328-333; Petitot 1995; Van Gelder 1998, §6.9; Calvo Garzón 2004). Sin embargo, Verdejo (2015) argumentó recientemente que el enfoque 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">25</strong></p>



dinámico debe enfrentar una versión del desafío que Fodor y Pylyshyn (1988) plantean al conexionismo: o bien los enfoques dinámicos no explican la sistematicidad, o bien son meras implementaciones de sistemas representacionales.

La primera cuestión que debe resolver el enfoque dinámico respecto de este problema es caracterizar la noción de sistematicidad (a diferencia de las caracterizaciones usuales) sin hacer referencia a representaciones. Verdejo (2015) propone la idea de que dos conductas o tareas A y B se relacionan de manera sistemática solo si al menos una de las capacidades requeridas para producir A es la misma que una de las capacidades requeridas para producir B. Según el autor, esta caracterización se aplicaría a casos típicos de sistematicidad (caracterizados de un modo que omite referencia a representaciones internas): la tarea de emitir "Juan ama a María" y la de emitir "María ama a Juan" dependen ambas en parte de la capacidad de emitir, por ejemplo, "Juan" y emitir "María". A su vez, si bien las tareas de comer una hamburguesa y de digerirla están causalmente relacionadas, no lo están sistemáticamente, pues dependen de conjuntos de capacidades que no se solapan. La primera depende, por ejemplo, de las capacidades de morder, masticar, tragar, etc., mientras que la segunda depende de la descomposición de nutrientes, su alteración química y subsiguiente absorción, etc.

Verdejo (2015) considera que aún si podemos caracterizar la sistematicidad misma de modo no representacional, el enfoque dinámico no representacional no puede distinguir entre los comportamientos que son sistemáticos y los que no lo son. Para ilustrar este punto, toma el ejemplo de la conducta de la abeja de comunicar a otras abejas la presencia y posición del néctar, el polen o agua relativos a la posición de la colmena (Gould y Gould 1988). Verdejo (2015) toma como casos la conducta Ci de indicar la presencia de néctar a 500 metros al norte de la colmena y la conducta C2 de indicar la presencia de néctar a 500 metros al sur de la colmena. Propone una explicación dinámica (que no desarrollaremos aquí) de estas dos conductas (y de su conexión) basada en el modelo no representacional de Thelen para explicar la conducta de infantes conocida como "error A no-B" al alcanzar un objeto (Thelen y Smith 1994; Thelen *et al.* 2001).

En un modelo de este tipo, Ci y C2 serían simplemente puntos, trayectorias o atractores en un espacio fásico. Esto permitiría explicar la conexión causal y/o matemática entre Ci y C2 (cómo una puede influir en la otra), a partir de la función de transición relevante. Como sugiere el ejemplo de las tareas de comer y digerir, esta conexión no es suficiente para la sistematicidad. El problema es que un modelo de este tipo no permite decir si, además de estar causalmente conectadas, Ci y C2 son sistemáticas. Pues no dirá nada sobre las capacidades de las que dependen. Un modelo dinámico (no representacional) explica conductas meramente como propiedades de un espacio fásico, no dirá nada sobre 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">26</strong></p>



las capacidades subyacentes. Para entender si son sistemáticas, es plausible que debamos referirnos a los mecanismos subyacentes, donde encontraremos procesos computacionales y representaciones de algún tipo sobre las propiedades relevantes del entorno.

## 4.2.2.5. Mente extendida

Otro aspecto en el que se considera que el enfoque dinámico es opuesto al clásico es la tesis conocida como "mente extendida". Esta es la tesis de que la cognición emerge de un sistema que involucra al cerebro, al cuerpo y al entorno, y la cognición así entendida debe ser caracterizada por medio de las herramientas matemáticas de la teoría de sistemas dinámicos (Van Gelder y Port 1995, p. ix; Clark 2008, p. 139). Esta idea implica que, aunque admitamos que el enfoque clásico caracteriza adecuadamente algunos aspectos relevantes de la cognición (aquellos internos al cerebro), es insuficiente para caracterizar todos los fenómenos cognitivos.

Shapiro (2013) considera que la noción de ecuaciones diferenciales acopladas es crucial para entender el argumento central a favor de la defensa dinámica de la mente extendida. El autor ilustra la noción de ecuaciones acopladas empleando el par de ecuaciones Lotka-Volterra que describen la dinámica entre una población de presas y una de predadores. Una de las ecuaciones describe cómo la población de presas cambia en el tiempo en función de su tasa de crecimiento y de la población de predadores. La segunda ecuación representa la tasa de cambio de la población de predadores como una función del tamaño de la población de las presas y la pérdida natural de predadores en ausencia de presas. Estas ecuaciones están acopladas porque la ecuación que describe cambios en el tamaño de la población de presas contiene un término que refiere a la población de predadores y la ecuación que describe el cambio en la población de predadores contiene un término para la población de presas. De esta manera, no se puede saber cómo va a cambiar la población de predadores sin saber el tamaño de la población de presas y viceversa.

Shapiro (2013) reconstruye un argumento a favor de la cognición extendida empleando esta noción. La idea es que si un sistema dinámico contiene ecuaciones que están acopladas, entonces los referentes de las variables en dichas ecuaciones son ellas mismas componentes de un mismo sistema. Los sistemas dinámicos que modelan la cognición consisten en ecuaciones acopladas que incluyen variables que refieren al cerebro, al cuerpo y al entorno. Por lo tanto, el sistema cognitivo incluye el cerebro, el cuerpo y el entorno y, en este sentido, es extendido. En esta línea, Chemero (2009) afirma que los agentes y los entornos son modelados como sistemas dinámicos acoplados y, por lo tanto, constituyen un sistema unificado, que no puede ser entendido como una suma de partes separadas.



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">27</strong></p>



El problema que Shapiro (2013) y también Aizawa (2015) ven en esta defensa de la noción de cognición extendida es que hacen uso de una noción de cognición que es inconsistente con cómo esta se entiende comúnmente en ciencias cognitivas. Si hay un tipo de proceso que involucra como partes constituyentes tanto al cerebro como al cuerpo y el entorno, entonces no parece que podamos llamar "cognición" a dicho proceso. Si bien ha habido extensas discusiones sobre el significado de "cognición" o lo que se ha llamado "la marca de lo cognitivo", desde su comienzo las ciencias cognitivas consideraron que la cognición es una de las causas de la conducta (una causa que, además, involucra alguna forma de procesamiento de información). Por el contrario, muchos defensores del enfoque dinámico consideran que la cognición no es otra cosa que conducta inteligente (e. *g.,* Chemero 2009, p. 25). Sin embargo, como afirma Shapiro (2013), la cognición no puede ser al mismo tiempo un tipo de conducta y la causa de la conducta.

A su vez, Ruppert (2006) ofreció una crítica a lo que llamó "razonamiento de dependencia", uno de los argumentos centrales del cual dependen las propuestas extendidas. La idea es que si el pensamiento (actividad mental, cognición) depende del factor X de alguna manera especialmente fuerte o clara (tal como es establecido por las ecuaciones de los modelos dinámicos), entonces X es literalmente parte del sistema cognitivo del pensador. El problema que Rupert señala respecto de esta línea de argumentación es que la dependencia causal/matemática es un fenómeno ubicuo y, por lo tanto, no es una guía confiable para la individuación de sistemas cognitivos o de otro tipo (Rupert 2006). Por ejemplo, "estar rodeado de aire es una condición necesaria para mi supervivencia continuada; [pero] no deberíamos concluirsobre esta base que el aire que me rodea es una parte propia de mí o una parte propia de mi existencia continuada" (Rupert 2006, pp. 14-15). En otras palabras, "es bastante consistente decir 'No podría haber escrito este artículo sin mis notas' y 'mis notas no son parte de mi mente'" (Rupert 2006, p. 22).

### 4.3. Conclusiones

En este capítulo caracterizamos dos enfoques complementarios (aunque conceptualmente independientes) que se presentaron originalmente como una alternativa al enfoque cognitivista clásico. Una de las motivaciones más importantes detrás de ambos enfoques es que permiten caracterizar la cognición rescatando aspectos importantes de su base neurobiológica. Las redes conexionistas representan (aunque de modo idealizado) aspectos funcionalmente relevantes de las redes neuronales. Los modelos dinámicos permiten entender los sistemas cognitivos como sistemas que se van modificando 



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">28</strong></p>



continuamente por medio de procesos de retroalimentación que se rigen por ciertas funciones de transición. Para conservar la plausibilidad biológica, ambos enfoques deben refinarse en función del creciente conocimiento de los mecanismos neurocognitivos. Esto implica un compromiso de trabajo por parte de un marco que, si bien ha abandonado muchos elementos del cognitivismo clásico, sigue entendiendo la cognición en términos de procesamiento computacional de la información.

## 4.4. Lecturas recomendadas

La bibliografía básica para el conexionismo son los dos volúmenes de Rumelhart, McClelland y el pdp Research Group (1986). Para una discusión más reciente véase Flusberg y McClelland (2014). Para una discusión actual sobre la sistematicidad véase Jansen y Watter (2012) o Calvo y Symons (2014). Una evaluación de la plausibilidad biológica de los modelos conexionistas puede encontrarse en O'Really y Munakata (2000) o Bowers (2009). Para un desarrollo de cómo las redes conexionistas codifican reglas de manera implícita véase Bermúdez (2014). Una introducción a la perspectiva dinámica en ciencias cognitivas puede encontrarse en Ward (2002). Un desarrollo sobre cuestiones filosóficas o conceptuales sobre la cognición dinámica puede encontrarse en el capítulo 7 de Clark (2001). Para una presentación del estado actual de la cuestión véase Bechtel (2017).

#### 4.5. Referencias

Aizawa, K. (2015). "What is this cognition that is supposed to be embodied?", *Philosophical Psychology,* 28(6), 755-775. Banan, S., Ridwan, M. y Adisaputera, A. (2020). "A Study of Connectionism Theory", *Budapest International Research and Critics Institute-Journal,* 3(3). 2335-2342. Bechtel, W. (2017). "Systems biology: Negotiating between holism and reductionism", en *Philosophy ofSystems Biology* (pp. 25-36). Cham: Springer. Bechtel, W. y Abrahamsen, A. (1991). *Connectionism and the Mind: An Introduction to Parallel Processing in Networks.* Oxford: Oxford University Press. Beer, R. (2003). "The dynamics of active categorical perception in an evolved model agent", *Adaptive Behavior, 11,* 209-243. Berkeley, I. (2019). "The Curious Case of Connectionism", *Open Philosophy,* 2(1), 190-205. Bermúdez, J. L. (2014). *Cognitive Science: An Introduction to the Science ofthe Mind:* Nueva York: Cambridge University Press.



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">29</strong></p>



Boone, W. y Piccinini, G. (2016). "The *cognitive neuroscience revolution", Synthese, 193,*1509-1534. Bowers, J. S. (2009). "On the biological plausibility of grandmother cells: Implications for neural network theories in psychology and neuroscience", *Psychological Review, 16,* 220-251. Brooks, R. (1991). "Intelligence without representation, *Artificial Intelligence, 47>* 139-159- Buckner, C. (2018). "Empiricism without Magic: Transformational Abstraction in Deep Convolutional Neural Networks", *Synthese,* 195(12), 5339-5372. Buckner, C. y Garson, J. (2019, otoño). "Connectionism", en E. N. Zalta (ed.), *The Stanford Encyclopedia ofPhilosophy.* Stanford. <https://plato.stanford>. edu/archives/fall2oi9/entries/connectionism/ Calvo Garzón, F. (2003). "Connectionist Semantics and the Collateral Informational Challenge", *Mind and Language, 18,77-94.* Carpenter, G. A. y Grossberg, S. (1993). "Normal and amnesic learning, recognition, and memory by a neural model of cortico-hippocampal interactions", *Trends in Neurosciences, 16,*131-137. Chemero, A. (2009). *Radical Embodied Cognitive Science.* Cambridge: mit Press. Churchland, P. M. (1989). A *NeurocmputationalPerspective: The Nature ofMind and the Structure ofScience:* Cambridge: mit Press. Churchland, P. M. (2007). *Neurophilosophy at Work.* Cambridge: Cambridge University Press. Clark, A. (1990). "Connectionist Minds", en C. Macdonald y G. Macdonald (eds.), *Connectionism: Debates on Psychological Explanation 2* (pp. 339- 356). Cambridge: Blackwell, 1995. Clark, A. (2000). *Mindware: An Introduction to the Philosophy ofCognitive Science.* Oxford: Oxford University Press. Clark, A. (2008). *Supersizing the Mind: Embodiment, Action, and Cognitive Extensión.* Oxford University Press usa. Clark, A. y Toribio, J. (1994). "Doing without representing?", *Synthese, 101,*401- 431- Degenaar, J. y Myin, E. (2014). "Representation-hunger reconsidered", *Synthese,* 191(15). 3639-3648. Elman, J. L. (1991). "Distributed Representations, Simple Recurrent Networks and Grammatical Structure", en D. Touretsky (ed.), *Connectionist Approaches to Language Learning.* Dordrecht: Kluwer. Favela, L. H. y Martin, J. (2017). "'Cognition and dynamical cognitive science", *Minds and Machines,* 27(2), 331-355. Fink, R, Foo, P. y Warren, W. (2009). "Catching fly balls in virtual reality: A critical test ofthe outfielder problem", *Journal of Visión, 9,*1-8.



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">30</strong></p>



- Flusberg, S. J. y McClelland, J. L. (2014). "Connectionism and the Emergence ofMind", en S. Chipman (ed.), *The Oxford Handbook ofCognitive Science.* Oxford: Oxford University Press. Fodor, J. y McLaughlin, B. (1990). "Connectionism and the Problem of Systematicity: Why Smolensky's Solution doesn't Work", en C. Macdonald y
- G. Macdonald (eds.), *Connectionism: Debates on Psychological Explanation 2* (pp. 199-222). Cambridge: Blackwell, 1995. Fodor, J. y Pylyshyn, Z. (1988). "Connectionism and Cognitive Architecture: A Critical Analysis", en C. Macdonald y G. Macdonald (eds.), *Connectionism: Debates on Psychological Explanation 2* (pp. 90-163). Cambridge: Blackwell, 1995. Garson, J. (2006). "Dynamical Systems, Philosophical Issues about", en L. Nadel (ed.), *Encyclopedia ofCognitive Science.* Nature Publishing Group. Gould, J. y Gould, C. (1988). *The Honey Bee.* Nueva York: W. H. Freeman. Grossberg, S. (1995). "How Does the Brain Learn to Recognize Objects?", *Mathematical Social Sciences,* 3(30), 326-327. Grossberg, S. (2013). "Adaptive Resonance Theory: How a brain learns to consciously attend, learn, and recognize a changing world", *Neural Networks, 37,*1-47- Grossberg, S. y Versace, M. (2008). "Spikes, synchrony, and attentive learning by laminar thalamocortical circuits", *Brain Research, 1218,* 278-312. Hatfield, G. (2009). *Perception and Cognition: Essays in the philosophy ofpsychology.* Nueva York: Oxford University Press. Haugeland, J. (1991). "Representational Genera", en W. Ramsey, S. Stich y D. Rumelhart (eds.), *Philosophy and Connectionist Theory* (pp. 61-90). Nueva Jersey: lea. Hinton, G. E., McClelland, J. y Rumelhart, D. (1986). "Distributed Representations", en D. Rumelhart, J. McClelland y pdp Research Group (eds.), *Parallel Distributed Processing* 1 (pp. 77-109). Cambridge: mit Press, 1986. Hinton, G. E. y Sejnowski, T. L. (1986). "Learning and relearning in Boltzmann machines", en D. Rumelhart, J. McClelland y pdp Research Group (eds.), *Parallel Distributed Processing* 1 (pp. 61-90). Cambridge: mit Press, 1986. Horgan, T. y Tienson, J. (1989). "Representations without Rules", *Philosophical Topics, 17,*147-174. Horgan, T. y Tienson, J. (1996). *Connectionism and the Philosophy ofPsychology.* Cambridge: mit Press. Jansen, P. y Watter, S. (2012). "Strong Systematicity through Sensoriomotor Conceptual Grounding: An Unsupervised, Developmental Approach to Connectionist Sentence Processing", *Connection Science, 24,* 25-55. Marcus, G. (1998). "Rethinking Eliminative Connectionism", *Cognitive Psychology, 37,* 243-282.



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">31</strong></p>



- Marcus, G. (2001). *The Algebraic Mind.* Cambridge: mit Press. McClelland, J., Rumelhart, D. y Hinton, G. (1986). "The Appeal of Parallel Distributed Processing", en D. Rumelhart, J. McClelland y pdp Research Group (eds.), *Parallel Distributed Processing* 1 (pp. 3-44). Cambridge: mit Press, 1986. McClelland, J. y Rumelhart, D. (1981). "An Interactive Activation Model of Contexts Effects in Letter Perception: Part 1. An Account of Basic Findings", *Psychological Review, 86.* McCulloch, W. y Pitts, W. (1943). "A Logical Calculus ofthe Ideas Immanent in Nervous Activity", *Bulletin ofMathematical Biophysics, 7.* McDonald, C. (1995). "Classicism *v.* Connectionism", en C. Macdonald y
- G. Macdonald (eds.), *Connectionism: Debates on Psychological Explanation 2* (pp. 3-27). Cambridge: Blackwell, 1995. McLaughlin, B. (1993). "The Connectionism/Classicism Battle to Win Souls", *Philosophical Studies, 71,*163-190. O'Reilly, R. y Munakata, Y. (2000). *Computational Explorations in Cognitive Neuroscience: Understanding the Mind by Simulating the Brain.* Cambridge: mit Press. Petitot, J. (1995). "Morphodynamics and attractor syntax: Constituency in visual perception and cognitive grammar", en R. F. Port y T. Van Gelder (eds.), *Mind as Motion: Explorations in the Dynamics of Cognition* (pp. 227-283). mit Press. Piccinini, G. (2012). "Computationalism", en E. Margolis, R. Samuels y S. Stich (eds.), *The Oxford Handbook ofPhilosophy ofCognitive Science.* Oxford: Oxford University Press. Pinker, S. y Prince, A. (1988). "On language and connectionism: Analysis of a parallel distributed processing model oflanguage acquisition", *Cognition, 28,*73-193- Port, R. F. y Van Gelder, T. (eds.). *Mind as Motion: Explorations in the Dynamics ofCognition.* mit Press. Pylyshyn, Z. (1984). *Computation and Cognition: Toward a Foundationfor Cognitive Science.* Cambridge: mit Press. Ramsey, W., Stich, S. y Garon, J. (1990). "Connectionism, Eliminativism and the Future of Folk Psychology", en C. Macdonald y G. Macdonald (eds.), *Connectionism: Debates on Psychological Explanation 2* (pp. 311-338). Cambridge: Blackwell, 1995. Rashevsky, N. (1938). *Mathematical Biophysics: Physicomathematical Foundations ofBiology.* Chicago: University ofChicago Press. Rashevsky, N. (1940). *Advances and Applications ofMathematical Biology.* Chicago: University ofChicago Press. Rosenblatt, F. (1962). *Principies ofNeurodynamics.* Nueva York: Spartan.



<p class="ocr-page" style="text-align:right"><strong style="color:#0072bb">32</strong></p>



Rowlans, M. (1994). "Connectionism and the Language ofThough", *The British Journalfor the Philosophy ofScience, 45,* 485-503. Rumelhart, D. y McClelland, J. L. "On Learning the Past Tense of English Verbs", en D. Rumelhart, J., McClelland y pdp Research Group (eds.), *Parallel Distributed Processing 2* (pp. 217-268). Cambridge: mit Press, 1986. Rupert, R. (2006). "Representation in Extended Cognitive Systems: Does the Scaffolding of Language Extend the Mind?", en R. Menary (ed.), *The Extended Mind.* Aldershot: Ashgate Publishing Ltd. Shapiro, L. A. (2013). "Dynamics and cognition", *Minds and Machines,* 23(3), 353-375- Shea, N. (2007). "Content and its Vehicle in Connectionist Systems", *Mind and Language, 22,* 246-269. Skidelsky, L. (2016). *Representaciones mentales: Donde lafilosofía de la mente y la ciencia cognitiva se equivocaron.* Buenos Aires: Eudeba. Smolensky, P. (1988). "On the Proper Treatment of Connectionism", C. Macdonald y G. Macdonald (eds.), *Connectionism: Debates on Psychological Explanation 2* (pp. 28-89). Cambridge: Blackwell, 1995. Smolensky, P. (1991). "Connectionism, Constituency and the Language of Thought", en C. Macdonald y G. Macdonald (eds.), *Connectionism: Debates on Psychological Explanation 2* (pp. 164-198). Cambridge: Blackwell, 1995- Thelen, E., Schóner, G., Scheier, C. y Smith, L. B. (2001). "The dynamics ofembodiment: A field theory ofinfant perseverative reaching", *Behavioral and Brain Sciences, 24,*1-34. Thelen, E. y Smith, L. B. (1994). *A Dynamic Systems Approach to the Development ofCognition and Action.* Cambridge: mit Press. Townsend, J. T. y Busemeyer, J. (1995). "Dynamic representation of decision-making", en R. F. Port y T. Van Gelder (eds.), *Mind as Motion: Explorations in the Dynamics ofCognition* (pp. 101-120). mit Press. Van Gelder, T. (1998). "The dynamical hypothesis in cognitive science", *Behavioral and Brain Sciences, 21(5),* 615-628. Verdejo, V. M. (2015). "The systematicity challenge to anti-representational dynamicism", *Synthese, 192(3),* 701-722. Ward, L. M. (2002). *Dynamical Cognitive Science.* mit Press. Ward, R. y Ward, R. (2009). "Representation in dynamical agents", *Neural Networks, 22,* 258-266. Wickelgren, W. A. (1969). "Context-sensitive Coding, Associative Memory and Serial order in (Speech) behavior", *Psychological Review, 76,*1-15.