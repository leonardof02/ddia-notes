El objetivo de este capítulo es integrar todo lo que hemos aprendido del libro y proponer buenas prácticas y las mejores técnicas para construir aplicaciones mantenibles, confiables y escalables.

## Data Integration

Aquí vemos algunas enseñanzas y recomendaciones del autor de como usar las tecnologías para tratar los datos cuando la aplicación crece. Lastimosamente **no hay una bala de plata o tecnología universal que resuelva todos los problemas**, por el contrario, las aplicaciones complejas suelen requerir la combinación de varios softwares especializados para satisfacer sus necesidades.

> [!tip]
> Muchos desarrolladores dicen "El 99% de los devs solo necesitan X tecnología" o "no necesitan X tecnología", esto se basa más en su experiencia que en el uso real de la tecnología, puede que en los proyectos en los que ha trabajado realmente hayan o no hayan sido necesarias pero un proyecto puede tener requsitos totalmente distintos a otros.

### Combinando herramientas especializadas

Muchas veces necesitamos combinar herramientas para que tenga sentido el uso que le damos a los datos como por ejemplo una base de datos OLTP junto con una tecnología de Full text search index.

Esto se puede hacer de varias formas porque por ejemplo, PostgreSQL ya trae una funcionalidad para Full Text Search. Ahora bien hay casos especializados donde es importante usar una herramienta personalizada para el Full Text Search. Hay muchos casos distintos.

Lo mismo pasa con los cachés y otras bases de datos desnormalizadas o OLAP, sobre las cuales es necesario mantener algoritmos de recomendación o Machine Learning. Estas bases de datos se necesitan mantener sincronizadas con el resto usando técnicas como Message Brokers etc.

#### Razonamiento sobre los flujos de datos

Siempre se debe tener en cuenta en un sistemas, las entradas y las salidas de los datos. Por donde entran los datos y cual es la fuente de la verdad y cuales son datos derivados, cual es la fuente desde la cual se derivan y a donde van a parar.

Suponiendo que el usuario utiliza un sistema de Change Data Capture para sincronizar la base de datos con un Full Text Index, esto garantiza que siempre lleguen los datos derivados pero ocurre un problema que es el problema del orden, ¿Qué pasa si las cosas llegan en orden contrario por ejemplo un delete y luego un update cuando el orden real era update y luego delete? Esto crea datos inconsistentes entre los 2 sistemas.

Como solución se recomienda siempre centralizar todas las entradas de usuario a través de un sistema único que decida el orden de todas las escrituras (como una base de datos de registro o un log de eventos). Esto es una aplicación de la técnica de **State Machine Replication** con Total Order Broadcast.

A partir de ese orden total, es mucho más sencillo derivar otras representaciones procesando las escrituras en el mismo orden, lo que permite que el sistema sea determinista, idempotente y más fácil de recuperar ante fallos.

> [!important]
> Decidir entre si usar Event Sourcing o Change Data Capture es menos importante que decidir el orden total de los datos según van entrando
> 

#### Datos Derivados (Log based) vs. Transacciones distribuidas

Tanto los datos derivados como las transacciones distribuidas tienen el objetivo de mantener la consistencia entre diferentes sistemas de datos, pero lo logran mediante métodos y filosofías muy distintas.

##### Transacciones distribuidas

Las transacciones distribuidas se basan en la coordinación síncrona, utilizan bloqueos para la exclusión mutua y protocolos de compromiso atómico (como el two-phase commit) para asegurar que un cambio ocurra en todos los sistemas o en ninguno.

###### Garantías

Las transacciones distribuidas suelen ofrecer garantías de Linealizabilidad, lo que permite, por ejemplo, que un usuario pueda "leer sus propias escrituras" de forma inmediata.
###### Problemas

Las transacciones distribuidas (especialmente protocolos como XA) tienen un pobre desempeño y tolerancia a fallos; un fallo en un solo participante puede bloquear a todo el sistema y propagar errores locales a gran escala. Además de que lograr la coordinación requiere del doble de tiempo por lo que puede tener un rendimiento pobre.

La coordinación síncrona requerida por las transacciones limita la escalabilidad y la disponibilidad en entornos distribuidos o geográficamente dispersos. 

##### Datos Derivados Log Based

Los sistemas de datos derivados suelen utilizar registros (logs) asíncronos para integrar la información. Se basan en un log ordenado de eventos (como en el Change Data Capture o el Event Sourcing) para propagar los cambios.

El sistema decide un orden total para las escrituras y los sistemas derivados consumen ese log para actualizar sus propias representaciones.

###### Ventajas

 Los sistemas basados en logs están débilmente acoplados. Si un consumidor de datos (como un Full Text Search Index) falla o se ralentiza, el log sirve como búfer, permitiendo que los productores y otros consumidores sigan funcionando sin verse afectados. El sistema fallido simplemente se pone al día cuando se recupera.
 
El enfoque de datos derivados permite "desagregar la base de datos" (unbundling), tratando a los diferentes sistemas (cachés, índices, analítica) como si fueran componentes de una sola base de datos organizacional integrada de forma asíncrona.

###### Desventajas

Los sistemas de datos derivados suelen actualizarse de forma asíncrona, lo que significa que no ofrecen las mismas garantías de tiempo por defecto y operan bajo un modelo de consistencia eventual.

> [!tip]
> Es posible lograr una integridad fuerte (asegurar que los datos no se pierdan ni se dupliquen) en sistemas de datos derivados sin recurrir a transacciones distribuidas complejas.

#### Límites del Total Ordering

Programar un log de eventos que garantize orden total es fácil en sistemas pequeños, los problemas comienzan a surgir a medida que van creciendo poco a poco y van surgiendo limitaciones.

##### Logs particionados ambiguos

En la mayoría de casos para construir un log de eventos, se necesita escribir el log en un nodo líder el cual mantiene y decide el orden. Si el volumen de eventos es tan grande que una sola máquina no lo puede procesar es necesario incluir más nodos (partitioned logs). Con varias máquinas el orden se vuelve ambiguo

##### Problemas de distribución geográfica

Para mantener los datacenters dispersos geográficamente sincronizados en el caso de que uno ente offline, se utiliza un enfoque de Multi-Leader replication entre ellos.

Debido a los retardos de red, resulta ineficiente coordinar un orden global síncrono, lo que implica que no existe un orden definido para eventos que se originan en centros de datos distintos.

##### Arquitectura de microservicios

En un modelo de microservicios, cada servicio se despliega con su propio estado duradero e independiente. Cuando dos eventos se originan en servicios diferentes, no hay un orden compartido predefinido para ellos, lo que dificulta la consistencia global basada solo en el ordenamiento.

##### Clientes con Estado y Operación Offline

Las aplicaciones que mantienen un estado en el dispositivo del usuario (como apps móviles que funcionan sin conexión) presentan un reto adicional: los clientes y los servidores muy probablemente verán los eventos en órdenes distintos. Esto rompe la ilusión de una línea de tiempo única y compartida.

##### Cuellos de botella en el consenso

La mayoría de los algoritmos de consenso están diseñados para situaciones donde un solo nodo puede procesar todo el flujo, y aún es un problema de investigación abierto crear algoritmos que escalen más allá de ese rendimiento o que funcionen bien en entornos geográficamente dispersos.

#### Ordenando eventos para capturar Causalidad

En la integración de datos, cuando no es factible mantener un orden total de todos los eventos debido a problemas de escala o distribución geográfica, el sistema debe enfocarse en capturar la causalidad para mantener la coherencia.

La causalidad impone un orden parcial donde las causas deben preceder a sus efectos; por ejemplo, una pregunta debe aparecer antes que su respuesta o la creación de una fila antes de su actualización.

###### Importancia de la causalidad

Si un sistema no captura las dependencias causales, pueden ocurrir situaciones confusas para los usuarios. Un ejemplo claro ocurre en las redes sociales: si un usuario elimina a alguien de su lista de amigos y luego envía un mensaje quejándose de esa persona, el sistema debe procesar primero el evento de "eliminar amigo".

Si estos eventos se almacenan en lugares distintos y la notificación del mensaje se procesa antes que el cambio de estado de amistad, el ex-amigo podría recibir incorrectamente una notificación del mensaje ofensivo.

###### Soluciones

1. Sellos de tiempo lógicos (Sequence number ordering): Pueden proporcionar un ordenamiento total sin necesidad de coordinación centralizada, aunque obligan a los destinatarios a manejar eventos que llegan fuera de orden y requieren el paso de metadatos adicionales.

2. Registrar el estado observado ("Reads are events too"): Si el sistema registra el identificador único del estado que el usuario vio antes de tomar su decisión (por ejemplo, ver que el amigo ya fue eliminado), cualquier evento posterior puede referenciar ese identificador para grabar explícitamente la dependencia causal.

3. Algoritmos de resolución de conflictos: Ayudan a procesar eventos entregados en orden inesperado para mantener el estado del sistema, pero no sirven para acciones con efectos secundarios externos, como el envío de una notificación (una vez enviada, no se puede "des-enviar" mediante resolución de conflictos).

### Batch y Stream Processing

La integración de datos hecha correctamente consiste en que datos de entrada puedan ser derivados en datos de salida correctamente donde todo lo que entre llegue a donde tiene que llegar.

Para esto se utiliza el Batch Processing y el Stream Processing, estos 2 son sistemas de datos derivados que manipulan datos de entrada y los entregan correctamente, veremos técnicas de como se utilizan en un sistema.

El batch processing procesa datos de tamaño fijo, este es ideal para procesar datos históricos, mientras que el Stream processing es ideal para procesar datos en tiempo real que van llegando debido a que los datos del stream no tienen final, todo ocurre mientras va llegando.

#### Evolución mediante el Reprocesamiento

Una ventaja clave de mantener estados derivados es la capacidad de evolucionar la aplicación. Si los requisitos cambian (por ejemplo, necesitas un nuevo esquema o índice), puedes reprocesar los datos históricos existentes para derivar una nueva vista sin interrumpir la anterior.

Esto permite una migración gradual donde las versiones antigua y nueva coexisten hasta que la nueva esté validada.

#### Arquitectura lambda

La arquitectura lambda es una propuesta diseñada para que el procesamiento por lotes (batch) y el procesamiento de flujos (stream) puedan convivir juntos con el fin de crear sistemas de datos a gran escala.

La idea central es que los datos entrantes deben registrarse añadiendo eventos inmutables a un conjunto de datos que crece constantemente, un enfoque similar al event sourcing. Luego se ejecutan simultáneamente un sistema de procesamiento por lotes (como Hadoop MapReduce) y un sistema de procesamiento de flujos (como Storm).

Luego el flujo sería el siguiente

1. El stream processor consume los eventos a medida que llegan y produce rápidamente una actualización de la vista. Sin embargo, esta vista se considera aproximada

2. Capa de lotes (exacta): El batch processor consume el mismo conjunto de eventos más tarde y genera una versión corregida y exacta de la vista derivada.

Este enfoque se basaba originalmente en la creencia de que el procesamiento por lotes es más simple y menos propenso a errores, mientras que los sistemas de flujo eran vistos como menos confiables o difíciles de hacer tolerantes a fallos.

##### Problemas

Doble mantenimiento: Requiere un esfuerzo significativo para mantener la misma lógica de negocio funcionando en dos marcos de procesamiento distintos.

Dificultad de fusión: Combinar las salidas de ambas tuberías para responder a las consultas de los usuarios es complejo, especialmente si se involucran operaciones como joins o sesiones.

Costo de reprocesamiento: Reprocesar frecuentemente todo el conjunto de datos históricos en la capa de lotes resulta extremadamente costoso en conjuntos de datos muy grandes.


Hoy en día es posible obtener los beneficios de la arquitectura lambda sin sus desventajas mediante la unificación del procesamiento por lotes y de flujos en un solo sistema. Esto se logra mediante motores que pueden reproducir eventos históricos a través de la misma lógica que maneja los eventos recientes, garantizando semánticas de procesamiento "exactamente una vez" (exactly-once).

#### Arquitectura Kappa

Es la respuesta a los problemas de la Arquitectura Lambda (el doble mantenimiento). Propone eliminar por completo la capa de procesamiento por lotes (Batch) y tratar todo como un flujo continuo (Stream).

Si necesitas reprocesar datos históricos de hace 3 años, simplemente reproduces el log de eventos en Kafka desde el principio a máxima velocidad a través del motor de streaming (ej. Apache Flink). Así, tienes un solo framework de procesamiento, un solo código base y eliminas la complejidad de fusionar resultados.

## Descomposición (unbundling) de base de datos

A un nivel abstracto, todos los tipos de bases de datos o sistemas de archivos realizan la misma función: almacenar datos y permitir su procesamiento y consulta.

Existen 2 filosofías:

1. La filosofía Unix: Se centra en ofrecer abstracciones lógicas pero de bajo nivel (como tuberías y archivos que son solo secuencias de bytes) para que los programadores las compongan.

2. La filosofía de las bases de datos relacionales: Busca ofrecer abstracciones de alto nivel (como SQL y transacciones) que oculten por completo la complejidad de las estructuras de datos en disco, la concurrencia y la recuperación de fallos.

> [!tip]
> El movimiento NoSQL puede interpretarse como un intento de aplicar el enfoque de Unix (abstracciones de bajo nivel) al almacenamiento de datos distribuidos.

### Componiendo varias tecnologías de datos

El punto de partida práctico del "unbundling" es reconocer que las bases de datos están compuestas por varias funciones internas que a menudo damos por sentadas:

1. Índices secundarios.
2. Vistas materializadas.
3. Logs de replicación.
4. Índices de búsqueda de texto completo.

La idea central es que, en sistemas modernos complejos, estas funciones ya no ocurren dentro de un solo producto de software, sino que se distribuyen en diferentes herramientas (un motor de búsqueda, una caché, un almacén de datos) gestionadas por distintos equipos.

#### Creación de índices

La creación de índices es un ejemplo clave de que los conceptos de las bases de datos siempre están relacionados de alguna forma. Ya que al crear un índice en la base de datos ocurre lo mismo que hacer otras operaciones externas.

Crear un índice requiere escanear un "snapshot" consistente de la tabla para poder asignar los nuevos índices a las filas existentes, igual que cuando se configura un nuevo seguidor en la replicación o se inicia un sistema de Change Data Capture (CDC), ambos requieren escanear un snapshot previo.

#### La Meta-base de datos de todo

Todos los sistemas de datos integrados en una empresa se pueden ver como una gran base de datos abstracta integrada. Cada vez que un stream o un batch process transporta datos de una lado a otro es como si mantuviera un índice o una vista materializada actualizada.

1. Los procesadores de streams y batch son como los triggers y stored procedures de esta gran base de datos

2. Cada base de datos distinta (NoSQL, Cache, Graph, SQL) es como los distintos tipos de índice como el B-Tree, Hash index, y Spatial Index.


Debido a que no hay un sistema de base de datos que sea el indicado para todo, hay 2 caminos posibles para la integración de datos.

##### Bases de datos federadas (Unificar lecturas)

Su objetivo es crear una interfaz de consulta unificada que sea capaz de consultar varios motores de almacenamientos distintos desde un solo lugar. Puede ser por ejemplo un Polystore.

Una "base de datos federada" no suele ser un producto único que compras, sino más bien una capacidad o una arquitectura que ciertos sistemas permiten configurar.

> [!important]
> Muchas bases de datos permiten que estas se puedan integrar federadamente como parte del Polystore como el PostgreSQL Foreign Data Wrappers - FDW o el MariaDB Connect Storage Engine

##### Bases de datos descompuestas (Unificar escrituras)

 A diferencia de la federación, el unbundling busca sincronizar las escrituras entre sistemas dispares. En lugar de usar transacciones distribuidas (que considera poco robustas), propone usar logs de eventos compartidos e idempotencia para asegurar que todos los sistemas se mantengan en sincronía de forma asíncrona pero confiable.
 
##### Hacer que el unbundling funcione

Desacoplar los sistemas de datos utilizando un log de eventos e idempotencia es el mejor enfoque para mantener un sistema libre, desacoplado y escalable.

- A nivel de sistema: Si un componente falla o va lento, el log de eventos sirve como búfer, permitiendo que el resto del sistema siga funcionando sin verse afectado por una falla local.

- A nivel humano: Permite que diferentes equipos mantengan y evolucionen sus propios componentes (el buscador, la caché, etc.) de forma independiente, siempre que respeten la interfaz del log de eventos.

> [!note]
> El autor dice que el unbundling no debe funcionar como competencia a usar una sola base de datos porque es mejor o porque tiene mejor rendimiento, es siemplemente un enfoque para poder aceptar variedad en la carga de trabajo y en la gestión organizacional y de equipos

> [!important]
> Aunque tenemos las piezas, todavía falta un lenguaje de alto nivel equivalente al shell de Unix que permita declarar flujos de datos de forma sencilla, como un simple pipe: `mysql | elasticsearch`, para que la infraestructura se encargue automáticamente de la sincronización.

### Diseñando aplicaciones según el flujo de los datos

El modelo de arquitectura más robusto para diseñar aplicaciones segun el flujo de los datos es utilizar el código de aplicación como una "función de derivación" y separarlo de la gestión del estado del sistema, que aquí entrarían las distintas tecnologías de datos como cache, motores de bases de datos, colas de mensaje, etc.

#### Código como función de derivación

Toda la manipulación de datos puede verse como una función de transformación:

- Índices y búsqueda: Un índice secundario o de búsqueda es un conjunto de datos derivado mediante una función a partir de los datos base para generar una nueva estructua.

- Full text search index: Es una funcion de parseo del lenguaje aplicado a toda una serie de datos para generar un índice basado en el significado de las palabras.

- Aprendizaje automático: Un modelo de ML es un conjunto de datos derivado de los datos de entrenamiento mediante funciones de extracción de características y análisis estadístico.

- Cachés: Una caché suele contener datos agregados en la forma exacta en que se mostrarán en la interfaz de usuario, derivados de múltiples fuentes.

#### Separar el código del estado de una aplicación

Se debe tener clara la separación entre lo que es código y lo que es el estado. El estado representa los datos que existen, que normalmente la base de datos es la que se encarga de guardarlo.

El código no debe persistir ningún estado, sino ser stateless para que sea facilmente replicable, de lo contrario el estado es dificil de transportar o replicar por lo que debe tener un trato distinto y no deben tener otra responsabilidad que mantener el estado o sea no contener lógica, de eso se encarga el código.

El problema de esto es que en muchos lenguajes de programación no puedes simplemente reaccionar a los cambios de estado, sino que necesitas hacer polling que es ineficiente o implementar el patrón observer a través del código.

#### Dataflow: Manejando cambios de estado en el código de la aplicación

Hay que dejar de ver a las bases de datos como una variable pasiva que es manipulada por la aplicación. En cambio una aplicación utiliza la base de datos como un estado el cual está escuchando constantemente a sus cambios para disparar cambios de estado en otro lugar.

Para datos derivados no basta con enviar mensajes como en una cola de tareas tradicional. Para que los datos derivados sean útiles, se necesita:

1. Orden Estricto de Mensajes: Si el usuario cambia su nombre dos veces, los sistemas derivados deben procesar esos cambios en el mismo orden. Si se invierten, el índice quedará con datos viejos.

2. Tolerancia a Fallos Extrema: En una cola de tareas, perder un mensaje de "enviar email" es malo, pero el sistema sigue funcionando. En datos derivados, perder un solo mensaje hace que tu base de datos y tu caché dejen de estar sincronizadas para siempre.


Aunque el orden y la tolerancia a fallos suenan difíciles de lograr. Son mucho más baratos computacionalmente que las transacciones distribuidas (como el protocolo 2PC).

Son más robustos operacionalmente, ya que permiten que las partes del sistema se muevan a velocidades diferentes sin bloquearse entre sí.

#### Microservices RPC vs. Microservices Dataflow

Aunque ambos buscan el "acoplamiento débil" para que los equipos trabajen de forma independiente, la diferencia radica en cómo se comunican:

Microservicios tradicionales: Usan peticiones síncronas (REST/RPC). Un servicio "A" llama a "B" y espera sentado la respuesta.

Dataflow: Usa flujos de mensajes unidireccionales y asíncronos. Los servicios reaccionan a eventos a medida que llegan.

##### Ejemplo: Conversión de moneda

- Enfoque Síncrono: Para procesar una compra, el servicio llama por red a un Servicio de Tipo de Cambio. Si ese servicio está caído o la red es lenta, la compra falla o se retrasa.

- Enfoque Dataflow: El servicio de compras se suscribe a un flujo de cambios en el tipo de cambio y guarda la tasa actual en una base de datos local. Cuando llega una compra, consulta su propia memoria. No hay llamada de red en el momento crítico.

La petición de red más rápida y fiable es la que no se hace.

En el modelo de Dataflow, lo que antes era una llamada a una API se convierte en un Stream-Table Join. Estás uniendo el flujo de "compras" con la tabla local de "tipos de cambio".

Un problema compartido por ambos enfoques es el tiempo. Si necesitas reprocesar una compra de hace un mes, no te sirve el tipo de cambio de hoy. Debes ser capaz de obtener el tipo de cambio histórico que era válido en el momento original de la transacción.

En una celda pones un dato y, automáticamente, todas las celdas que dependen de ella se actualizan.

Construir aplicaciones así donde los datos derivados se actualizan solos al cambiar la fuente es, según el autor, el futuro de los sistemas de datos.

### Observando el estado derivado

En los sistemas Dataflow existen 2 caminos:

1. Camino de escritura (Write path o Push): Es la parte del trayecto donde los datos se recolectan, se transforman y se actualizan en los conjuntos de datos derivados (índices, vistas, modelos) de forma eager (ansiosa) tan pronto como llegan

2. Camino de lectura (Read path o pull): Es lo que ocurre cuando alguien solicita datos; el sistema lee del conjunto derivado y construye una respuesta para el usuario de forma lazy (perezosa).

De esta forma siempre las lecturas son optimizadas ya que toda la carga de trabajo se hizo en la escritura, como los índices.

#### Cachés y vistas materializadas

El autor define a los índices, los cachés y las vistas materializadas de una forma muy elegante: son herramientas para mover la frontera entre el camino de escritura y el de lectura.

Al usar un caché de consultas comunes, decides hacer un trabajo extra durante la escritura (actualizar el caché cuando llega un documento nuevo) para que las búsquedas más frecuentes no cuesten nada al leer.

#### Ejemplo de Twitter

Cuando se trabaja con usuario comunes en Twitter usa un enfoque Eager. Cuando escribes un tuit, el sistema trabaja "ansiosamente" para insertarlo en el timeline de todos tus seguidores.

Cuando son influencers o celebridades, si una cuenta con 100 millones de seguidores tuitea, el trabajo de escritura sería demasiado pesado. Ahí el sistema se vuelve Lazy: no distribuye el tuit de inmediato, sino que espera a que los seguidores entren a la app para "ir a buscar" el tuit de la celebridad.

> [!conclusion]
> No existe una forma "correcta" de diseñar un sistema; solo existe la decisión de dónde prefieres que ocurra el esfuerzo. Si quieres lecturas rápidas, debes pagar el precio en la escritura precomputando datos (vistas materializadas, índices, cachés).

#### End to End Events y estado en el cliente

Las aplicaciones modernas están rompiendo el modelo tradicional de "cliente sin estado". Las aplicaciones móviles y de una sola página (SPA) ahora mantienen estado local que se sincroniza en segundo plano.

En lugar de que el navegador consulte periódicamente si hay cambios (polling), el servidor puede usar protocolos como WebSockets o Server-Sent Events para empujar los cambios de estado activamente hacia el cliente.

Esto permite que el camino de escritura se extienda hasta el usuario final, permitiendo que la interfaz se actualice casi instantáneamente cuando ocurre un cambio en cualquier parte del sistema tratando el cliente como un caché.

Esto se puede utilizar para crear aplicaciones offline-first, y en el caso de que el evento no pueda llegar al usuario, este puede aprovecharse del offset de mensajes consumiendo de una cola para actualizarse una vez vuelva a estar online.

#### Las lecturas también son eventos

Normalmente, las escrituras pasan por un log de eventos, mientras que las lecturas son peticiones de red transitorias que van directamente a los nodos de almacenamiento.

Si se tratan a las lecturas como eventos puede ser muy poderoso ya que podemos guardar lo que vio el usuario antes de realizar una determinada acción y correlacionarlos mediante un Stream-Join y poder auditar y rastrear dependencias causales.

> [!warning]
> Registrar las solicitudes de lectura en un log duradero incurre en un costo adicional de almacenamiento y de E/S.

#### Procesamiento Multi-Partición

Cuando una consulta solo afecta a una partición es sencilla, pero cuando necesitas combinar datos de muchos lugares como calcular cuántas personas totales vieron un link en Twitter sumando los seguidores de cada tuitero, el sistema debe hacer coodinaciones extra.

El autor propone usar la infraestructura de los procesadores de flujos (como Storm o Flink) para ejecutar estas consultas distribuidas:

1. Enrutamiento: Enviar la sub-consulta a la partición correcta.

2. Joins Distribuidos: Combinar los resultados de diferentes fuentes (IP, email, dirección física) en tiempo real, algo vital en sistemas de prevención de fraude.

Kleppmann aclara que para la mayoría de los casos, es más sencillo usar una Base de Datos de Procesamiento Masivamente Paralelo (MPP), que ya tiene estas funciones integradas en su motor interno.

Solo se recomienda implementar esto manualmente mediante procesadores de streams cuando:

1. Estás llegando al límite técnico de las bases de datos convencionales.

2. Necesitas una escala masiva que requiere un control total sobre cómo se mueven los mensajes y cómo se unen las particiones.

## Abogando por la corrección de los datos

### End-To-End Arguments

Aunque el nivel de debilidad de las transacciones de las bases de datos sea el más bajo y por tanto el más confiable no quita que haya errores en las bases de datos que la lleven a un estado incosistente.

Aquí muestro algunos de los errores que no dependen de ningun fallo de base de datos y aún así pueden terminar en datos incorrectos.

#### Operaciones de "solo una vez"

Si es necesario realizar operaciones que se deben realizar una sola vez, como una transferencia bancaria, puede darse el caso de que por un fallo termine reproduciéndose 2 veces cuando decides reintentar, esto es peligroso.

Esto se soluciona teniendo en cuenta la idempotencia, tratando por todos los medios de que las operaciones sean idempotentes ya sea de forma natural o usando técnicas como metadatos e indempotence key.

> [!warning]
> También puedes decidir ignorar el mensaje para evitar duplicados lo que puede incurrir en mala experiencia del usuario o en pérdida de datos.

#### Supresión de duplicados

El protocolo TCP es excelente suprimiendo duplicados (usando números de secuencia), pero su protección termina donde termina la conexión. Si la conexión se corta después de enviar un `COMMIT` pero antes de recibir la respuesta, el cliente queda en un estado de incertidumbre.

Tambien suele ocurrir con HTTP o websocket, el mensaje se pudo haber procesado pero puede haber fallado la respuesta debido a conexion lenta del cliente.

La solución es tratar la transacción de forma End-To-End no como algo de la base de datos, tratarlo como un comando con identidad y manejar idempotencia.

#### Identificadores de operación

Esta es la solución a muchos de los problemas de duplicación, cada operación de mutación de la base de datos debe tener un identificador, para por si se da el caso de que se ejecuta 2 veces el navegador envíe el mismo id 2 veces.

Esto se puede utilizar para identificar mensajes duplicados

La estrategia consiste en crear una tabla de peticiones (`requests`) con una restricción de unicidad (`UNIQUE`) sobre el ID.

El código se vería algo así

```sql
ALTER TABLE requests ADD UNIQUE (request_id);

BEGIN TRANSACTION;

INSERT INTO requests (request_id, from_account, to_account, amount) VALUES('0286FDB8-D7E1-423F-B40B-792B3608036C', 4321, 1234, 11.00);

UPDATE accounts SET balance = balance + 11.00
	WHERE account_id = 1234;
	
UPDATE accounts SET balance = balance - 11.00
	WHERE account_id = 4321;
	
COMMIT;
```

> [!important]
> Esta técnica es mucho más robusta que un "check-then-insert" en el código de la aplicación, ya que las bases de datos relacionales mantienen la restricción de unicidad correctamente incluso en niveles de aislamiento débiles.

La solución real es generar un ID único en el cliente y pasarlo hasta la base de datos para verificar que la operación se procese solo una vez, aplicando el principio de diseño de "extremo a extremo".

Esta tabla de requests es, en realidad, un log de eventos. Una vez que el evento (la petición) se ha guardado de forma segura y única, los cambios reales (actualizar saldos) podrían ocurrir incluso en una transacción distinta o ser procesados por un sistema de flujo de datos (downstream consumer).

Mientras ese consumidor procese cada evento exactamente una vez (usando de nuevo el ID para deduplicar), el sistema será consistente.

#### El principio End-To-End Argument

Delegar la responsabilidad de la "corrección" de los datos solo a las capas bajas (como la base de datos o el protocolo de red) es un error de diseño. El principio End-To-End de 1984 dice que una funcion en un sistema solo puede ser implementada correctamente con el conocimiento y la ayuda de la aplicación y sus endpoints.

Quiere decir que tenemos que manejar la integridad de operaciones en la capa del código de aplicación también.

Un ejemplo de esto en capas más bajas es el Checksum de red. TCP y Ethernet tienen checksums para detectar si un paquete se corrompió en el cable, pero esto funciona bien en TCP porque entrega paquetes, en una aplicación normal si se quiere seguridad total, la aplicación debe calcular su propio checksum al crear el dato y verificarlo al leerlo.

##### La ilusión de la abstracción perfecta

Las bases de datos y los protocolos de red (TCP) intentan ocultar los fallos del mundo real (discos rotos, cables cortados) detrás de abstracciones limpias (Transacciones, Paquetes en orden). El End-to-End Argument nos advierte que estas abstracciones siempre tienen fugas (leaky abstractions). Un TCP intacto no te salva si el usuario hace doble clic en el botón de "Pagar" por culpa de un WiFi inestable. Solo la aplicación final (generando un UUID en el frontend y verificándolo en la base de datos) puede cerrar esa brecha.

##### Problema de las transacciones

Las transacciones son una abstracción maravillosa porque reducen miles de problemas (crashes, red, concurrencia) a solo dos resultados: Commit o Abort. Sin embargo, tienen dos grandes problemas:

1. Son caras: Especialmente las transacciones distribuidas (entre distintos sistemas), lo que lleva a muchos desarrolladores a evitarlas.

2. Son insuficientes: No cubren el tramo entre el usuario y el servidor.

Cuando evitamos las transacciones por rendimiento, terminamos intentando implementar mecanismos de tolerancia a fallos en el código de la aplicación.

> [!important]
> Razonar sobre fallos parciales y concurrencia es extremadamente difícil. La mayoría de los mecanismos implementados a nivel de aplicación están rotos, lo que resulta en pérdida o corrupción de datos.

### Forzando las validaciones

#### Asegurando valores únicos en bases de datos

Garantizar que algo sea único es, en el fondo, un problema de consenso. Para que un sistema diga "este ID es único", todos los nodos deben estar de acuerdo. Si dos usuarios en diferentes partes del mundo intentan registrar el mismo username al mismo tiempo, el sistema debe decidir cuál gana y cuál falla.

Como solución a esto podríamos tener una arquitectura Single Leader. Todas las peticiones pasan por un solo nodo que es el que crea los valores únicos.

El problema es que ese nodo se convierte en un cuello de botella y, si falla, el sistema deja de funcionar hasta que se elija un nuevo líder lo cual nos devuelve al difícil problema del consenso.

Si se quiere escalar no se puede meter todo el tráfico en un solo nodo líder ya que actúa como cuello de botella. La solución para escalar es particionar (sharding) los datos basándose en el valor que quieres que sea único:

Si el `request_id` debe ser único, todas las peticiones con el mismo ID deben viajar siempre al mismo nodo (partición).

Si el username debe ser único, usas un hash del nombre para decidir a qué servidor enviarlo.

De esta forma, cada nodo es "líder" solo de su pedazo de datos, permitiendo que el sistema crezca horizontalmente.

#### Asegurando valores únicos en logs de mensajes

Un log garantiza un orden total: si dos mensajes llegan al log, uno siempre irá después del otro. Kleppmann explica que tener un log ordenado es matemáticamente equivalente a alcanzar un consenso.

Para escalar la verificación de unicidad en los log se utilizan también particiones. Con un enfoque de routing por hash, todas las peticiones para registrar por ejemplo un mismo nombre de usuario van a parar al mismo lugar, esto asegura que si hay un conflicto pare siempre a resolverse en un mismo lugar.

Un procesador de streams lee los intentos por el username de forma secuencial. Como es una serie de mensajes es imposible que se puedan procesar 2 nombres a la vez. Si el nombre está libre, se guarda y se marca como ocupado y emite un mensaje de `SUCCESS`. Si no está libre ocurre un `Error`.

El cliente solamente observa el flujo de salida y espera a ver si su petición fue aceptada o rechazada.

#### Procesado multipartición

Cómo hacer una transacción entre particiones sin siquiera usar Transacciones Distribuidas o Atomic Commit.

En el ejemplo de un banco, si las cuentas están separadas por servidores, y el Servidor 1 tiene la cuenta A y el Servidor 2 tiene la cuenta B y se desea hacer una transacción desde la cuenta A a la B necesitan ponerse de acuerdo y si uno de ellos es lento entonces será lenta la transacción.

Esto se arregla con un flujo de datos en 3 etapas:

Etapa 1: Registro del deseo (Durabilidad)

El cliente envía la petición con un Request ID único. Esto se guarda en un log. En cuanto el mensaje está en el log, la operación es "inevitable". Ya no dependemos de si el cliente se desconecta.

Etapa 2: Derivación de instrucciones

Un procesador lee ese log y emite dos mensajes nuevos: uno de "restar dinero" (para la partición A) y otro de "sumar dinero" (para la partición B). Ambos llevan el mismo Request ID original.

Etapa 3: Aplicación y Deduplicación

Los procesadores finales reciben estas instrucciones. Si por un fallo el procesador de la Etapa 2 envía la instrucción dos veces, el procesador final simplemente usa el Request ID para decir: "Ya apliqué esta resta/suma, la ignoro".

De esta forma cada partición trabaja a su máxima velocidad sin esperar a las demás. No hay un bloqueo global y los datos fluyen de forma natural.

Kleppmann sugiere añadir un paso previo: un procesador particionado por "Cuenta de Origen" que mantenga los saldos en tiempo real. Solo si ese procesador valida que hay dinero, permite que la petición pase a la Etapa 1 del log.

### Integridad y puntualidad

La consistencia de un sistema se divide en 2 la puntualidad y la integridad

#### Puntualidad

Se refiere a qué tan actualizado está lo que el usuario ve en relación con los últimos cambios realizados.

Problema: Si lees de una réplica que tiene retraso, ves datos viejos.
Solución: Se logra mediante la linealizabilidad (que todo parezca suceder instantáneamente).

La falta de puntualidad es temporal. Si esperas unos segundos y vuelves a intentar la lectura, el sistema se habrá "puesto al día".

En una base de datos tradicional, el escritor espera a que se confirme la transacción y, a partir de ahí, todos ven el cambio. En sistemas de flujos de datos (streams), esto es más difícil porque son asíncronos por diseño.

#### Integridad

Es la ausencia de corrupción y a que los datos sean correctos y no contradictorios.

Problema: Datos perdidos, índices que no coinciden con la tabla principal o estados falsos.

Solución: Se apoya en la Atomicidad (todo o nada) y la Durabilidad del modelo ACID.

#### Regla de oro de la consistencia eventual

La consistencia eventual no significa que los datos se puedan perder o corromper. Significa puramente una pérdida temporal de Puntualidad (Timeliness). Mientras tu sistema mantenga una Integridad estricta (mediante logs inmutables, identificadores únicos de operación e idempotencia), el sistema siempre terminará siendo correcto. Perder la puntualidad es aceptable; perder la integridad es catastrófico.

#### Correctitud en sistemas Dataflow

En sistemas de transacciones distribuidas la integridad y puntualidad está garantizadas, el problema es que consume mucho rendimiento. Esto se puede lograr también en sistemas de flujo de eventos o Dataflow.

Para lograr puntualidad en el enfoque Dataflow es necesario hacer que explícitamente se espere por un mensaje de respuesta al enviar una petición a través de un evento.

Para lograr integridad basta con realizar las prácticas que se hablaron previamente:

- Representando cada operación de escritura como un mensaje atómico (evento). Este enfoque cuadra muy bien con Event Sourcing.

- Derivando otros estados de dichos eventos usando funciones que escuchan los eventos, similares a los triggers o stored procedures.

- Generando una request desde el cliente generando un Id y pasandola por todo el flujo de mensajes habilitando idempotencia y eliminando duplicados

- Los mensajes deben ser inmutables permitiendo la reconstrucción del estado derivado.

#### Limites de correctitud

Cosas como crear valores únicos requieren consenso o implementaciones relacionadas con eventos enviandose a un solo servidor que contiene las particiones. Esta limitación no se puede eliminar si se quiere lograr la creación de valores únicos.

Sin embargo hay aplicaciones que funcionan con una noción de unicidad más débil, por ejemplo:

- Si 2 personas reservar una cosa al mismo tiempo o hacer una compra al mismo tiempo puedes mandar un mensaje de disculpa e invitar a que seleccione otra opción, esto se llama transacción de compensación

- Un cliente puede pedir una orden de más artículos de los que quedan en stock, puedes crear un sistema para pedir disculpas y ofrecer descuentos.

- Muchos negocios como las aerolíneas extienden su numero de plazas con las esperanza de que haya vuelos cancelados, así mismo los hoteles con la esperanza de que alguien cancele la reserva. En ese caso el constraint de 1 persona por asiento se incumple por razones de negocio.

#### Evadiendo la coordinación en sistemas de datos

Ya sabemos que en sistemas Dataflow ocurre que:

1. Pueden mantener garantías de integridad en los datos derivados sin necesidad de Atomic commit, linearización ni coordinación síncrona entre particiones.

2. Si bien las restricciones de unicidad estrictas requieren puntualidad y coordinación, muchas aplicaciones funcionan bien con restricciones menos estrictas que pueden infringirse temporalmente y corregirse posteriormente, siempre que se preserve la integridad en todo momento.

## Confía pero verifica

### No confiar ciegamente

Los errores en los sistemas siempre están presentes, hasta ahora hemos visto la integridad pero hemos dado por sentado que no hay bugs y que el hardware siempre funciona, esto no siempre es así.

En la realidad, las fallas son probabilísticas. Eventos extremadamente raros, como la corrupción silenciosa de datos en disco o flips de bits aleatorios en la memoria (debido a radiación o efectos como rowhammer), ocurren inevitablemente cuando se opera a gran escala.

No se puede ni confiar en las bases de datos porque incluso el software más testeado en producción tiene bugs como MySQL y PostgreSQL, las transacciones fallas y los programas crashean.

### Diseñar para la auditoría

La auditoría es el proceso de comprobar activamente la integridad de los datos para detectar corrupción. El autor sugiere que deberíamos movernos hacia una cultura de verificación continua ya que es una forma de mejorar la confianza en el sistema.

Los sistemas basados en eventos e inmutabilidad (como el event sourcing) son inherentemente más fáciles de auditar que los sistemas de actualización en sitio. Al tener un log de eventos inmutables, la procedencia de la información es clara y se puede reconstruir el estado actual para verificar si ha habido corrupción.

Si se sospecha de un error, se pueden volver a ejecutar las funciones deterministas sobre el log de eventos para comprobar si el estado derivado coincide con el resultado original.

La verificación de integridad es más efectiva cuando se hace de forma extremo a extremo. Si puedes verificar que toda una canalización de datos derivados es correcta desde el origen hasta el destino, estás validando implícitamente la integridad de todos los componentes intermedios (discos, redes, servicios y algoritmos).

 Las Merkle Trees y la transparencia de certificados son ejemplos de cómo se puede usar la criptografía para probar la integridad de un sistema de forma eficiente sin depender de la confianza ciega en una autoridad central.