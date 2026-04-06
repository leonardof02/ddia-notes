El particionamiento (también conocido como sharding) es el proceso mediante el cual un dataset gigantesco que no cabe en un solo nodo se divide en múltiples nodos y funciona como una sola base de datos.

> [!tip]
> El particionado siempre ocurre a nivel de fila, quiere decir que siempre termina habiendo una fila completa en una partición, nunca una fila a medias con algunas columnas

## Casos de uso

La razón principal del sharding es la escalabilidad de los datos, que a medida que va creciendo la cantidad de datos se puedan agregar más nodos para poder contener esos nuevos datos.

También la carga de las queries se puede distribuir entre los nodos pudiendo además ejecutar queries de forma paralela mejorando el rendimiento en general.

## Relación con la replicación

Normalmente, las particiones se combinan con la replicación pero no es como se cree. Las replicaciones ocurren a nivel de partición quiere decir que lo que se replica son las particiones del dataset grande pudiendo hacer que en el mismo nodo hayan varias particiones funcionando como leaders o followers a la vez.

![](attachment/8b715dfb0373c828ea7e5d325a1d4cfc.png)

## Problemas de las particiones

### Skew de Datos

El skew de datos (sesgo) ocurre cuando por determinadas razones una partición termina teniendo más datos que otras y por lo tanto representa un cuello de botella para el programa debido al espacio de almacenamiento.

### Skew de Carga (Hot Spot)

Ocurre cuando la mayoría de consultas se hacen a una partición determinada porque ahí se encuentran los datos más solicitados creando un cuello de botella en el rendimiento. En el nodo en el que ocurre esto se le llama Hot Spot

## Estrategias de particionamiento

El principal problema de las particiones es evitar el Skew y los Hot Spot por eso existen varias estrategias de particionamiento según el caso:

### Particionado Clave - Valor

Este particionado es exclusivo de los modelos de datos Clave - Valor.

#### Particionado por rango de Claves

Se dividen las claves por rangos y se distribuyen a diferentes nodos según el rango, las nuevas claves se enviarán a cada nodo según el rango en el que caigan.

> [!success] Ventajas
> Mejora la eficiencia de las queries de rango ya que las claves cercanas están en la misma partición y casi siempre ordenadas

> [!warning] Desventajas
> Ciertos patrones de acceso en las claves pueden formar hotspot, por ejemplo si la claves representan días y tienes una partición por día pueden haber muchos registros en el mismo día que haga que una partición sea la que más datos tenga

#### Particionado por hash de Claves

Las keys en vez de distribuirse por rango se hashean utilizando una función hash (criptográficamente débil) luego sobre esos hash generados se seleccionan rangos y luego esos rangos representan las particiones de los datos en cada nodo.

> [!success] Ventajas
> Arregla el problema del Skew y los hotspot porque de esta forma los datos quedan mejor distribuidos y balanceados.

> [!warning] Desventajas
> Al hacer esto perdemos el principal beneficio de las bases de datos clave - valor que son las queries de rango eficientes ya que ahora las claves están dispersas.
> 
> Por ejemplo en MongoDB con esta partición activada las queries tienen que ejecutarse en todas las particiones, obteniendo un peor rendimiento

##### Casos extremos

Aunque el hashing puede distribuir mejor los datos no hay garantía de que lo haga siempre. Hay casos extremos que hay que considerar.

El hashing distribuye el dato pero no puede determinar que haya claves solicitadas en la base de datos.

Un ejemplo de esto es en una red social si una celebridad tiene muchos seguidores y hay muchas personas comentando sus post, ocurre que hay muchas escrituras sobre la misma clave (que puede ser el id de la celebridad o el id del post)

De momento no hay ningún método automático para resolver esto, tiene que ser resuelto utilizando código de aplicación. Para resolverlo se tiene que hacer lo siguiente: Si se sabe que una key será muy solicitada entonces se le añaden números aleatorios al inicio o al final, de manera que el hashing genere números random que sean asignados a varias particiones de forma aleatoria.

El problema de esto es que ahora para hacer una query a esa clave dividida hay que hacer la query en todas las particiones y mezclar el resultado de las queries.

> [!warning]
> Esto se debe hacer solo a claves que se necesiten detectándolas por telemetría, para no penalizar el rendimiento de usuarios normales, esto es un trato diferenciado

### Particionado de bases de datos multi-índice

Este particionado es exclusivo de los modelos de datos SQL y algunos documentales, son las que las queries a menudo se le hacen otras propiedades además de la clave.

Es mucho más complicada de implementar.

#### Particionado por documento

Supongamos que tenemos varios documentos y los dividimos en rangos, pues esos documentos tienen varios índices, el primero sería el índice por clave y el segundo sería un índice en otro atributo, pues lo que hacemos es dividir el primer índice (claves) por rango y colocar en nodos según el rango.

Guardamos los índices de manera local de forma que todo actúa como bases de datos con la misma estructura pero con los datos separados.

Su principal problema es que como están separados los índices y los datos para hacer una query hay que ejecutar la misma query en todas las particiones y luego mezclar los valores haciendo que aumente la latencia, aún así, muchas bases de datos utilizan esta técnica.

> [!warning]
> Aquí surge el término Scatter-Gather. Incluso si las particiones se ejecutan en paralelo, la consulta es tan lenta como la partición más lenta.

#### Particionado por término

En vez de almacenar el índice localmente, entonces creamos un índice global que abarque todos los datos, el problema es que este índice debe ser particionado también debido a que es extremadamente grande.

Para particionarlo lo que hace es dividirse el índice mismo por rango y se va colocando en cada nodo o bien hasheando el índice para mejorar los problemas de Skew (al igual que el key value).

Esto mejora eficientemente las lecturas ya que recorrer el índice particionado es menos costoso. Aunque ahora las escrituras son menos eficientes, esto ocurre porque una sola escritura en un documento puede requerir actualizar índices que están en otros nodos.

Esto a menudo requiere transacciones distribuidas (que veremos en capítulos posteriores), y por eso muchas bases de datos (como MongoDB o Cassandra) prefieren no usar índices globales y quedarse con el "Scatter-Gather".

> [!warning]
> Escribir datos en la base de datos requiere que se actualice el índice. Esto requiere un mecanismo de transacción para que pueda ocurrir, cosa que no todas las bases de datos soportan

## Rebalancing

Con el objetivo de escalar ya sea porque se necesita añadir más disco, un nuevo nodo para particionar los datos o cualquier otra cosa es necesario ejecutar el proceso de rebalancing.

El rebalancing es el hecho de mover datos de un nodo a otro cuando se cambia la configuración en el sistema (como cuando se cambia la cantidad de particiones o se agrega un nodo nuevo) con el objetivo de escalar, todo rebalanceo debe cumplir mínimamente con:

- La carga (datos, reads y writes) debe ser distribuida de forma justa entre nodos
- Mientras ocurre el rebalancing la base de datos debe poder seguir ejecutando lecturas y escrituras sin apagarse
- El proceso debe ser eficiente para no mover datos de forma innecesaria

### Estrategias de rebalanceo

Estos cambios de datos de nodo a nodo suelen ocurrir en 2do plano con zero downtime.


> [!tip]
> El rebalanceo ocurre de manera manual o de manera automática dependiendo del sistema pero siempre se aconseja que haya un humano supervisando

 Existen varias formas de redistribuir los datos

#### Hash mod (cómo no hacerlo)

Utilizar el sistema de hashing de claves (explicado anteriormente) y aplicar la operación `mod n` donde `n` son la cantidad de nodos, así en teoría se redistribuyen los datos entre los nodos de forma uniforme.

> [!warning]
> Esta estrategia es extremadamente costosa y ineficiente ya que prácticamente implica mover todos los datos al ocurrir un cambio de cantidad de nodos (cambia la n)

#### Número fijo de particiones

Arregla el problema de tener que rebalancear casi todos los datos. Muchas bases de datos como Elastic Search o Redis Cluster inician sus particiones en un número fijo, normalmente muy grande. Quiere decir que si se inicializan en un solo servidor aunque sea uno se inicia de fábrica con 1024 particiones por ejemplo.

A medida que se añaden nodos estos pueden robar las particiones que se han llenado del nodo anterior, así se puede ir creciendo progresivamente. Si se cae un nodo puede pasar lo contrario, se redistribuyen las particiones que le robo a los nodos originales.

El número de particiones siempre es el mismo, solo cambia el nodo al que se le asigna cada partición, de ahí su nombre.

Las particiones luego se pueden dividir o mezclar

> [!warning]
> El desafío acá es seleccionar la cantidad fija de particiones pensando en un futuro ya que si hay muchas particiones se puede escalar mucho pero el rendimiento se ve afectado pero si hay pocas, la escalabilidad tiene límite de nodos que se pueden agregar

#### Número dinámico de particiones

Esto se utiliza porque el número fijo de particiones es muy malo para rebalancear particiones hechas por key range porque puede ser que los datos terminen en una de las particiones y en otras no tener nada.

Bases de datos como HBase y RethinkDB utilizan números dinámicos de particiones para el rebalancing. Cuando una de las particiones iniciales alcanza un número determinado de gigas (10GB) se divide en 2 particiones con la mitad. De lo contrario si una partición pierde muchos datos es probable que termine fusionándose con otra que tenga poco espacio (similar a lo que pasa con un B-Tree). 

Estas particiones divididas pueden ser enviadas a otros nodos para rebalancear.

Esto tiene un problema y es que al iniciar siempre se empieza con una sola partición y se va dividiendo haciendo que antes de que ocurra la primera división el nodo principal se tenga que llenar bastante.

Esto se resuelve creando un número fijo de particiones al inicio (pre-splitted) partitions. No solo es compatible con las particiones key range.

MongoDB soporta ambos tipos de particiones, el hash based y el keys range based.

#### Particionado proporcional a la cantidad de nodos

Esta opción es usada por Casandra y Ketama para hacer la cantidad de particiones proporcional a la cantidad de nodos ya que las anteriores son proporcionales al tamaño del dataset.

Cada nodo que se una al cluster debe tener máximo X particiones. Cuando se comienza con un nodo, se comienzan con pocas particiones y va creciendo en numero, cada vez que se añaden nuevos nodos, se copian particiones de ese nodo al siguiente hasta balancear la cantidad de particiones por nodo.

Cuando un nuevo nodo llega, se dividen varias de las particiones de un nodo de forma aleatoria por la mitad y este se queda con las mitades, reduciendo el numero de particiones por nodo.

## Routing

Una vez que se tienen definidos como hacer el particionamiento y el rebalancing queda por definir el routing que es cómo sabe el cliente a qué base de datos debe conectarse para usar la partición correcta.

### Estrategias de routing

#### Round-Robin

El cliente contacta a cualquier nodo. Si ese nodo tiene la partición solicitada, responde. Si no, reenvía la petición al nodo correcto, recibe la respuesta y se la entrega al cliente.

#### Routing Tier

Añadir un servicio de routing intermedio (load balancer o proxy) que sabe a qué nodo apuntar porque conoce las particiones que manejan cada uno.

#### Cliente inteligente

El cliente conoce la partición y el mapeo de nodos de antemano. Se conecta directamente al nodo responsable sin intermediarios.

### Problema con el routing

Debido a que puede ocurrir rebalancing más de una vez y debido a que siempre se están añadiendo y quitando nodos, es necesario saber en todo momento dónde están las particiones y tener esa info actualizada.

Este es el principal problema del routing.

Para combatir esto se utilizan servicios especializados en coordinación como Zookeeper que siempre sabe como mapear cada petición a cada nodo porque siempre está actualizado y funcionando. Esto se llama Service Discovery.

Sistemas como LinkedIn's Espresso o Apache Helix funcionan bajo este modelo de coordinación externa y hay otros motores de bases de datos que tienen una solución propia para esta tarea.

No solo Zookeeper sirve para esto. Algunas bases de datos usan un protocolo de Gossip (como Cassandra), donde los nodos se cuentan unos a otros quién tiene qué partición, eliminando la necesidad de una herramienta externa como Zookeeper.

### Conclusión

El particionamiento perfecto no existe. Siempre es un intercambio entre:

1. Evitar Hotspots (usando Hashing).
2. Permitir Queries de Rango (usando Key-Range).

Si eliges Hashing para evitar el Skew, prepárate para que tus búsquedas sean más lentas.