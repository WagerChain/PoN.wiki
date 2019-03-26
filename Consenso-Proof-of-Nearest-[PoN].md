# Consenso Proof of Nearest [PoN] V0.2
Por Fabio Gómez\
E-mail: [ceo@wagerchain.org](mailto:ceo@wagerchain.org)\
Actualizaciones: [https://github.com/WagerChain/PoN/wiki](https://github.com/WagerChain/PoN/wiki)\
[Version PDF](http://bit.ly/PoN_V02)

## 1. Resumen
Proof of Nearest (PoN) es una propuesta de consenso que permite crear una red no permisionada eficiente, neutral, segura, con bajo costo y libertad de participación, donde no es relevante la fuerza de cómputo y tampoco la mayor capacidad económica. Tal como lo planteó inicialmente Satoshi Nakamoto  en su White paper, PoN busca rescatar el concepto de “1 CPU = 1 Voto”, pero además hacer resistencia a mining pools, rentas de hashrate en la nube y a la ventaja que supone una mayor fuerza computacional de ASIC/GPU/FPGA. PoN genera entropía en la selección del constructor proponiendo un nuevo mecanismo de “elección aleatoria” y es resultado de una “competencia” donde en cada bloque se genera un reto que se hace exponencialmente más exigente en cuanto crezca la participación de nodos. Cada nodo existe en la red como un único, tiene la misma oportunidad que cada otro nodo y no puede sumar fuerzas con otros para favorecer su elección como constructor. Ningún nodo tiene una exigencia mínima de recursos; simplemente si no son suficientes, puede o no alcanzar a realizar la tarea que a su vez, le permita participar por ser el siguiente constructor del bloque. Si no lo logra, completa la tarea fuera de tiempo, sigue ayudando a asegurar la red de manera permanente y buscando participación efectiva en los siguientes bloques. Cuenta con capacidad de alta transaccionabilidad (TPS)  para cubrir por de más la demanda actual. La flexibilidad de PoN permite continuar escalando dinámicamente a la par que los avances en la conectividad puedan aumentar la velocidad de propagación en la red. Los tiempos cortos de construcción de bloque en PoN y los múltiples incentivos, permiten una mayor distribución de recompensa entre los mineros. La flexibilidad, incentivos, facilidad de participación, resistencia a las agrupaciones y el bajo costo, fomentan la existencia de muchos más nodos que cualquier red actual.
>El concepto de PoN puede ser en parte adaptado para optimizar otras blockchain existentes como Bitcoin sin que esta tenga que abandonar PoW, pero haciéndola mucho más eficiente alcanzando significativos ahorros de energía. Esta solución se propone en un documento aparte.

## 2. Motivación
Con cada proyecto blockchain que nace, también llegan nuevos retos con necesidades específicas que aportan a mejorar su uso, aumentar las aplicaciones, y fomentar la adopción de la tecnología. Para nuestro proyecto específico  es inherente garantizar:
*	Procesamiento de todas las transacciones
*	Construcción de bloques en periodos fijos
*	Alta tasa de transaccionabilidad
*	Masiva participación de nodos

Esto implica que al ser fija la duración de bloque, el tamaño es dinámico y todas las transacciones en dicho periodo deben ser validadas y procesadas. Si una transacción no es procesada, no queda en cola y debe ser enviada nuevamente en un periodo posterior.

## 3. El problema
Nuestro reto fue es encontrar una eficiente y segura solución alternativa que fomente la existencia de una gran red pública distribuida, resistente a agrupaciones, y donde exista descentralización absoluta. Principales retos a considerar:
* Proponer una solución efectiva al problema **“Random Leader Election”** 
* Que requiera baja capacidad computacional
* Que no permita sumar o agrupar oportunidad
* Que sea muy fácil participar. Sin votaciones, delegaciones, etc.
* Que no se dependa de HW específico (ASIC/GPU/FPGA/CPU-SGX)

En resumen, se quiere conservar el espíritu de competencia propuesto por Nakamoto con PoW pero sin fuerza de cómputo. Sin posibilidad de concentraciones de poder por capacidad computacional, económica o por delegación como en PoS y DPoS. Soluciones de mejoras como ProgPoW están orientadas a hacer resistencia a los dispositivos ASIC pero no logran abrir la puerta a la participación masiva desde dispositivos comunes como CPU’s. Otras alternativas como PoET están atadas al uso de hardware específico como Intel® SGX  que igual dificulta la participación. PoN podría entenderse como una alternativa a estas soluciones con gran flexibilidad de participación. Lo entenderemos más adelante.

## 4. La solución
La teoría de juegos, sigue siendo un factor determinante. El método debe conseguir el equilibrio de Cournot y Nash haciendo que todos los participantes asuman la misma estrategia y se asegure que prime la conveniente honestidad en la red para tener su mejor beneficio. PoN lo consigue!\
La integración del método **“PoN as Random Leader Election for Blockchain Systems”** que explico brevemente y profundizo en otro documento, garantiza entropía cumpliendo con las condiciones necesarias:
*	**Terminación:**	La elección debe finalizar en un tiempo finito.
*	**Singularidad:**	Hay exactamente un nodo líder
*	**Acuerdo:**	Los demás nodos conocen y aceptan el nodo líder

Además considera características muy favorables para las redes distribuidas no permisionadas en donde los nodos entran y salen permanentemente de la red.
*	**Tamaño:**		El método no necesita conocer el tamaño de la red
*	**Topología:**		Se adapta a cualquier topología de red
*	**Comunicación:**	Mínimo intercambio de información
*	**Dificultad:**		El método arroja una condición proporcional a la existencia de nodos que aumenta la dificultad para un atacante.

Así como en PoW todos los nodos tienen un mismo reto aunque unos lo puedan completar más rápido que otros por su fuerza computacional, en PoN todos tienen también un mismo reto, pero una única forma de solucionarlo siendo irrelevante la fuerza de cómputo. Sin embargo se mantiene el concepto de dificultad que a su vez se incrementa con el aumento de nodos que realicen este reto. La tarea es única por nodo/bloque y ninguno puede unir fuerzas para disminuir la dificultad. Para hacer resistencia a muchas réplicas de nodos distintos bajo un solo control, se agregan restricciones técnicas y económicas. Se limita la existencia de nodos por IP pública y una fórmula estima un valor en la moneda nativa que debe existir por un lapso previo y sin movimientos, como prueba de pertenencia. Se puede considerar un nuevo script estándar como _pay-to-enabler_ para crear una UTXO específica para tal fin. La llamaremos “UTXO habilitante”.\
Con PoN cualquier usuario con cualquier equipo (incluyendo CPU’s) puede hacer parte de la red simplemente teniendo su UTXO habilitante y corriendo el servicio en su equipo. El minero tendrá disponible para gastar su UTXO habilitante mientras sea honesto, y también podrá participar continuamente o por periodos de tiempo como horas laborales por ejemplo. Gastar su UTXO habilitante solo implica que no podrá reclamar si es favorecido en la competencia, perdiendo la oportunidad de ser un constructor y por ende su recompensa. Para volver a la red, deberá depositar nuevamente en su dirección y esperar a que transcurra el tiempo requerido. Pausar su participación unos minutos, horas o días implica que no procesa su “tarea” y por lo tanto está abandonando la oportunidad de ser el constructor del bloque durante ese tiempo. Puede reiniciar su trabajo cuando quiera y seguir participando normalmente.
### 4.1. Características
El protocolo PoN introduce nuevas características ajustadas a la necesidad de nuestro proyecto, pero algunas pueden ser adoptadas o no, según los requerimientos individuales.

|Característica|Descripción|
|----|----|
|Transacciones:|En los actuales protocolos las transacciones son recogidas selectivamente. Si las soluciones blockchain quieren superar a los actuales sistemas de pago centralizados, se debe hacer que todas las transacciones tengan la misma importancia y sean procesadas sin prioridades. Para nuestra solución esta característica es mandatoria.|
|Duración del bloque:|En el protocolo PoN la duración de cada bloque es fija. El periodo de minado debe ser parametrizado y puede ir desde segundos hasta minutos, pero asegurando los tiempos mínimos que requiere el protocolo para garantizar la sincronía de los nodos en transacciones recogidas.|
|Consenso:|Nuestro mecanismo exige un trabajo que asegura la red, con la misma oportunidad para cada uno de los nodos participantes. PoN genera un constructor de bloque de manera totalmente aleatoria, impredecible e inmanipulable; solo entre los nodos que están activos y procesando las transacciones.|
|Recompensa:|Las recompensas tienen mayor distribución. Dada la alta participación de nodos, las recompensas no tienen que ser altas y se reduce el costo de sostenimiento de la red. En nuestro proyecto se estiman bloques cada 5 segundos y esto equivale a 17,280\* recompensas cada 24 horas contra ~144 en Bitcoin.|
|Participación:|Existirá la mayor cantidad de mineros ya que no se necesita fuerza de cómputo, y la oportunidad de recompensa es real. Pueden ingresar, salir o pausar la minería en cualquier momento. Tampoco pueden sumar fuerzas para actuar como uno solo rompiendo los pool de minería y forzándolos a participar como nodos totalmente independientes.|

\* También puede existir método de multi-recompensa involucrando a los **mediadores**.

## 5. La Prueba de Cercanía
El algoritmo PoN se basa en un cálculo de distancia geométrica entre dos puntos localizados dentro de un espacio tetra-dimensional (4D). Cada nodo tendrá un resultado diferente pero determinístico de este cálculo y con este participará en una competencia que arrojará el nodo constructor. El nodo que calcule y reclame con la menor distancia, será el constructor.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/ef/PoN_nd2-elect-proc.png/800px-PoN_nd2-elect-proc.png)

Esta distancia representa una proporcionalidad inversa con la cantidad de nodos participantes y se  entiende como un _umbral de dificultad_ para los demás nodos. Si el universo de reclamación es desde 0 hasta una distancia máxima D, la reclamación R mínima esperada para n nodos es:

![](https://upload.wikimedia.org/wikipedia/commons/a/a1/Pon_formula_001.png)

Tener en cuenta que no se necesita conocer la cantidad de nodos participando y tampoco que todos reporten su resultado. Cada nodo reclama solo si su distancia calculada es menor que el umbral de reclamación y es menor que la reclamación menor vigente. Técnicamente se necesita solo 20 reclamaciones para elegir un ganador de entre más de 1 millón de participantes. La 1a reclamación descalifica 500 mil nodos, la 2ª descalifica otros 250 mil, la 3ª descalifica otros 125 mil, etc.\
Si llamamos n a los posibles nodos participantes y q a la cantidad de reclamaciones, entonces para q = 20 tenemos que:

![](https://upload.wikimedia.org/wikipedia/commons/2/23/Pon_formula_002.png)

Esto no limita la cantidad de reclamaciones recibidas. Pueden llegar muchas más debido a los tiempos necesarios para que cada nodo conozca la menor reclamación vigente.
### 5.1 Localización de los puntos
El primer punto (P1) se obtiene del componente x de su clave pública K _<pubKeyHash>_ que lo identifica y será permanente durante su existencia como nodo minero en la red. Esta clave debe ser la misma desde donde se derivó la dirección de reclamación de la recompensa y donde se encuentra la UTXO habilitante. Este componente de la clave tiene una longitud de 256 bits los cuales se dividirán en cuatro porciones de 64 bits cada una. En estricto orden, cada porción será la coordenada de cada uno de los cuatro ejes del espacio tetra-dimensional x, y, z y w respectivamente. El cruce de coordenadas dentro del espacio tetra-dimensional define (P1).

`Ej. Dirección: b525f289fc9f17a1d9a18d4d18440f0850c4fc938c38e871a6a5bdd781dfa039`\
`Coordenadas: x1 = b525f289fc9f17a1 y1 = d9a18d4d18440f08 z1 = 50c4fc938c38e871 w1 = a6a5bdd781dfa039`

El segundo punto (P2) contra el que se calculará la distancia o cercanía, será definido por el hash resultante del cálculo SHA256 sobre el bloque en construcción que incluirá su misma dirección de nodo en la transacción de recompensa. Un protocolo de unanimidad arroja una sola forma de construcción del bloque. A este hash resultante se le realiza el mismo tratamiento anterior dividiéndolo en cuatro porciones de 64 bits cada una que serán las coordenadas correspondientes a los ejes x, y, z y w respectivamente del punto (P2).

`Ej. Hash resultante: 6d29e07e097ae9f175d54f10124484e8d4d0a820cf795aa05ed8095eed1f9de5`\
`Coordenadas: x2 = 6d29e07e097ae9f1 y2 = 75d54f10124484e8 z2 = d4d0a820cf795aa0 w2 = 5ed8095eed1f9de5`

### 5.2 Cálculo de la cercanía
Para realizar este cálculo nos basamos en los principios básicos de geometría (teorema de Pitágoras). Sin embargo la distancia resultante con la cual se hace la reclamación estará expresada como el cuadrado de la distancia real (nd2). Esto con la finalidad de poder entregar enteros binarios ya que calcular la raíz cuadrada implicaría fracciones binarias no convenientes en la expresión. Sin embargo, aunque el resultado altera las proporciones, conserva el estricto orden en la competencia de cercanía que estamos realizando.

![](https://upload.wikimedia.org/wikipedia/commons/7/79/Pon_formula_003.png)

Para facilitar el concepto se expone este ejercicio como ejemplo en un plano bidimensional (2D), dirección de 8 bits y coordenadas de solo 4 bits:

![Cálculo de cercanía nd2](https://upload.wikimedia.org/wikipedia/commons/thumb/4/47/PoN_nd2-example_2D.png/800px-PoN_nd2-example_2D.png)

### 5.3 Compensación de oportunidad
Ahora bien, podremos detectar que un nodo cuya dirección lo ubique más cerca al centro del espacio tetra-dimensional, tendría mayor oportunidad que un nodo al cual su dirección lo ubique cerca de una de las “esquinas” de dicho espacio. Para compensar esto, y que todos los nodos tengan exactamente la misma posibilidad, el espacio será replicado en cada una de sus caras, aristas y vértices para que el nodo realice el cálculo desde todos los puntos de todos los espacios. Por ejemplo, si fuera un espacio bidimensional, se necesitaría replicar 3^2-1 = 8 veces el espacio.

![Compensación de oportunidad en PoN](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e7/PoN_nd2-replicated-spaces_2D.png/800px-PoN_nd2-replicated-spaces_2D.png)

De esta manera para un espacio tetra-dimensional (4D), resultarán un total de 3^4-1 = 80 réplicas desde las que se debe hacer el cálculo.
## 6. Trabajo de los mineros
El trabajo de los mineros consiste en realizar una tarea única cada que se está construyendo un bloque. En este trabajo, la dirección del minero es muy importante ya que cumple varias funciones.
* Es la dirección donde se deposita y prueba la pertenencia de la UTXO habilitante para poder participar.
* Es la dirección de pago donde se depositarán las recompensas.
* Es la única información que los demás mineros usarán para comprobar que es el constructor y validar el bloque.
* Define una constante dentro del proceso matemático de la competencia.
* Estará asociada con la dirección IP en las tablas de los demás mineros.

Cada minero participante, deberá realizar el siguiente procedimiento para validar un bloque. El tiempo para validación se puede extender hasta varios bloques adelante dependiendo del tiempo necesario para conseguir la sincronía necesaria de la red. Estos son los pasos:
1. Tener la UTXO habilitante en su dirección (y por el tiempo requerido).
2. Validar todas las transacciones del periodo del bloque y generar sus respectivos hashes.
3. 	Reorganizar las transacciones en estricto orden ascendente de hash y comprobar unanimidad en la raíz Merkle resultante. Un protocolo asegura esta unanimidad entre todos los nodos.
4.	Agregar en primer lugar la transacción de recompensa  a su propia dirección, y recalcular la raíz Merkle.
5.	Construir y calcular el hash del encabezado que incluye el hash previo y la distancia nd2 reclamante previa. La única diferencia debe ser la raíz Merkle ya que contiene una transacción de recompensa diferente para cada nodo. No existe NONCE .
6.	Calcular el resultado nd2 usando PoN.
7.	Solo si nd2 es menor a la reclamación menor vigente, postularse ante la red como el nuevo “constructor”.
8.	Después de cerrado el periodo de reclamación, un protocolo de unanimidad confirma a la red las menores distancia nd2 alcanzadas.
9.	Reconstruir el bloque con sus propias transacciones en memoria incluyendo la transacción de recompensa a la dirección del nodo con la reclamación ganadora.
10.	Recalcular nd2 (con P1 de nodo constructor) y si el resultado corresponde con el nd2 reclamado, se valida la “existencia de la UTXO habilitante”, y luego el bloque pasa a la cadena haciéndose verdadero por cada uno de los mineros que lo validaron.
11.	Si el resultado no corresponde, se valida la menor reclamación siguiente sucesivamente y se castiga a los reclamantes fraudulentos incluyéndolos en la lista negra .

![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/78/PoN_nd2-calc_claim.png/800px-PoN_nd2-calc_claim.png)

Cabe anotar que este proceso muy sencillo, reúne las mejores características de los protocolos actuales creando una tarea y competencia como en PoW, y solucionando los retos en la participación de PoS. También garantiza total descentralización sin delegaciones de poder ni procesos de votación como DPoS. Un minero con poder económico sólo puede aumentar sus ingresos creando muchos nodos que a su vez aseguran la red y aumentan la dificultad en la competencia. Un ASIC  será un real desperdicio de capacidad, las piscinas de minería no tienen sentido al no ser posible enviar los fondos a una dirección administradora que sería diferente de la propia, y las granjas de minería no son viables al no ser necesario hashrate ni haber ninguna forma de demostrar que se está realizando el trabajo contratado. La única opción viable es el Cloud Computing que también resulta ser beneficioso como se podrá entender más adelante.

El resultado nd2 de miles de procesamientos por miles de nodos honestos, también arroja un resultado numérico que incrementa la dificultad para alguien que quiera asegurar tener bajo su poder el nodo constructor. Matemáticamente es un resultado de azar donde la probabilidad 50% de alcanzar la menor distancia solo se puede lograr teniendo igual número de nodos que los honestos existentes aunque no se conozcan. Esto implica que tener el 50% de los nodos en la red, solamente significa el 50% de probabilidad de ser el constructor de un bloque; y si pensamos en asegurar, digamos 3 bloques continuos, esta probabilidad disminuye al 12.5%. Sin embargo, esto solo daría posibilidades de ser el reclamante pero no permite manipular o eliminar ninguna transacción como veremos en el protocolo de unanimidad.
## 7. Otras consideraciones
### 7.1 Habilitación de los nodos
Dado que el espíritu de PoN es eliminar por completo la oportunidad que daría tener más fuerza de cómputo, los mineros podrían buscar otras alternativas que les hiciera aumentar la probabilidad de obtener la recompensa por cerrar un bloque. Una de estas alternativas podría ser crear muchas máquinas virtuales (VM) dentro de un solo equipo. En teoría, no debería importar si pensamos que n máquinas virtuales realmente están haciendo las veces de n nodos que a su vez están ayudando a custodiar y verificar la información independientemente. Además están aportando a construir más resultados de cercanía que hacen más difícil el reto para un atacante. Sin embargo, esto afectaría la posibilidad de los nodos que realizan el proceso desde ordenadores únicos de casa u oficina y nuevamente se perdería el espíritu democrático de PoN. Para evitar esto, se plantea en primera medida limitar el número de nodos bajo una misma dirección IP pública. Y segundo, sin llegar a ser una prueba de participación estacada, exigir la existencia de la UTXO habilitante que cumple importantes funciones.
### 7.2 UTXO habilitante
Esta transacción de salida se construye con un script especial que identifica su función y habilita restricciones de gasto. Si la dirección que la contiene es incluida en la lista negra, esta será bloqueada temporal o permanentemente. El gasto de una UTXO habilitante solo se hace efectivo después de N bloques. Esto con la finalidad de extender el periodo de inclusión en la lista negra si se detecta como nodo fraudulento. Veremos la importancia de esta restricción en caso de un ataque.\
El saldo en una UTXO habilitante puede fijarse o ser considerado dinámicamente de acuerdo al umbral arrojado por la cantidad de nodos participando. En cualquier caso debe suponer una enorme inversión con riesgo de pérdida para un posible atacante.
La existencia de UTXO habilitantes funciona también como una métrica de nodos y valor respaldando la seguridad de la red.
### 7.3 Registro de transacciones
Cada nodo está obligado estampar el tiempo de recepción con su propio reloj, a verificar la cuenta, la firma y validar la transacción solicitada antes de propagarla a sus pares conectados. También debe enviar el hash de la transacción directamente a los nodos mediadores que están procesando el protocolo de unanimidad.
### 7.4 Selección de transacciones
El diseño está orientado a recoger todas las transacciones y un protocolo define unanimidad y orden en la construcción. Esto limita la búsqueda de más oportunidades cambiando o combinando la cantidad y/o el orden de transacciones recogidas. En PoN no existe el NONCE y aunque cada nodo construye el bloque independientemente, la única diferencia posible es su misma transacción de recompensa que también se construye de una única forma.
### 7.5 Creación del Bloque
Cada nodo estará obligado a validar cada una de las transacciones ya que no recibe el bloque completo y en cambio, debe estar seguro de obedecer el protocolo de unanimidad para construir el mismo bloque que los demás nodos so pena de hacer una reclamación inválida que le hará perder o congelar temporalmente su UTXO habilitante. Cada reclamación de recompensa solo se hace informando su propia dirección y la distancia reclamada a los nodos que están procesando el protocolo de unanimidad. De esta forma, los demás nodos no pueden recibir un bloque o transacción fraudulenta ya que con las mismas transacciones recogidas independientemente, construirá el bloque nuevamente agregando la transacción de recompensa del reclamante, procesándolo y verificando que la distancia reclamada es la correcta. Si todo coincide, pasa a ser bloque válido dentro de su cadena.
### 7.6 Tamaños de bloque
Siendo los periodos de duración de bloque fijos, es evidente que el tamaño del bloque debe ser dinámico. La pregunta es: **¿Hasta qué tamaño?**\
PoN tiene una gran ventaja y es que el proceso de construcción del bloque se puede realizar en tiempos muy pequeños, generando a su vez, bloques pequeños. Sin tener en cuenta los tiempos de propagación necesarios (que veremos en Tiempos de Bloque) pensemos en que la tecnología nos permite fácilmente construir bloque de 8 MB sin mayores problemas y para nuestro caso, esto puede suceder cada 5 segundos. Para Bitcoin las transacciones básicas ocupan entre 200 y 500 bytes dependiendo del número de direcciones involucradas. Asumamos el mayor valor y estimamos que:

![](https://upload.wikimedia.org/wikipedia/commons/8/85/Pon_formula_004.png)

Este valor de 3,355 TPS supera ampliamente la tasa de transacción efectiva actual de Visa que se estima en 2,000 TPS. Así que PoN garantiza de lejos las altas tasas de transaccionabilidad que son demandadas hoy como canal de pago, y además tiene capacidad de escalar dinámicamente siendo mantenida por los nodos que tienen los recursos necesarios para atender esa demanda. Así se incentiva a los demás nodos a que mejoren sus recursos de conectividad y almacenamiento sin excluirlos de la red en ningún momento. Todo esto ocurre sin ninguna necesidad de actualización en el código.
### 7.7 Tiempos de bloque
Los tiempos se deben parametrizar inicialmente y pueden ir desde segundos hasta minutos. Los tiempos cortos pueden brindar mayor eficiencia en TPS con bloques de menor tamaño y acelerar al tiempo de confirmación para el usuario. En nuestro proyecto además tenemos la necesidad de generar hashes de cierres de bloque continuamente.
También se debe considerar que los avances brindarán en muy poco tiempo la facilidad de crear bloques en periodos muy cortos, tal vez mili segundos. Por ahora nos tenemos que enfocar en tener el tiempo necesario para conseguir la sincronía de la red y la unanimidad en las transacciones listadas para procesar en cada bloque. Recordemos que todos los nodos deben llegar a una misma raíz Merkle de las transacciones a procesar antes de incluir la propia transacción de recompensa.\
PoN ha estimado tres lapsos de tiempo dentro de cada periodo para asignarlos a una tarea cada uno: Sincronización, concurso y validación. Es claro que la validación es la que menor tiempo requiere, seguida del concurso donde se presentarán las “reclamaciones” y el que merece el mayor tiempo es la sincronización. Por esta razón se propone una relación porcentual sobre cualquiera que sea el tiempo definido. 80% sincronización, 15% concurso y 5% validación. Para nuestra propuesta inicial de 5 segundos se entendería así:

![Tiempos de validación en PoN](https://upload.wikimedia.org/wikipedia/commons/thumb/2/2b/PoN_block_time.jpg/800px-PoN_block_time.jpg)

Aunque el procesamiento es mínimo y los nodos tienen muy baja carga computacional, se puede considerar también desplazar la construcción y validación del bloque más al futuro para agregar tiempo a la sincronización, o incluso dilatar el tiempo hasta 2 bloques de procesamiento. Sin embargo esto agregaría tiempo a la confirmación de transacción procesada aunque es mínimo.
### 7.8 Protocolo de unanimidad
El protocolo lo ejecuta 11 nodos que llamaremos **“mediadores”**. Se sigue haciendo aprovechamiento de la entropía generada en PoN. Aunque solo se necesitan pocas reclamaciones de distancia nd2 para conseguir ser el constructor, es seguro que llegará un gran número debido a los retardos que tienen los nodos en conocer la reclamación menor actual. Los nodos que hicieron las once (11) menores reclamaciones en el bloque n-1, serán los mediadores en el bloque n. Entre estos, se activa un protocolo que garantiza unanimidad y se genera una tabla con las transacciones a procesar. Al finalizar, se replica a la red el árbol Merkle resultante para que cada nodo la pueda validar contra su propia raíz y eliminar o solicitar las diferencias en transacciones. Nótese la entropía en la selección de estos 11 nodos así como la certeza de que están activos. Tampoco hay posibilidad de predecirlos o que logren acuerdos previos. El protocolo se puede ejecutar con menos participantes si no se integran los 11 mediadores. Para fomentar la participación completa se contempla recompensar en la transacción siguiente y/o castigar su ausencia con bloqueo temporal.   
### 7.9 Recepción de reclamaciones
Para evitar que lleguen reclamaciones tardías desestabilizando la unanimidad, los once nodos mediadores también activan un protocolo que define en consenso las reclamaciones válidas de entre las recibidas en el límite de tiempo destinado para esto. Son estos los encargados de replicar a la red la distancia ganadora y su correspondiente dirección para que cada uno pueda validar y asegurar el bloque.
### 7.10 Almacenamiento
Aunque los bloques inicialmente serán muy pequeños, al hacer el ejercicio con una estimación al límite de bloques de 8 MB cada 5 segundos obtendríamos un resultado de casi 50 TB por cada año (ignorando los encabezados). Esta es una carga muy alta para los nodos comunes a los que pretendemos facilitar la participación.

![](https://upload.wikimedia.org/wikipedia/commons/0/01/Pon_formula_005.png)

Tener en cuenta que este es un cálculo extremo. Por ahora se espera que todos los nodos puedan mantener una copia completa de la cadena hasta que la carga exija realizar una distribución. Para esto se está estudiando un modelo híbrido entre full y light node. Si en el futuro un nodo necesita reclamar espacio, se permitirá almacenar solo algunos bloques específicos pero manteniendo los encabezados de toda la cadena. Para garantizar una distribución total y balanceada de la cadena se aprovecha la existencia fija de la dirección del nodo en formato de 256 bits. Teniendo en cuenta los últimos n bites de la dirección, se solicita al nodo conservar todos los bloques cuyo hash, también termine en los mismos n bites. Solo considerando n=8 (1 byte) ya tenemos una distribución de 2^8 = 256. Lo que reducirá ampliamente el almacenamiento.

![](https://upload.wikimedia.org/wikipedia/commons/b/b4/Pon_formula_006.png)

Esto supone algunas otras exigencias del modelo como seleccionar pares por complemento y no por cercanía o por latencia, intercambio inmediato de transacciones en historia, etc.
### 7.11 Bifurcaciones
En teoría no deberían existir bifurcaciones a excepción de un aislamiento de la red que es poco probable. Sin embargo se debe considerar una solución. Dado que los periodos de bloques son fijos, no habrá cadena más larga en caso de una bifurcación y tampoco una prueba de trabajo mayor. En cambio, se podrá saber qué cadena ha sido validada por más nodos estimando la suma algebraica de las distancias de reclamación (nd2) resultantes desde la bifurcación. La distancia de reclamación de cada bloque hace parte del encabezado en el bloque posterior. La suma más corta será la cadena válida. Mientras más nodos honestos validen, la distancia de reclamación (nd2) será mucho menor siendo mucho más exigente para un atacante superar esta exigencia.

![Resolución de bifurcaciones](https://upload.wikimedia.org/wikipedia/commons/thumb/1/10/PoN_fork_resolution.png/800px-PoN_fork_resolution.png)

## 8. Análisis
Consideraciones a tener en cuenta y abiertas a discusión con la comunidad.
### 87.1 Sobre los pool de minería
El protocolo elimina el poder de sumar las oportunidades bajo un único nodo frente a la blockchain como en PoW. De esta manera todos estarán obligados a funcionar como nodos independientes y esto aumentará la cantidad de nodos de minería en la red. Si desearan compartir utilidades, deberán hacerlo bajo acuerdos ajenos a la red y con mecanismos externos de confianza ya que la recompensa llegará a la única dirección del nodo reclamante y poseedor de la UTXO habilitante. Además el mecanismo de pagos distribuidos en cortos lapsos, no fomenta la existencia de este tipo de agrupaciones.
### 8.2 Sobre ataque 51%
Un ataque de este tipo no es viable. En PoN se necesita mucho más que el 51% para dominar la cadena. Un atacante tendría que conseguir por lo menos las seis menores distancias de reclamación para manipular el protocolo de unanimidad eliminando o alterando sus transacciones. Teniendo en cuenta que la facilidad de participación, sumado al rompimiento de los pool de minería aumenta considerablemente la existencia de nodos, será extremadamente difícil, costoso y arriesgado para éste, igualar y superar la cantidad de nodos honestos. Puede incluso desconocer la cantidad real de nodos trabajando ya que muchos solo son visibles al momento de reclamar una recompensa. Sin embargo están en la oscuridad trabajando y aumentando la dificultad para el atacante. Si existieran 500 mil nodos honestos, un atacante tendría que crear +500 mil direcciones diferentes, depositar y crear las UTXO habilitantes en cada una de ellas, esperar el tiempo reglamentario y crear 500 mil nodos con diferentes IP, con la probabilidad solo de ~1.56% de alcanzar las distancias más cortas requeridas para construir su bloque fraudulento.\
En probabilidad esto es una combinación donde se deben obtener _**k**_ de _**n**_ resultados. Siendo _**k**_ las reclamaciones requeridas y _**n**_ la cantidad de resultados generados por _**N**_ nodos activos, las posibles combinaciones _**C**_ serían:

![]( https://upload.wikimedia.org/wikipedia/commons/2/2a/Pon_formula_010.png)

Para estimar la probabilidad de éxito de un atacante alcanzando las 6 menores reclamaciones, se debe considerar como combinaciones posibles las que generen todos los nodos (honestos + atacantes) y como intentos, las combinaciones que genere solo el atacante. Llamaremos _**h**_ a los nodos honestos y _**a**_ a los nodos de taque. Para estimar la probabilidad de éxito _**PE**_ de un atacante:

![](https://upload.wikimedia.org/wikipedia/commons/8/8b/Pon_formula_008.png)

Si se presentara un ataque con un equilibrio 50/50 de nodos honestos/fraudulentos, la probabilidad de éxito sería solo de ~1.56% como se aprecia en la siguiente tabla:

|Nodos honestos [h]|Nodos ataque [a]|Prob. de Éxito [PE]|% Éxito|
|-----------:|-----------:|-----------:|-----------:|
|1,000|1,000|0.01550793|1.55079300%|
|10,000|10,000|0.01561328|1.56132824%|
|100,000|100,000|0.01562383|1.56238281%|
|1,000,000|1,000,000|0.01562488|1.56248828%|

Si el atacante quisiera alcanzar una probabilidad de éxito de solo el 50% tendría que sumar bajo su control 8.17 veces la cantidad de nodos honestos:

|Nodos honestos [h]|Nodos ataque [a]|Prob. de Éxito [PE]|% Éxito|
|-----------:|-----------:|-----------:|-----------:|
|1,000|8,170|0.50006831|50.00683120%|
|10,000|81,700|0.50015847|50.01584719%|
|100,000|817,000|0.50016749|50.01674850%|
|1,000,000|8,170,000|0.50016839|50.01683863%|

Si deseamos visualizar de otra manera, llamaremos a las reclamaciones ganadoras en su orden r1, r2, ···, r6, siendo r1 la menor reclamación. Tendríamos que la probabilidad de éxito PE para un atacante con el 50% de nodos en la red es:

![](https://upload.wikimedia.org/wikipedia/commons/7/79/Pon_formula_009.png)

### 8.3 Sobre ataque Sybil
En edición_
### 8.4 Sobre ataque Eclipse
Técnicamente un ataque de este tipo pretende aislar a un usuario específico para conseguir que éste último tenga una distorsión de la realidad de toda la red. Puede ser usado para engañar a un comercio haciéndole ver como efectiva una transacción que no se ha registrado en el resto de la red. Así el atacante consigue obtener por ejemplo un bien físico y luego de cesar el ataque, el comercio verá desaparecer la transacción de pago al conectarse a la red real. Pues bien, similar a la dificultad que existe en PoW, el protocolo PoN mantiene un umbral de dificultad basado en la historia de reclamaciones. Si los nodos que están validando esta transacción no cumplen con una reclamación menor a este umbral, la transacción no se considera confirmada.
### 8.5 Varias
En PoW un nodo fraudulento gana el “pulso” y hace que se acepte su cadena sin posibilidad de rechazo por parte de los nodos honestos. Pues ya nunca podrán reconstruir la prueba de trabajo de varios bloques atrás para superarlo en longitud si están trabajando en la nueva cadena. El ataque termina y el fraude quedó consumado.
En PoN un ataque es más complejo. Técnicamente el atacante se enfrenta en cantidad a miles de nodos desconocidos entre ellos pero que son comunidad con el interés común de sostener segura la red. A diferencia de PoW, en PoN los nodos honestos detectan el ataque pero conocen las transacciones de fraude y aunque el protocolo los obligue a aceptar la cadena que menos suma reclamación (si el atacante la llegase a conseguir), pueden seguir trabajando paralelamente sobre las dos cadenas manteniéndolas hasta que cese el ataque y hacer regresar luego la cadena honesta quedando el fraude sin efecto y sí con muchos saldos castigados. Tener en cuenta que los nodos honestos realizan esta tarea por el interés común pero sin ninguna posibilidad de ponerse de acuerdo entre ellos. Además los nodos honestos construyen cada bloque desde las transacciones recibidas y no aceptarán eliminar o alterar una transacción que ya existe en el tiempo para ellos. En resumen, un atacante debería mantener sus nodos indefinidamente para sostener su fraude y esto sería como usurpar el control de la red afectando sus propios intereses al aprovecharse de una red honesta y segura.

## 9. Retos
Esta es una propuesta inicial que podrá ser modificada y mejorada para nuestra necesidad específica. También hay muchas formas de adaptar y aprovechar el concepto para mejorar otras blockchain existentes.

## 10. Conclusión
Proof of Nearest es un método de consenso totalmente novedoso que soluciona los problemas de delegación consiguiendo entropía en los nodos que ejecutan protocolos de unanimidad y reclamaciones pero con mínimo poder de manipulación de la información. También soluciona todos los problemas de costo medioambiental y económico que supone una prueba de trabajo por fuerza bruta. Una red PoN tendrá muchos mejores incentivos y flexibilidad que facilitarán una participación masiva. Los mecanismos del protocolo sumado a la alta participación, consiguen una red más segura que cualquiera otra propuesta.

## 11. Sección de preguntas frecuentes:
#### P/ ¿Por qué cuatro dimensiones?
>R/ Añade entropía y genera una longitud conveniente en el resultado nd2.

#### P/ ¿Cuándo se implementará?
>R/ Después de validarla y corregir vulnerabilidades, será la base para el proyecto WagerChain

#### P/ ¿Puedo aportar a mejorar el protocolo?
>R/ Todos los aportes son bien recibidos y luego de evaluación, podrían ser integrados.

#### P/ ¿Puedo hacer parte del proyecto?
>R/ Queremos construir una gran comunidad. Escríbenos a pon@wagerchain.org.

#### P/ ¿Qué lenguaje se usará en el desarrollo?
>R/ Principalmente Python.

*[ASIC]: Application-specific Integrated Circuit

*[FPU]: Graphics Processing Unit

*[FPGA]: Field-programmable Gate Array

### Copyright

Copyright ©2018-2019 by Fabio Gómez <ceo@wagerchain.org>\
Holder ID sha256: `9a42d006673d30a3ef4351dfb3b05e04c49e518a254a8253159e177c3b342850`\
Proof in BTC Tx: `0f9c9a32adc20eea24039c6327a4e611da49c67143d9a022a9882bdffee1394a`\
This document is dual-licensed under the [Creative-Commons BY-SA license v4.0](https://creativecommons.org/licenses/by-sa/4.0/) and the [Open Publication License v1.0](http://www.opencontent.org/openpub/) with the following license-options:\
Distribution of substantively modified versions of this document is prohibited without the explicit permission of the copyright holder. Distribution of the work or derivative of the work in any standard (paper) book form is prohibited unless prior permission is obtained from the copyright holder.