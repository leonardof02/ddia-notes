## Linearizabilidad

La linearizabilidad es una característica de sistemas distribuidos que a diferencia de sistemas con consistencia eventual, si ocurre una escritura en la base de datos, el sistema debe actuar de manera que todos los nodos se enteren nadamás ocurrir, no deben haber lecturas de datos desactualizados y de cachés que no tengan todavía los datos escritos.

### Ejemplos de sistemas

Sistemas que sí son linealizables: Aquellos basados en Two-Phase Locking (2PL) o ejecución serial real, porque bloquean el acceso hasta que la operación termina.

Sistemas que NO son linealizables: El Serializable Snapshot Isolation (SSI). ¿Por qué? Porque el SSI usa snapshots (fotos del pasado) para que las lecturas no bloqueen a las escrituras. Por definición, leer una "foto" antigua viola la garantía de recencia de la linealizabilidad.

### Cuando usar la Linearizabilidad

#### Lock distribuido

En sistemas Single Leader es vital evitar que dos nodos crean ser el líder a la vez. Para elegir un líder, se suele usar un Lock distribuido: el primero que lo agarra, manda. Este bloqueo debe ser linealizable. Si no lo fuera, dos nodos podrían consultar el estado del bloqueo, recibir una respuesta antigua que dice "está libre" y ambos intentarían ser líderes simultáneamente.

#### Creación de datos con Unique Constraint

Cuando un sistema exige que algo sea único (como un nombre de usuario, un email o una ruta de archivo), se necesita linealizabilidad. Si dos personas intentan registrar el usuario Juan al mismo tiempo, el sistema debe actuar como un Compare-and-Set atómico. Sin linealizabilidad, ambos podrían ver que el nombre está "libre" en diferentes réplicas y el sistema acabaría con dos cuentas duplicadas.

#### Canales de entrada de datos múltiples

En el caso por ejemplo de un sistema de comprimir fotos, puede haber una cola de mensajes y un servicio de almacenamiento que cuando subes una foto esta se guarda y la cola de mensajes manda un mensaje al servicio de comprimir. O sea que tiene 2 canales por los cuales llegan datos.

Puede pasar que el mensaje llegue antes de que se guarde la foto, intentando comprimir una foto aún inexistente, esto se resuelve con Linearizabilidad.

#### Otras situaciones

Bancos: Evitar que un saldo sea negativo.
Stock: No vender más productos de los que hay en el almacén.
Reservas: No vender el mismo asiento de avión a dos personas.

### Implementar Linearizabilidad

Las únicas 2 formas de implementar este comportamiento en un sistema distribuido son:

1. Que el sistema de replicación sea Single Leader y que todas las queries vayan al Leader o a Followers con actualización síncrona. El problema de esto es que si ocurre que un Leader sigue siendo leader luego de que la red lo ha aislado si responde a las lecturas puede entregar datos obsoletos rompiendo la Linearizabilidad.

2. Implementando Algoritmos de consenso Linearizables. Aunque se parecen a la replicación Single Leader, estos incluyen mecanismos internos para evitar el split brain y las réplicas desactualizadas. Son la base más segura para implementar almacenamiento linealizable y tolerante a fallos. Sistemas como etcd y Zookeeper están diseñados para esto.

> [!warning]
> Replicación Leaderless y MultiLeader no son linearizables ya que necesitan resolución de conflictos y pérdida de datos al resolver estos conflictos, aunque en MultiLeader es posible implementar una cierta linearizabilidad para operaciones de read y write afectando el performance haciendo que siempre se haga un read repair, aunque esto no garantiza que las operaciones compare and set sean linearizables

### Costo de la Linearizabilidad

En sistemas distribuidos siempre ocurre que la red falla así que hay que decidir entre 2 cosas, ¿si la red falla que priorizamos?:

1. Disponibilidad: Si queremos que los servicios respondan a los clientes aún así la red esté no disponible necesitamos implementar sistemas resistentes que no son linearizables, estos sistemas tienen consistencia eventual y los datos pueden demorarse en ser actualizados.

2. Consistencia: Sistemas linearlizables que mantienen una alta consistencia pero que para ello debe haber comunicación entre los nodos, si no la hay el sistema puede fallar y quedarse "bloqueado", o sea sacrificar disponibilidad.

	También se ha demostrado que la Linearizabilidad es lenta y al evitarla también se está priorizando el rendimiento por sobre la consistencia. Hay que evaluar bien si el sistema necesita Linearizabilidad.

#### Teorema CAP

El Teorema CAP establece que ante una Partición de red (P), debes elegir entre:

1. Consistencia total sin disponibilidad (C): (En este contexto, Linealizabilidad). El sistema se detiene y no responde hasta garantizar consistencia máxima o sea siempre vas a tener los datos actualizados pero debes esperar a que la red vuelva a responder porque sin red está caído y no funciona.

2. Disponibilidad total con consistencia eventual (A): Siempre responderá el sistema pero si la red se cae responderá con datos viejos hasta que eventualmente pueda actualizarse ya que la red se recuperó. Siempre reponde pero no actualizado, en algún momento se actualizará.

## Orden y causalidad

### Causalidad

La garantía de la causalidad en un sistema significa que la causa debe ocurrir antes que el efecto en una acción determinada. En computación, esto se traduce en que un nodo no puede responder a una información que aún no ha "visto" o que el sistema no puede mostrar una respuesta antes que la pregunta.

#### Violaciones a la causalidad

1. Lecturas de Prefijo Consistente: Ver una respuesta en un chat antes de que aparezca la pregunta.

2. Replicación entre Líderes: Intentar actualizar una fila que, el sistema aún no ha creado (seguramente por problemas de red)

3. Escrituras Concurrentes: Si la operación A ocurre antes que B, B puede depender de A. Si son concurrentes, no hay vínculo causal.

4. Snapshot Isolation: Un "snapshot" es consistente solo si incluye tanto el efecto como todas las causas que lo precedieron.

5. Write Skew: Cuando una acción (como dejar una guardia médica) depende de una observación previa (ver que otro médico sigue activo).

### Orden total vs. Orden Parcial

#### Orden Total (Linearizabilidad)

En un sistema linearizable, el sistema se comporta como si hubiera una sola copia de los datos y una única línea de tiempo. No existe la concurrencia real: todas las operaciones se alinean en una secuencia estricta. 

> [!tip]
> Todo sistema Linearizable también es a su vez causal (de orden parcial)

Mantener el orden total tiene un costo excesivo en rendimiento ya que requiere de una coordinación constante entre nodos para ejecutar cualquier operación de escritura.

Se ve afectada por el Teorema CAP; si hay una partición de red, el sistema linealizable debe detenerse para mantener la consistencia. En sistemas distribuidos geográficamente, los retrasos de red hacen que la linearizabilidad sea extremadamente lenta.

#### Orden Parcial (Causalidad)

La causalidad no ocurre en forma de una línea recta, sino una estructura ramificada (como un grafo). Si $A$ causó $B$, están ordenados ($A \to B$).
Los eventos concurrente pueden ocurrir si dos operaciones no saben la una de la otra, son incomparables. No hay un "antes" o "después" definido.

La causalidad permite que la línea de tiempo se divida y se fusione, similar a cómo funciona un sistema de control de versiones.

### Consistencia causal

Es un tipo de consistencia, que es similar a la eventual ya que no requiere que haya 100% de disponibilidad para funcionar pero que respeta el orden de causa efecto. Es la mejor alternativa si se quiere que todo esté en orden pero se desea un mejor rendimiento.

> [!tip]
> Muchas aplicaciones que creemos que necesitan linealizabilidad, en realidad solo necesitan consistencia eventual que se respete el orden de causa y efecto o sea Consistencia Causal

#### Como se capturan las dependencias causales

Para garantizar la causalidad, el sistema debe rastrear activamente qué datos fueron leídos antes de cada escritura y obligar a las réplicas a procesar las causas antes que los efectos. A continuación hay una serie de métodos para capturar dependencias causales.

##### Esperar por los antecesores

Para mantener la consistencia causal, el sistema debe asegurar que las operaciones se procesen en el orden correcto en todas las réplicas. Si una operación $B$ depende de $A$, cualquier réplica que reciba $B$ debe verificar si ya procesó $A$. Si $A$ aún no ha llegado (por retrasos de red), la réplica debe poner en espera a $B$ hasta que $A$ sea procesado.

##### Conocimiento de un nodo

Preguntar al nodo si ya conocía de un dato. Si un usuario leyó el valor $X$ y luego escribió el valor $Y$, existe una relación causal ($X \to Y$). El autor lo compara con una investigación de fraude: ¿Sabía el CEO sobre el evento $X$ cuando tomó la decisión $Y$?

##### Vectores de versión

Con este tipo de estructura de datos se puede encapsular el dato junto con todas sus dependencias causales.

### Implementando consistencia causal

#### Números de secuencia

Rastrear cada dependencia causal (qué leyó el cliente antes de escribir) es costoso y genera mucho overhead (sobrecarga de datos). La solución práctica es usar números de secuencia o relojes lógicos.

Un número de secuencia es compacto y proporciona un orden total. La meta es que este orden total sea consistente con la causalidad: si $A$ ocurrió antes que $B$, entonces $A$ debe tener un número de secuencia menor que $B$.

En un sistema con un solo líder (Single-leader), esto es fácil: el líder incrementa un contador por cada operación en su log de replicación.

##### Problemas con los numeros de secuencia

Cuando no hay un solo líder (sistemas multi-líder o leaderless), generar números que respeten la causalidad es difícil:

1. Pares e Impares / IDs de Nodo: Si el Nodo A genera números pares y el Nodo B impares, un nodo puede estar procesando operaciones mucho más rápido que el otro. Un número mayor no garantiza que la operación ocurrió después en términos causales.

2. Relojes Físicos (Time-of-day): Debido al clock skew (desviación del reloj), una operación que ocurrió después puede recibir una marca de tiempo menor. Esto es lo que causa problemas en métodos como Last Write Wins (LWW).

3. Bloques de números preasignados: Si el Nodo A usa el bloque 1,001-2,000 y el Nodo B el bloque 1-1,000, una operación en B que dependa de una en A tendrá un número menor, violando la causalidad.

Aunque los métodos descentralizados (bloques, IDs de nodo) escalan mejor que un líder único, fallan en capturar la relación de causa y efecto. Para solucionar esto sin un líder único, se requieren mecanismos más sofisticados como los relojes de Lamport.

#### Lamport Timestamp

Es una técnica fundamental para generar un orden total que sí respeta la causalidad, superando las limitaciones de los generadores simples.

Un sello de tiempo de Lamport es un par simple: `(valor del contador, id del nodo)`. Aunque dos nodos tengan el mismo número en su contador, el ID del nodo actúa como "desempate", haciendo que cada sello sea único. Para saber cuál es "mayor", primero comparas los contadores. Si son iguales, comparas los IDs de los nodos.

Lo que diferencia a Lamport de un simple contador es cómo se propaga el conocimiento:

1. Cada nodo y cada cliente rastrea el valor máximo del contador que ha visto hasta el momento.

2. Sincronización: Cada vez que un cliente envía una solicitud o un nodo responde, incluye su valor máximo.

3. Salto hacia adelante: Si un nodo recibe un mensaje con un contador mayor al suyo, actualiza inmediatamente su propio contador a ese máximo antes de realizar la siguiente operación.

Ejemplo: Si el Cliente A recibe un contador de 5 del Nodo 2 y luego se comunica con el Nodo 1 (que apenas iba por el contador 1), el Nodo 1 salta directamente al 5. Su siguiente operación será la número 6. Esto garantiza que la relación de "causa y efecto" se refleje en números siempre crecientes.

> [!tip] 
> El artículo de Leslie Lamport de 1978 donde se describe esto es uno de los más citados en toda la historia de las ciencias de la computación.

##### Problemas de los Lamport Timestamp

Existe una limitación crítica de los relojes de Lamport: aunque sirven para ordenar eventos después de que han ocurrido, no sirven para tomar decisiones en tiempo real.

Imagina que dos usuarios intentan registrar el mismo nombre de usuario simultáneamente. Con Lamport, podrías decidir quién ganó comparando los sellos de tiempo una vez que tengas todas las solicitudes, pero el sistema necesita decidir en el momento si acepta o rechaza el registro.

Cuando un nodo recibe una solicitud, no puede saber si en ese mismo instante otro nodo está procesando una solicitud idéntica con un sello de tiempo menor.

Si un nodo intentara "preguntar" a todos los demás antes de decidir, el sistema dejaría de ser tolerante a fallos: si un solo nodo falla o hay un retraso de red, todo el sistema se detendría. No puedes declarar un ganador si existe la posibilidad de que otra operación "se cuele" antes en la línea de tiempo.

Para resolver este dilema —saber cuándo una operación es la siguiente en el orden y que nadie más puede adelantarse— se requiere un protocolo más robusto llamado Total Order Broadcast

#### Total Order Broadcast

El Total Order Broadcast es un protocolo de intercambio de mensajes que garantiza que todos los nodos reciban los mismos mensajes en exactamente el mismo orden.

Una vez que un mensaje se entrega en una posición del orden, no se puede "retroceder en el tiempo" para insertar un mensaje olvidado. Funciona como una lista que solo permite añadir elementos al final (append-only), similar a un historial de transacciones bancarias o un log de replicación.

Servicios como ZooKeeper y etcd implementan este protocolo. Existe una conexión profunda entre el orden total y alcanzar el consenso entre nodos.

##### Casos de uso de Total Order Broadcast

1. Replicación de Base de Datos: Si cada réplica de una base de datos procesa las mismas escrituras en el mismo orden, todas las copias serán idénticas (esto se llama State Machine Replication).

2. Consenso (ZooKeeper y etcd): Herramientas como ZooKeeper utilizan orden total para que todos los servidores se pongan de acuerdo en quién es el "líder" o quién tiene un "bloqueo" sobre un recurso.

3. Transacciones Serializables: Permite que operaciones complejas en diferentes particiones de una base de datos se ejecuten de forma coherente.

##### Implementación de total order broadcast

Un nodo mantiene un log de todas las escrituras que están ocurriendo, en cada escritura lo va actualizando, y otros nodos van obteniendo datos de este log a medida que lo van necesitando, el log es la fuente de la verdad.



## Problemas de consenso

En sistemas distribuidos muchas veces necesitamos que los nodos se pongan de acuerdo en algo. Por ejemplo para seleccionar un líder en Single Leader Replication y evitar el Split Brain o Realizar un commit atómico en transacciones multinodo.

> [!important]
> El Teorema FLP dice que es imposible que un algoritmo de consenso siempre sea correcto en el modelo asíncrono. Sin embargo es posible que un algoritmo de consenso si pueda ser correcto rompiendo el modelo usando timeouts o herramientas como Zookeeper.

### Two-Phase Commit (2PC)

> [!warning]
> El Two-Phase Commit (2PC) no es el mejor algoritmo de consenso para transacciones distribuidas, pero es perfecto para entender las bases de cómo funciona otros más complejos como Raft

#### Problema que resuelve

A diferencia de una transacción en un solo nodo que es recuperable y altamente segura gracias al Write-Ahead Log, cuando una transacción involucra a varios nodos (por ejemplo, en bases de datos particionadas), ya no basta con enviar una orden de commit a todos por igual.

Algunos nodos pueden fallar y otros aceptar el commit debido a fallos de red, esto introduce inconsistencias. 

Debido a que el commit es irrevocable, un nodo solo tiene permitido confirmar si está 100% seguro de que todos los demás nodos involucrados también lo harán. Y es aquí donde entra el 2PC.

#### Algoritmo de 2PC

El 2PC es un algoritmo diseñado para que varios nodos se pongan de acuerdo en confirmar (commit) o abortar una transacción. Se utiliza en bases de datos distribuidas y en estándares como XA transactions (comunes en Java).

A diferencia de las transacciones en un solo nodo, aquí aparece un componente central llamado Coordinador (o Transaction Manager). Su función es orquestar a los nodos participantes.

El proceso se divide en dos pasos críticos, funcionando de forma similar a una ceremonia de matrimonio:

![](attachment/8a7ebf0732f3348bf4983035db266e94.png)

- Fase 1: Prepare
	El coordinador envía una solicitud de preparación a todos los participantes, preguntándoles: ¿Están listos para hacer commit?.
	Cada nodo comprueba si puede guardar los datos (si no hay conflictos o errores).
	Es como cuando el cura pregunta: "¿Aceptas a...?".

- Fase 2: Decisión (Commit/Abort)
	El coordinador actúa según las respuestas recibidas:
	Si TODOS dicen Sí: El coordinador envía la orden definitiva de Commit. Los nodos guardan los cambios permanentemente.
	Si TAN SOLO UNO dice No (o no responde): El coordinador envía la orden de Abort a todos. Nadie guarda nada.

Al igual que en una boda, una vez que el coordinador recibe todos los "sí" y pronuncia el commit, la decisión es irrevocable. Los nodos ya no pueden cambiar de opinión.

#### ¿Por qué funciona?

El éxito del 2PC se basa en dos compromisos inquebrantables:

- Voto del Participante: "Prometo que, si me lo pides, podré hacer commit pase lo que pase (incluso si me reinicio)".
- Decisión del Coordinador: "Una vez que he decidido, esta decisión debe cumplirse, sin importar cuántos reintentos tome".

Una vez un nodo acepta el commit este no puede abortar, una vez el coordinador tiene todos los sí, este hará la transacción cueste lo que cueste, por lo que hará reintentos de forma indefinida

#### Fallo del coordinador

El punto más crítico de este algoritmo es que en la fase 2 del commit, falle el coordinador de transacciones, ya que todos han decidido en hacer commit pero el commit nunca llega, dejando al nodo en estado de incertidumbre (no sabe si todos los nodos hicieron commit o no).

En esta situación no puede abortar por su cuenta porque ya se comprometió.

La única forma de resolver esta situación en el protocolo 2PC estándar es esperar a que el coordinador se recupere por esto es vital que el coordinador guarde su decisión en un log en disco antes de avisar a nadie. Al revivir, el coordinador lee su log y "desbloquea" a los participantes enviándoles la decisión final.

Aunque el sistema es atómico, **tiene un costo alto en disponibilidad**. Mientras el coordinador esté caído. Los participantes mantienen los bloqueos (locks) sobre las filas de la base de datos. Ninguna otra transacción puede modificar esos datos. Básicamente, parte de tu base de datos queda "congelada" hasta que el coordinador regrese.

> [!warning]
> El punto crítico de fallo en 2PC es el propio coordinador. Si se pierde su log de transacciones (por un fallo de disco total), los nodos participantes quedarán bloqueados para siempre o requerirán intervención manual de un administrador.

#### Three-Phase Commit (3PC)

El 2PC es un protocolo bloqueante, si ocurre alguna falla, este se bloquea por un momento. Se ha propuesto resolver el problema del bloqueo 2PC a través de Three-Phase Commit (3PC), este algoritmo permite que los nodos decidan qué hacer incluso si el coordinador se cae, evitando que el sistema se detenga.

Sin embargo requiere que la red sea muy confiable donde se sepa exactamente que nunca ocurrirá un timeout y que el retraso de la red es limitado, cosa que no es cierto en la vida real.

Para que un commit atómico sea no bloqueante, se necesita un detector de fallos perfecto. Esto es un mecanismo que pueda decir con 100% de certeza: "Este nodo ha muerto".

Es por ello que es preferible que sea bloqueante y seguro a que sea no bloqueante e inconsistente que es lo que suele pasar con 3PC.

### Transacciones Distribuidas

Una transacción distribuida es una operación de mutación de datos en la que los datos involucrados están repartidos en múltiples nodos, bases de datos o sistemas independientes, pero que deben comportarse como una única unidad de trabajo.

Para que sea exitosa, debe cumplir con las propiedades ACID, especialmente la Atomicidad: o todos los sistemas confirman los cambios, o ninguno lo hace (si uno falla, todos vuelven atrás).

#### Rendimiento

Las transacciones distribuidas son una herramienta poderosa para mantener la consistencia de los datos gracias al Two-Phase Commit, aunque esto requiere de un alto costo de rendimiento al tener que realizar operaciones obligatorias como:

- Escrituras constantes a disco (`fsync`): Necesarias para asegurar la recuperación en caso de caída.
- Latencia de red: Múltiples viajes de ida y vuelta entre los nodos participantes mientras ocurren peticiones entre ellos.

#### Tipos de Transacciones Distribuidas
 
##### Internas de la Base de Datos:

Los nodos implicados corren la misma tecnología, por ejemplo las bases de datos como VoltDB o un cluster de MySQL distribuido tiene varios nodos implicados que todos mantienen la misma base de datos por lo que las transacciones que ocurren entre ellos están optimizadas, con la limitante de que usan la misma tecnología.

> [!success]
> En este caso al usar la misma tecnología, su protocolo de comunicación no necesita ser compatibles con otros sistemas, por lo que es más fácil de gestionar

##### Heterogéneas

Son transacciones que ocurren entre distintos nodos que corren distintas tecnologías. Involucran sistemas de diferentes proveedores o naturalezas (ej. una transacción entre una base de datos y un Message Broker). Son mucho más complejas porque requieren un protocolo de compromiso atómico estándar que ambos entiendan.

> [!warning]
> Son más complicadas de gestionar porque al ser de distintos sistemas se necesita crear una interfaz de comunicación a través de protocol estándares definidos por el desarrollador.

###### Exactly-once processing

Una de las mayores ventajas de las transacciones heterogéneas es permitir que sistemas distintos trabajen en sincronía total.

Ejemplo: Un mensaje solo se marca como "leído" en una cola si la escritura correspondiente en la base de datos tiene éxito.

Si algo falla, ambos procesos se revierten (abort), permitiendo reintentar la operación sin duplicados ni pérdida de datos.

Limitación: Esto solo funciona si todos los sistemas involucrados soportan el protocolo de compromiso atómico (si envías un email y el proceso falla, el email no se puede "des-enviar").

#### XA transactions

X/Open eXtended Architecture Transactions es un estándar para implementar transacciones distribuidas heterogéneas utilizando Two-Phase Commit, no es un protocolo sino una API escrita en C (que tiene bindings para distintos lenguajes de programación como Java usando el Java Transaction API) que permite que un Coordinador de Transacciones le diga a los manejadores de recursos (bases de datos o message brokers) qué hacer.

Para que una base de datos soporte XA, su driver (como el JDBC en Java) debe saber cómo recibir las órdenes de "preparar", "comprometer" o "abortar" del coordinador.

##### Coordinador de XA

El coordinador no suele ser un servicio externo mágico; normalmente es una librería que vive dentro de tu propia aplicación. Sus responsabilidades son:

1. Seguimiento: Sabe qué bases de datos están participando en la transacción actual.

2. Registro (Log): Escribe en el disco local del servidor de aplicaciones la decisión final (commit o abort). Este log es vital para la recuperación.

3. Encuesta: Llama a los drivers para preguntar si están listos (Fase 1) y les ordena ejecutar (Fase 2).

> [!warning]
> Como aquí el coordinador es el cliente, si el nodo donde está el cliente crashea justo antes de la fase 2 del 2PC los nodos de la base de datos se quedan en duda, no saben si abortar o hacer commit porque en este caso no pueden coordinar con él directamente.

##### Recuperación de errores

El peor escenario que puede ocurrir:

El sistema siempre utiliza el log para recuperarse de los desastres. Si el disco duro donde el coordinador guardaba su log se corrompe y se pierde los nodos participantes se quedan en un limbo eterno.

Como la base de datos no tiene permitido decidir por sí sola (para no romper la atomicidad), esos locks se quedarán ahí para siempre. La única solución en este caso es la intervención manual de un administrador de sistemas que entre a la base de datos y fuerce heurísticamente el cierre de esa transacción, esto requiere intervención humana compleja

##### Limitantes

Aunque las transacciones XA resuelven el problema de la consistencia, lo hacen a un costo operativo que a menudo contradice los principios de la computación en la nube moderna.

Estos son sus principales limitantes:

- Si el coordinador no está replicado (lo cual es común), su caída bloquea todo el sistema por lo que el coordinador representa un punto único de fallo.
- Las aplicaciones modernas se diseñan para ser stateless (sin estado) para poder escalar fácilmente. Sin embargo, si el log de transacciones vive en el servidor donde corre la aplicación, ese servidor ahora tiene un "estado" vital. Si lo borras para desplegar una nueva versión, pierdes la capacidad de resolver transacciones en duda.
- El aislamiento de instantáneas serializable (SSI) es demasiado complejo para coordinarlo entre tecnologías distintas, lo que obliga a usar métodos de bloqueo más rudimentarios y lentos.
- Dependencia total: Para que el commit tenga éxito, todos los participantes deben estar sanos y disponibles.
- Si tienes 10 nodos y uno falla, la transacción falla. Esto significa que cuanto más grande es tu sistema, más probable es que las transacciones fallen, haciendo al sistema menos tolerante a fallos, no más.

#### Transacciones distribuidas tolerantes a fallos

El Two-Phase Commit tiene un problema y es que si falla el coordinador puede que la transacción nunca ocurra. Para ello se han creado nuevos mecanismos modernos que permiten que el sistema siga funcionando aún así ocurren fallos en nodos clave.

Para que un algoritmo se considere de "consenso", debe cumplir estrictamente con estas reglas:

1. Acuerdo Uniforme: No puede haber dos nodos que decidan cosas distintas. Todos deben llegar a la misma conclusión.

2. Integridad: Ningún nodo puede decidir dos veces. Una vez que se toma una decisión, es definitiva.

3. Validez: Si el sistema decide el valor V, ese valor debe haber sido propuesto por alguien (no puede inventarse un resultado de la nada).

4. Terminación (Disponibilidad): Todo nodo "que no se haya roto" debe, eventualmente, llegar a una decisión. Esta es la propiedad que 2PC no cumple, ya que si el coordinador falla, los demás se quedan esperando para siempre.

Los algoritmos de consenso (como Paxos o Raft) resuelven esto mediante el uso de Mayorías (Quórums) ya que con esto se garantiza que mientras la mayoría de nodos están de acuerdo entonces democráticamente el resto les hará caso.

> [!warning]
> La mayoría de estos algoritmos modernos asumen que no existirán Fallos Bizantinos, por lo que si existe posibilidad dejarán de ser confiables y hay que apostar por otro tipo de algoritmos.

##### Consenso en Single Leader Replication

En Single Leader Replication hay un problema gordo: Para tener un orden total de mensajes (replicación) necesitas un líder, pero para elegir a ese líder sin que haya dos (split-brain), necesitas un consenso.

En lugar de intentar garantizar que haya un líder eterno, el sistema divide el tiempo en épocas. Cada época tiene un número que siempre aumenta, dentro de cada época habrá como máximo un líder. Si el líder deja de responder (failover) se inicia una votación para una nueva época con un número mayor.

Para elegir un nuevo líder mediante consenso ocurre lo siguiente:

1. Un nodo pide ser líder de la época $x$. Los demás aceptan solo si no han visto a nadie reclamar la época $x$ o superior antes.
2. Una vez elegido, cada vez que el líder quiere escribir un dato, debe pedir permiso de nuevo a la mayoría.
3. Si un nodo líder se recupera al tener que realizar un consenso, este no escribirá porque al ejecutar la votación se notificará mediante quorums que este ya no tiene poder para ser un nuevo líder

### Coste de los algoritmos de consenso

#### Rendimiento

El consenso es, por naturaleza, una forma de replicación síncrona. Antes de que una decisión se dé por firme, el líder debe esperar el voto de la mayoría. Esto añade un retraso inevitable en cada escritura.

Muchas bases de datos prefieren la replicación asíncrona, donde el líder confirma la escritura de inmediato y luego "avisa" a los demás. Se asume el riesgo de perder datos si el líder muere, pero el sistema es mucho más rápido.

#### Requisito de mayoría estricta

Para ser tolerante a fallos, el consenso necesita números impares de nodos y una mayoría funcional:

- Para tolerar 1 fallo, necesitas 3 nodos (quedan 2).
- Para tolerar 2 fallos, necesitas 5 nodos (quedan 3).

Si una falla de red divide el clúster (network partition) y ningún grupo tiene la mayoría, el sistema se detiene por completo para evitar inconsistencias.

#### Requisitos mínimos de infraestructura

La mayoría de los algoritmos clásicos asumen un número fijo de nodos. Añadir o quitar una máquina del clúster "en caliente" es complejo. Existen extensiones de "membresía dinámica", pero son mucho más difíciles de implementar correctamente que los algoritmos estáticos.

#### Requiere demasiada fortaleza en la red

El consenso depende de timeouts para detectar fallos. En redes con latencia variable (como sistemas distribuidos geográficamente) un nodo puede creer erróneamente que el líder ha muerto por un simple "lag".

Esto dispara una nueva elección de líder. Si esto ocurre con frecuencia, el sistema pasa más tiempo eligiendo líderes que procesando datos reales, degradando el rendimiento brutalmente.

#### Edge cases

Si solo un enlace de red entre dos nodos es inestable (pero el resto funciona bien), el liderazgo puede empezar a saltar de un nodo a otro constantemente (liderazgo rebotante). El sistema entra en un bucle de elecciones y nunca logra progresar.

## Coordination Service Projects

Zookeeper y etcd son bases de datos y servicios de coordinación, Aunque parecen bases de datos de "clave-valor" simples, su propósito no es almacenar los datos de tu aplicación, sino servir como el "cerebro" de coordinación para otros sistemas distribuidos (como Kafka, HBase o Kubernetes).

Están diseñados para cantidades pequeñas de datos que quepan en memoria que son compartidos entre todos los nodos conectados con el objetivo de que se puedan leer super rápido los datos. Contiene datos como `“the node running on 10.1.1.23 is the leader for partition 7,”`

Lo que compras con ZooKeeper es **Orden Total:** cada cambio se replica en todos los nodos exactamente en la misma secuencia, garantizando una consistencia absoluta.

### Funciones de un coordinador

1. Operaciones Atómicas Linealizables: Permite hacer un "compare-and-set". Esto es vital para implementar locks (bloqueos) distribuidos. Si diez nodos intentan ser el "líder" al mismo tiempo, el consenso garantiza que solo uno lo logre.

2. Ordenamiento Total (`zxid`): Cada operación recibe un número de transacción que siempre aumenta. Esto sirve como fencing token: si un nodo cree que tiene el lock pero su token es antiguo, el sistema lo rechaza, evitando que procesos pausados corrompan los datos.

3. Detección de Fallos (Sesiones y Nodos Efímeros): Los clientes mantienen un "latido" (heartbeat) con ZooKeeper. Si un cliente desaparece (crash), ZooKeeper detecta la pérdida de la sesión y puede borrar automáticamente los nodos efímeros (como el lock que ese cliente poseía), liberándolo para otros.

4. Notificaciones de Cambio (Watches): En lugar de preguntar cada segundo "¿ya cambió el dato?", los clientes se suscriben a notificaciones. ZooKeeper les avisa instantáneamente cuando otro nodo se une al clúster o cuando un líder falla.

### Aplicaciones de un coordinador

El uso de servicios como ZooKeeper o etcd permite que aplicaciones complejas "deleguen" los problemas más difíciles de la computación distribuida (consenso y ordenamiento) a un sistema especializado.

#### Elección de leader y failover

Cuando tienes múltiples instancias de un servicio como un programador de tareas o una base de datos single-leader, solo una debe tener el control para evitar conflictos.

Para lograr esto los nodos intentan crear un "nodo efímero" en ZooKeeper. El primero que lo logra se convierte en el líder.

Si el líder falla, su sesión con ZooKeeper expira y el nodo efímero desaparece. Gracias a las notificaciones (watches), los demás nodos se enteran al instante e inician una nueva época para ser el próximo líder.

#### Partitioning y rebalancing

En sistemas con grandes volúmenes de datos, los recursos se dividen en particiones. ZooKeeper actúa como el mapa oficial que dice: La Partición 7 pertenece al Nodo A.

Cuando entra un nuevo nodo al clúster, ZooKeeper ayuda a coordinar el movimiento de particiones para equilibrar la carga sin que los nodos pierdan consistencia entre sí.

> [!important]
> Implementar algoritmos de consenso desde cero tiene un historial de fracasos muy alto. Librerías como Apache Curator ofrecen herramientas de alto nivel (recetas) sobre ZooKeeper para facilitar la vida del desarrollador. Es mucho más seguro "subcontratar" la coordinación a ZooKeeper que intentar escribir tu propio protocolo de elección de líder.

#### Service Discovery

El descubrimiento de servicios responde a la pregunta: "¿En qué IP está el servicio de pagos?".

Para esto tradicionalmente usamos DNS, que es rápido y altamente disponible pero no es linealizable (los cambios tardan en propagarse por el caché).

Para la mayoría de los servicios, no importa si la información tiene unos segundos de retraso (stale). Es más importante que el sistema de nombres esté siempre disponible, incluso si hay problemas de red.

Si el servicio que buscas tiene un Líder, el descubrimiento sí se vuelve crítico. Si conectas a un nodo que ya no es el líder, podrías causar errores. Por eso, si ya usas un sistema de consenso para elegir al líder, tiene sentido usar ese mismo sistema para "anunciar" su IP.

### Cuándo usar un coordinador

Un coordinador es ideal para sistemas que tienen muchas lecturas y pocas escrituras. Como por ejemplo en sistemas replicados, preguntar quien es el leader ocurre mucho mientras que escribir quien es el nuevo leader.