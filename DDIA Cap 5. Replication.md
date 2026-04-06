## Replicación

La replicación es el proceso por el cual una base de datos se replica en varios nodos (máquinas) conectados para lograr los siguientes objetivos:

1. Para mantener los datos geográficamente en máquinas cerca de los usuarios y reducir la latencia de la red mientras se hacen consultas a esos datos

2. Para poder tener redundancia y si se cae un nodo otros puedan seguir funcionando con los mismos datos aumentando la disponibilidad

3. Para escalar el número de máquinas que pueden servir queries de lectura y aumentar el rendimiento

> [!tip]
> En sistemas distribuidos la replicación y el particionamiento (sharding) son procesos complementarios; quiere decir que ambos se realizan a la vez en muchas situaciones, como también se pueden realizar por separado en ciertas circunstancias

> [!warning]
> Si los datos no cambian mucho la replicación suele ser fácil ya que es solo copiar los datos de un nodo a otro, El verdadero desafío ocurre cuando los datos están en constante cambio y se quiere replicar los datos de forma exacta y que se mantenga la consistencia

## Estrategias de replicación

### Leaders and followers

> También llamado activo/pasivo o master–slave replication

La estrategia tiene los siguientes pasos:

1. Si se quiere escribir un dato nuevo primero se escribe en el nodo leader. Este guarda los datos en su almacenamiento local.

2. El líder registra los cambios en un log y luego los envía a cada uno de los followers por vía síncrona o asincronía.

3. Los followers leen los cambios recibidos y se actualizan para estar sincronizados con el leader

4. Si se quiere leer datos o bien se leer del leader o bien se leen de cualquiera de los followers según convenga ya sea por la localización geográfica o cualquier otra métrica

> [!tip]
> Esta replicación se puede hacer manual pero la mayoría de las bases de datos SQL y algunas NoSQL ya traen soporte automático de replicación solo es hacer las respectivas configuraciones

#### Replicación síncrona vs. Replicación asíncrona

![](attachment/1e5f7de0670b47c47bc3698c6190cde1.png)

- La **Replicación síncrona** es cuando al replicarse un nodo leader en un follower el leader espera a que el follower se sincronice correctamente, habiendo un pequeño delay pero asegurando la escritura correcta

- La **Replicación asíncrona** es cuando al replicarse un nodo leader en un follower el leader NO espera a que el follower se sincronice, esto hace que el leader responda en tiempo instantáneo al cliente y que el follower eventualmente tendrá los nuevos datos

> [!warning]
> Si intentas escalar lecturas con replicación asíncrona, el lag de replicación se vuelve el principal enemigo de la experiencia de usuario

> [!success]
> Es una buena práctica que la mayoría de nodos tengan replicación asíncrona sino el leader tendría que esperar a que muchos se actualicen aumentando la latencia. Por eso cuando se haba de sincronización muchas veces ocurre la replicación asíncrona en todos los nodos excepto uno que tiene sincronización síncrona, esto es llamado **replicación semi-síncrona**

> [!tip]
> También se suelen configurar sistemas de replicación totalmente asíncronas con la garantía de que el leader siempre pueda responder a tiempo las escrituras sin esperar por nadie pero estando dispuesto a perder datos si alguno de los followers no responden.

#### ¿Cómo añadir nuevos followers?

Para añadir nuevos followers sin tiempo de inactividad se siguen unos pasos estrictos ya que como la base de datos del leader está recibiendo siempre nuevos cambios no se puede realizar una copia de los datos así como así porque genera inconsistencia

Estos pasos son:

1. Tomar un snapshot de la base de datos del leader en producción en un momento determinado. Este snapshot debe estar asociado a un punto específico del log de la base datos.

2. Copiar el snapshot al nodo nuevo (follower). En este punto, el seguidor tiene una copia de los datos "desactualizada" por todo el tiempo que tomó hacer la copia y transferirla mientras en el leader seguían ocurriendo escrituras.

3. El follower se conecta al leader y solicita los cambios desde que ocurrió el snapshot utilizando el log hasta ahora

4. Una vez que el seguidor ha procesado todos los cambios acumulados y el retraso (lag) es lo suficientemente pequeño, se considera que ha alcanzado al líder (caught up).

> [!success]
> En algunos casos este proceso es automático mientras que en otros se hace totalmente manual

#### ¿Cómo manejar caídas de nodos?

##### Se cae el Follower

Es el caso más sencillo, cada seguidor mantiene un log de las transacciones que ha procesado, al reincorporarse utiliza ese log para terminar de actualizarse por donde se quedó. Si hay cambios nuevos en el leader, los solicita una vez termina de procesar el log local y los procesa para estar al día nuevamente.

##### Se cae el Leader (Failover)

Es el caso más complicado. En resumen si se cae un leader, un follower asume su posición convirtiéndose en el nuevo leader. Este proceso puede ser automático o manual. El proceso automático de recuperación de un failover sigue estos pasos:

1. Detección del fallo por timeout: Si el leader pasado unos X segundos no responde se considera caído y comienza el proceso, esto es debido a que no se puede detectar de forma automática si su retraso es por caída o por problemas de la red o un bug.

2. De todos los followers existentes se elige un nuevo leader. Esto se hace a través de 2 procesos:
	- Elección: Por consenso mayoritario entre las réplicas restantes.
	- Designación: Un nodo controlador previamente elegido nombra al nuevo líder.


> [!success]
> El mejor candidato es siempre la réplica que tenga los datos más actualizados para minimizar la pérdida de información

3. Los followers deben ser informados para dirigir sus escrituras al nuevo líder. Si el líder original vuelve a estar en línea, el sistema debe obligarlo a reconocer que ya no manda y convertirlo en un seguidor para evitar conflictos.

> [!warning]
> Esto de ponerse de acuerdo entre los nodos es un problema de consensus que es otro de los problemas de los sistemas distribuidos, se detalla luego en el libro

###### Problemas al recuperarse del failover

- Problema:  **Inconsistencia y perdida de datos**:

Si la replicación es asíncrona (lo más común por rendimiento), el nuevo líder puede no haber recibido todas las escrituras del antiguo líder antes de que este fallara. Cuando el antiguo líder regresa y se une al cluster, tiene datos que el nuevo líder no tiene.

Solución:

Descartar los datos que se perdieron lo que puede violar la durabilidad esperada por el cliente

--- 

- Problema: **Cerebro dividido**

Es el riesgo más serio. Ocurre cuando dos nodos creen que son el líder al mismo tiempo. Esto sucede si el antiguo líder "revive" o si un problema de red lo aisló pero seguía funcionando.

Solución:

Se utiliza un mecanismo llamado Fencing (o STONITH: "Shoot The Other Node In The Head").

Se asegura que el antiguo líder deje de serlo de forma agresiva (por ejemplo, cortándole el acceso a la red o apagándolo) antes de promover al nuevo de forma automática aunque hay que estar alerta porque en varios escenarios pueden apagarse ambos leaders.

Esto se hace utilizando un mecanismo llamado Fencing Tokens: Consiste en entregar un token (un número que siempre aumenta) al nuevo líder. Si el viejo líder intenta escribir con un token menor, el almacenamiento lo rechaza.

---

- Problema **Timeouts Incorrectos**:

No se puede elegir el timeout correcto para asumir que el leader está caído. Un timeout muy alto empeora la disponibilidad porque se queda esperando demasiado tiempo mientras que un bajo timeout puede desembocar en muchos failovers innecesarios.

> [!warning]
> No hay soluciones fáciles a ninguno de estos problemas y es por ello que en la mayoría de los casos se prefiere hacer estos procesos manuales a pesar de que existe una forma de hacerlo automático.

#### Tipos de replication Logs

Los replication logs son los archivos en los cuales un leader registra todas las operaciones que va haciendo para que los followers puedan leerlo y sincronizarse. 

##### Statement-based replication

El log registra todas las operaciones SQL que se hacen, literalmente y lo envía a los seguidores para que las ejecuten.

Ventajas:

- El log es compacto y legible

Problemas:

- Si una sentencia usa `NOW()` o `RAND()`, cada réplica generará un valor distinto.
- Las sentencias que dependen de datos existentes (ej. `UPDATE` o `WHERE` ) deben ejecutarse en el orden exacto; de lo contrario, los resultados divergen.
- Los triggers y Stored Procedures pueden comportarse de forma impredecible en las réplicas.

##### Envío del Write-Ahead Log (WAL shipping)

Este método utiliza las características nativas del motor de almacenamiento de la base de datos, envía el WAL que son los logs que utiliza internamente el sistema (y que tienen a nivel detallado como escribir datos en el disco) a sus followers.

Ventajas:

- Es el método más rápido y fiel al estado físico del líder. Es común en PostgreSQL y Oracle.

Problemas:

- Acoplamiento al motor de almacenamiento de la tecnología usada, esto hace que sea muy difícil cambiar la implementación al cambiar de tecnología, lo que hace imposible hacer actualizaciones "rolling" (actualizar seguidores y luego el líder) sin tiempo de inactividad.

##### Logical / Row-based replication

Es un término medio, el log registra cambios a nivel de fila, Para una inserción contiene los valores de todas las columnas, Para un borrado contiene la clave primaria, contiene la clave primaria y los nuevos valores de las columnas.

Ventajas:

- Permite que el líder y el seguidor tengan diferentes versiones de software.
- Es más fácil para herramientas externas consumir estos cambios (esto se llama Change Data Capture o CDC).

> [!success] Recomendation
> Es la mejor opción si quieres enviar cambios de tu DB a un buscador (Elasticsearch) o a un Data Warehouse, porque no depende de los internos del motor (como el WAL) y es más fácil de parsear por herramientas externas.

##### Trigger-based replication

Es la usada cuando es necesario replicar una columna o una tabla específica en otra base de datos distinta y es la que usualmente se programa por los desarrolladores siguiendo los patrones Outbox, etc.

Se registra un Trigger en la base de datos o un servicio de aplicación  que se activa con cada cambio y escribe el dato en una "tabla de log" separada, que luego es leída por un proceso externo.

Ventajas:

- Ofrece la máxima flexibilidad.

Problemas:

- Tiene un overheard de rendimiento mucho mayor y es más propenso a errores humanos que los métodos integrados en el núcleo de la base de datos.

#### Problemas del Replication Lag en replicación asíncrona

Este es un problema que viene asociado a la replicación asíncrona y ocurre principalmente cuando debido a factores externos o de la red una base de datos followers se demora en sincronizarse, creando un estado temporal de inconsistencia.

> [!warning]
> Es un patron muy usado añadir cada vez más réplicas para poder distribuir la lectura a través de los clientes. Esto hace que cada vez sea más lento replicar y cada vez más hay Replication Lag.

Esto trae consigo varios problemas

##### Lectura de tus propias escrituras

![](attachment/f96bad9d3a43ef939c1a912087a77e05.png)

Este problema ocurre cuando un usuario realiza una actualización (ej. publica un comentario) y, al refrescar la página, los datos parecen haber desaparecido porque la consulta de lectura llegó a una réplica que aún no se ha actualizado.

> [!success] Solución
> Implementar "read-your-writes consistency" o  "read-after-write consistency", que garantiza que las updates que hace el propio usuario en la aplicación siempre pueda verla en el momento en que las realiza.

> [!warning]
> Esto no garantiza que cualquier otra información que no sea la que él escribe se vea en el instante pero la verdad mejora mucho la experiencia de usuario

###### Implementaciones de read-your-writes consistency

1. Lecturas de datos propios directamente en el nodo Leader:

Usar cuando se sabe exactamente qué datos pueden ser editados por el usuario que está usando la app en ese momento (el usuario solo puede editar su perfil, etc.)

Se debe configurar el sistema para que, cuando un usuario lea algo que él mismo podría haber modificado, la consulta se dirija obligatoriamente al nodo maestro (líder) en lugar de a una réplica.

Por ejemplo, la información del perfil de un usuario siempre se lee del líder, mientras que los perfiles de otros usuarios pueden leerse de réplicas.

2. Criterio basado en el tiempo desde la última actualización:

Usar cuando casi todos los datos son potencialmente editables (el usuario puede editar y escribir en cualquier tabla).

Para los leaders:

Trackear en la aplicación el timestamp del último update realizado y poner una ventana de tiempo (por ejemplo de 1 min). Durante ese tiempo, hacer todas las lecturas del líder, luego leer de los followers.

Para las réplicas:

Al realizar una lectura en una réplica, el sistema se asegura de que dicha réplica esté actualizada al menos hasta ese punto en el tiempo antes de servir la consulta. Si las réplicas están distribuidas entre varios centros de datos, asegurarse de que todas las queries de read after write sean enrutadas al mismo leader en todas partes.

Esto es porque puede pasar que debido a si están utilizando Wifi o datos móviles, la red puede enrutar a cualquiera de las bases de datos replicadas resultando en estados inconsistentes de la vista del usuario.

##### Lectura de tus propias escrituras (multidispositivo)

Por ejemplo que al editar un archivo desde la PC y luego lo leas desde el móvil, aquí no funciona el approach "read-your-writes consistency" de forma normal ya que son dispositivos distintos.

> [!success] Solución
> Implementar "cross-device read-after-write consistency"

En este caso las implementaciones basadas en recordar los timestamps deben tener en cuenta que los metadatos deben centralizarse (por ejemplo, almacenando el timestamp de la última actualización en el servidor y no solo en el navegador) para garantizar que el cambio sea visible en todos los dispositivos de manera inmediata.

##### El tiempo va hacia atrás

![](attachment/0dc07c4ccf2b517ec3be37a18f05af98.png)

Esto pasa cuando el usuario hace lecturas sobre distintas réplicas que una está más atrasada que la otra en sincronización, haciendo que vuelvan a aparecer valores que ya no existen o datos con valores que se modificaron pero que volvieron a su estado anterior.

> [!success] Solución
> Implementar "Monotonic Reads"

Esto es una garantía intermedia:

- No solo promete que los datos llegarán en algún momento, sino que promete un orden lógico para el usuario.

- No garantiza que leas el dato más reciente que existe en el maestro, pero sí garantiza que, una vez que has visto un dato en un estado específico, no volverás a ver un estado anterior de ese mismo dato.

En lugar de elegir una réplica al azar para cada consulta (como haría un round-robin simple), el sistema puede hacer un hash del ID del usuario para dirigir siempre sus lecturas a la misma réplica.

Si la réplica elegida tiene lag, el usuario verá datos viejos, pero los verá de forma "consistente". No experimentará saltos temporales porque su "ventana" al sistema siempre es la misma.

Una forma sencilla de visualizarlo es pensar que el usuario queda pegado a una réplica específica. Si esa réplica muere, el sistema debe asegurar que la nueva réplica a la que se conecte tenga datos al menos tan recientes como la anterior.

>[!warning]
> Este enfoque tiene un punto débil, si la réplica asignada falla, el sistema debe redirigir al usuario a otra réplica. En ese salto entre servidores, existe de nuevo el riesgo de que el usuario caiga en una réplica más retrasada y experimente la anomalía que las lecturas monotónicas intentaban evitar.

##### Violación de Causalidad

Si la modificación de un dato depende de otro, por ejemplo Usuario 1 crea el objeto A y luego Usuario 1 edita el objeto A, el segundo evento depende del primero, a esto se llama relación de causalidad.

![](attachment/cc7612a0a63e4da0816c036bc130b287.png)

Muchas veces esto ocurre a la hora de replicar particiones.

>[!success]
> Esto se resuelve de forma parcial usando Consistent Prefix Reads. Que es abarcado luego en los siguientes capítulos del libro

### Multi-Leader Replication

Funciona exactamente igual que la replicación Leaders and Followers con el detalle de que ahora hay más de un líder y por tanto se puede escribir en varias bases de datos a la vez.
#### Casos de uso

##### Mejor rendimiento usando múltiples centros de datos

Si se tiene un solo líder entonces todas las escrituras van a parar a un solo centro de datos, en el caso de que se tenga más de un leader se puede dividir las escrituras entre 2 o más centros de datos para reducir la carga y la latencia si los centros de datos están próximos al usuario.

> [!warning]
> Debido a que se puede escribir en más de una base de datos puede haber problemas en la sincronización relacionada a varias features de los motores de bases de datos como keys auto incrementables, triggers entre otros. Por eso **no está recomendado usarlo si no se puede y se debe evitar en medida de lo posible el uso de este tipo de replication en datacenters**

También se puede utilizar para una mejor recuperación ante failovers si se cae un leader en un datacenter, se pueden redirigir las request al otro leader en el otro datacenter y reducir los problemas que causa la recuperación del failover.

##### Clientes con soporte para funcionar offline

Si un cliente puede almacenar datos offline para su posterior sincronización cuando se conecte y sincronizarse con sus datos en el datacenter entonces el cliente funciona como otro leader, que se replica en el datacenter que sería el follower, si el cliente esta offline y el datacenter contiene datos que el cliente modificó estando en otro dispositivo entonces el cliente pasa a ser follower.

Algo así como git pull y el push a nivel de aplicación.

Herramientas como CouchDB permiten que esto se haga mucho más fácil.

##### Herramientas de colaboración en tiempo real

Word, Figma y herramientas de edición colaborativa a menudo utilizan este approach ya que cada una de los usuarios se convierte en un leader para que la información le llegue a los otros.

> [!tip]
> A menudo cuando alguno de los usuarios hace un cambio, para que no haya conflictos se debe bloquear la operación para que nadie pueda hacer cambios cuando se están realizando por otra persona, aunque esto se puede evitar si los cambios se hacen lo más granular posible como por ejemplo en el caso de Word, que cada cambio sea presionar una tecla. Así todos pueden presionar teclas y los cambios se manejan letra por letra.

#### Técnicas de resolución de conflictos de escritura

Debido a que hay varios leaders siguiendo esta arquitectura pueden haber muchos conflictos, ya sea que dos personas editan algo en 2 leaders al mismo tiempo y a la hora de sincronizarse no hay forma de cómo elegir el cambio correcto.

>[!warning]
>Hacer una edición como esta el sistema puede responderle correctamente al usuario, aunque exista conflicto este no se detecta hasta pasado un tiempo por lo que se necesita una estrategia para resolver conflictos. **Este es el principal problema de este tipo de replicación.**

###### Evitar que hayan conflictos

La estrategia más simple es garantizar que todas las escrituras para un registro específico pasen por el mismo líder, evitando que ocurran conflictos desde el principio.

Se pueden enrutar las solicitudes de un usuario siempre al mismo centro de datos.

>[!warning]
> Esta técnica falla si el centro de datos designado falla o si el usuario se mueve a otra ubicación, lo que obliga a procesar las escrituras en un líder diferente.

###### Convergencia hacia un estado consistente

Cuando ocurre un conflicto, definimos una política para modificar el estado de la base datos hacia un estado que se considere óptimo, así nunca habrán inconsistencias. Esto significa que **todas las réplicas deben llegar al mismo valor final** una vez que todos los cambios se han propagado

Hay técnicas principales para lograr esto:

1. Last Write Wins: Se crea un id único para cada edición como un timestamp o un uuid. Luego si hay 2 ediciones conflictivas la correcta es la mayor de todas (la última en escribirse gana)

> [!warning]
> Esta técnica conlleva pérdida de datos, hay que valorar si conviene o no usarlo

2. Prioridad por ID de réplica: Dado a cada réplica leader un id único, si ocurre conflicto se considerará un réplica prioritaria y si el cambio es de esa réplica será el que se conserve

> [!warning]
> Esta técnica conlleva pérdida de datos, hay que valorar si conviene o no usarlo

3. Mergeando valores: Definir una forma de mezclar valores como una concatenación de palabras o algún comportamiento personalizado

###### Resolución Lógica del conflicto

Que el usuario decida: Guardar el conflicto en base de datos y luego mostrarle al usuario cómo lo quiere resolver él (como lo hace Git). Este paso suele ocurrir en 2 momentos, en la escritura, y en la lectura.

- En la escritura cuando la base de datos detecta un conflicto, actúa usando un script, este cambio no lo ve el usuario, en este caso suele guardar el conflicto para su posterior consulta

- En la lectura el usuario ve el conflicto guardado y decide como actuar, en base a eso la base de datos resuelve el conflicto

###### Resolución automática del conflicto

Estas son técnicas utilizadas para resolver conflictos automáticamente y de la forma más correcta posible, algunas técnicas son:

- Conflict-Free Replicated Datatypes (CRDT): Son estructuras de datos tipo mapas, listas, contadores, sets, que permiten guardar datos de forma concurrente. Son utilizadas por la base de datos Riak 2.0.

- Mergeable Persistent Data Structures: Guardan el historial de cambios de manera que se puedan realizar merges (similar a como lo hace Git).

- Operational transformation: Es una algoritmo usado por Google Docs y Etherpad para poder editar items ordenados concurrentemente como por ejemplo los caracteres de un texto.

> [!tip]
> Estas implementaciones todavía están verdes pero se siguen investigando para el futuro

#### Topologías de Multi-Leader replication

##### Circular (Anillo)

Los leaders van propagando los cambios a los followers de manera secuencia, como pueden haber múltiples leaders pueden haber bucles. Es soportado por defecto en varios sistemas.

> [!warning]
> Si un nodo falla se interrumpe el flujo de replicación

##### Estrella o Árbol

Estructura jerárquica clara; un nodo central (raíz) coordina la distribución a los demás. También tiene un punto único de falla, si el nodo de la raíz falla pues se interrumpe el flujo.

>[!warning]
> ##### Prevención de bucles
> 
> En las topologías circular y de estrella, para evitar que una actualización circule infinitamente, cada nodo tiene un identificador único. Cada escritura se etiqueta con los IDs de los nodos por los que ha pasado; si un nodo recibe un cambio que ya contiene su propio ID, lo ignora.

##### All-To-All

Todos los leaders propagan sus cambios a todos lados. Permitiendo una alta tolerancia a fallos ya que no hay puntos únicos de falla ya que los mensajes viajan por rutas redundantes. Es la topología más general y robusta para sistemas multi-líder complejos.

> [!warning]
> En esta topología los mensajes pueden "adelantarse" entre sí. Por ejemplo, un nodo podría recibir una actualización de un registro antes de haber recibido el mensaje de creación de dicho registro. Esto introduce el problema de la causalidad.

Para resolver los problemas de ordenamiento en topologías densas, el autor sugiere el uso de **vectores de versión**, aunque señala que muchas implementaciones actuales de replicación multi-líder aún carecen de una gestión de causalidad robusta.

### Leaderless Replication

La replicación sin líder (leaderless replication), es utilizada por bases de datos como Riak, Cassandra y Voldemort. En este tipo de replication no existe algo como un leader ya que todas las réplicas aceptan escrituras de todos los clientes haciendo posible que el failover no exista.

> [!tip]
> Leaderless replication es también conocida como Dynamo-Style porque Amazon lo popularizó en uno de sus papers al desarrollar DynamoDB.

#### Caso de uso

Al no existir failover está hecho para sistemas que requieren una alta disponibilidad pero deben tolerar un poco de delay en la consistencia ya que las bases de datos pueden demorar en actualizarse (consistencia eventual).

#### Estrategias de replicación

Para lograr este tipo de replication existen varias estrategias las cuales se basan en la consistencia eventual, esto quiere decir que las bases de datos en algún momento llegan a tener los datos sincronizados pero pueden demorar.

##### Write Quorums

Cada vez que un cliente necesita escribir datos lo hace en varias réplicas (no en todas), la cantidad de réplicas a las que se le tiene que hacer la escritura se llaman write quorums.

> [!important]
> Los quorum es el "número mínimo de votos" que necesita el sistema para que el paso se considere exitoso. Esto quiere decir que si se ejecuta correctamente el sistema está apto para replicarse.

##### Read Quorums

Cada vez que el cliente va a leer datos, se realiza una lectura en varias réplicas, esto para verificar que no haya inconsistencias, si en la minoría de las réplicas el resultado es distinto entonces el cliente hace un read repair. El número mínimo de réplicas a las cuales hacer la lectura se llaman read quorums.

##### Quorums

El funcionamiento de los quorums se basa en tres parámetros:

- `n` - el numero total de réplicas
- `w` - el numero mínimo de nodos a los cuales hay que escribir para que se pueda realizar la replicación y se considera exitosa la operación
- `r` - El número de lecturas que hay que hacer para verificar que el dato es válido

Para que un sistema garantice que una lectura devuelva el valor más actualizado, se debe cumplir la condición `w + r > n`.

Esta regla asegura que el conjunto de nodos donde se escribió y el conjunto de nodos donde se lee "se solapen" en al menos un nodo que contiene la versión más reciente del dato (tengan en común un nodo donde se hace lectura y escritura a la vez)

Esto garantiza que cuando el usuario escriba y luego lea al menos una réplica contiene el dato escrito, luego se puede hacer un read repair para sincronizar el resto de réplicas.

Por ejemplo, en un sistema con `n = 3` réplicas, configurar `w = 2` y `r = 2` permite que el sistema tolere el fallo de un nodo sin perder la capacidad de leer o escribir datos actualizados.

> [!warning]
> Aunque la fórmula se cumpla, no garantiza consistencia total. Si una escritura falla a mitad (se escribió en 1 de 3 nodos pero el cliente recibió error), las lecturas posteriores podrían ver el valor nuevo o el viejo de forma impredecible. Los quórums son para tolerancia a fallos, no necesariamente para linealizabilidad (consistencia fuerte).

##### Read Repair

Cuando un cliente detecta un valor antiguo durante una quorum read, escribe el valor nuevo de vuelta en la réplica desactualizada y lo actualiza él mismo, esto hace que el cliente sea el propio sistema de limpieza de datos.

##### Anti-Entropy Process

 Un proceso en segundo plano busca constantemente diferencias entre las réplicas y copia los datos que faltan de una a otra, aunque no garantiza un orden específico de copia

> [!tip]
> No todos los sistemas tienen implementado el anti-entropy process como Voldemort

##### Sloppy Quorums y Hinted Hadoff

En sistemas con gran cantidad de réplicas con números muy grandes de `w` aumenta la probabilidad de fallar al escribir en alguno de ellos, normalmente los nodos donde se escribe están asignados (nodos casa) si alguno de esos nodos falla se puede escribir en otro nodo no habitual con un tag que dice que ese nodo no es su casa sino que está temporalmente.

Luego al nodo casa volver a estar en línea los nodos vecinos le entregan los datos que guardaron temporalmente para mantener la consistencia, esto se llama Hinted Hadoff.

##### Limitaciones de los Quorums

A pesar de que en teoría ayudan a mantener la consistencia resulta que en la práctica tiene limitaciones. Errores pueden ocurrir:

1. Sloppy Quorum inconsistency: Si se usan Sloppy Quorums al escribir para mantener disponibilidad los datos pueden acabar en nodos que luego al leer nunca se consulten haciendo imposible que se detecten inconsistencias.

2. No se sabe quién fue primero: En escrituras que ocurren de forma concurrente no se sabe quien la hizo primero y ante un conflicto si se utiliza el método Last Write Win se pueden perder datos importantes debido a los desfases de los relojes (no se puede confiar en los relojes). La única solución a esto es mergear los datos para que no se pierda nada

3. Si ocurre una escritura concurrente no se sabe si al leer ese dato aparecerá o aparecerá el antiguo debido a que no se sabe en qué replica se ha escrito

4. Si al hacer un write quorum no se cumple el mínimo número de escrituras pero ya se escribió en varias réplicas, no hay garantía de hacer rollback.

5. Si un nodo que contiene el valor más reciente falla y sus datos se restauran desde una réplica que tiene un valor antiguo, el número de réplicas con el valor nuevo puede caer por debajo de `w`, rompiendo la condición del quórum.

6. Incluso si todo está correcto pueden ocurrir edge cases muy raros relacionados con el timing y los relojes.

> [!tip]
> Para tener mejor garantía ante estos problemas es requerido mecanismos de consenso y transacciones.

#### Estrategias para la concurrencia

Muchos de los problemas derivados de este tipo de replicación es el manejo de las escrituras concurrentes debido a que no se sabe la relación de causalidad entre escrituras (cual debió haber ocurrido primero).

Como no hay un líder que asigne un orden, dos clientes pueden escribir valores distintos para la misma clave simultáneamente. Los nodos pueden recibir estas actualizaciones en órdenes diferentes.

##### Last Write Wins

Igual que en Multileader replication el LWW puede ser una buena idea para resolver conflictos de consistencia, lo que a diferencia del multileader aquí realmente no se puede saber cual debió haber ocurrido antes debido a retrasos de escritura y el reloj por lo que si no se admite pérdida de datos este no puede ser el método a elegir.

> [!tip]
> Este es el único método que existe para manejar la concurrencia en Cassandra

##### Capturar el Happens-Before

El happens before sirve para definir si operaciones concurrentes tienen relación causal (una depende de la otra). Si tienen relación causal entonces podemos registrar datos para capturar de alguna manera el orden correcto en el que se tuvieron que ejecutar.

###### Número de versión

Es la forma más simplificada de capturar las relaciones de causalidad, utiliza interacción de cliente y servidor junto con el números de versiones para para guardar relación de causalidad. Usado cuando solo hay una réplica.

Cuando un cliente quiere escribir en una base de datos, el servidor mantiene un número de versión para cada objeto (o clave).

1. La base de datos asigna un número de versión (ej. v1) a un dato.
2. Cuando un cliente lee ese dato, el servidor le entrega el valor y el número de versión.
3. Cuando el cliente quiere modificar el dato, debe devolver el número de versión original.

Si el servidor ve que el número que devuelve el cliente coincide con el actual, incrementa a v2. Si no coincide, significa que alguien más modificó el dato en el intermedio y hay un conflicto.

###### Vectores de versión

Cuando hay más de una réplica con un número de versión no es suficiente porque puede darse el caso de que 2 nodos incrementen el número de versión al mismo tiempo.

Un vector de versión es una lista de números de versión, uno por cada réplica (ej. `[NodoA: 5, NodoB: 2]`). Mantener estos datos guardados aseguran la detección de hermanos que es otra técnica para manejar la concurrencia sin pérdida de datos.

###### Detección de hermanos y merge

Situación para explicar:

Imagina que los hermanos (siblings) son versiones de un mismo dato que se han "rebelado" porque el sistema no sabe cuál de las dos es la verdadera. Esto ocurre cuando dos personas cambian lo mismo al mismo tiempo sin saber lo que hizo la otra.

Imagina un carrito de compras que vive en un sistema distribuido con dos réplicas: **Nodo A** y **Nodo B**.

1. El carrito tiene `["Leche"]`.
* Su diccionario de versión es: `{ "A": 1 }`.


2. Ambas réplicas (A y B) tienen esa misma copia.

Dos usuarios (o procesos) modifican el carrito al mismo tiempo:

* En el Nodo A: El Usuario 1 añade "Pan".
* El Nodo A incrementa su número: `{ "A": 2 }`.
* Nuevo carrito en A: `["Leche", "Pan"]`.


* En el Nodo B: El Usuario 2 añade "Huevos".
* El Nodo B (que tenía la versión `{ "A": 1 }`) incrementa su propio número: `{ "A": 1, "B": 1 }`.
* Nuevo carrito en B: `["Leche", "Huevos"]`.


¿Cómo sabe el sistema que son hermanos?

Cuando el sistema intenta unir estas dos réplicas, compara sus diccionarios:

* Versión de A: `{ "A": 2, "B": 0 }` (ponemos 0 porque B no aparece).
* Versión de B: `{ "A": 1, "B": 1 }`.

El sistema aplica la regla de la "dominación":

* ¿Es A mayor que B? **No**, porque aunque en `A` es 2 > 1, en `B` es 0 < 1.
* ¿Es B mayor que A? **No**, porque aunque en `B` es 1 > 0, en `A` es 1 < 2.

Resultado: Ninguna versión "domina" a la otra. No hay una relación de abuelo-nieto, sino que son **concurrentes**. El sistema, al no poder decidir, guarda ambos valores y los marca como **hermanos**.

Ahora, cuando el siguiente usuario intente leer el carrito, el sistema le dirá: *"Tengo un problema, no sé si el carrito es `[Leche, Pan]` o `[Leche, Huevos]`.

El cliente (la aplicación) debe resolverlo. La forma más común es hacer un **Merge (unión)**:

* El cliente toma ambos, los junta: `["Leche", "Pan", "Huevos"]`.
* Envía la corrección al servidor con un nuevo vector que supere a ambos: `{ "A": 2, "B": 1 }`.

> [!warning]
> Este proceso es mucho más complejo pero impide que se pierdan datos al hacer escrituras concurrentes.

Es la base de cómo funcionan bases de datos como Riak.

> [!note]
> Mergearlos manualmente es doloroso. Por eso surgieron los CRDTs. Porque permiten que el sistema haga el merge sin que el programador tenga que escribir lógica compleja de resolución de conflictos.

---

https://youtu.be/DAONthD50g0?si=t6WEu32H7eGmSA-a
https://youtu.be/DAONthD50g0?si=6jJmlJmZYr2hxVr4
