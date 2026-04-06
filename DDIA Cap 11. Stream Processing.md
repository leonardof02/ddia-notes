## Transmitiendo Streams de datos

El procesamiento de streams consiste en procesar cada evento a medida que sucede, en lugar de esperar a procesar un conjunto de datos acumulados al final del día como hace batch processing ya que a diferencia de este no se conoce la cantidad de datos a procesar, sino que los datos que llegan no tienen límite finito (unbounded), nunca sabemos cual es el último dato que llega.

### Eventos

El evento es la unidad del procesamiento de streaming, la pieza que va llegando y que se desea procesar es considerada un evento. Este es un pequeño objeto inmutable que viene codificado en JSON, texto plano o binario ya que debe poder ser serializable para poder guardarse. 

Generalmente tienen un timestamp que indica cuando ocurrió y suelen agruparse en temas (topics) o flujos (streams) que están asociados con la razón de existencia del evento

### Publish / Suscribe

Para implementar Stream processing se utiliza el model publish suscribe donde un nodo es el encargado de crear y publicar eventos cuando van ocurriendo y el resto de nodos se suscribe a estas publicaciones y son quienes lo procesan.

### Messaging Systems

Los sistemas de mensajería son la solución a la hora de implementar este tipo de modelos ya que permite que los suscriptores se enteren de nuevos eventos, de lo contrario se tendría que depender de hacer polling a una base de datos por siempre para verificar si hay nuevos eventos lo que es más lento y costoso.

Existen 2 tipos de mensajería

#### Mensajería directa

Los productores y consumidores se comunican sin intermediarios. Una vez producido el evento se emite y el suscriptor lo lee al instante. Muchas veces esto se hace utilizando directamente protocolos de red para comunicación como UDP Multicast usando mucho en finanzas, librerías de mensajería como ZeroMQ que usa TCP, utilizando streams de gRPC o usando webhooks al ocurrir el evento.

> [!warning]
> Esto tiene un problema y es que si alguno de los nodos no está en línea los mensajes se pierden para siempre ya que nunca se emitió o nunca llegó

#### Usando Message Brokers

Este tipo de mensajería utiliza a un intermediario para manejar el flujo de los mensajes. Este message broker es una tecnología que actúa como un canal por donde pasan los eventos que se publican y donde los suscriptores pueden suscribirse y se encarga de que a cada uno le lleguen los mensajes correctamente.

A diferencia de la mensajería directa, estos sistemas gestionan mejor los clientes que entran y salen del sistema así como la entrega confiable de mensajes evitando que se pierdan si aún no han sido entregados.

##### Diferencias principales con las bases de datos tradicionales

1. Los brokers borran los mensajes automáticamente una vez que han sido entregados con éxito.

2. Manejan un conjunto de datos pequeño comparado con el tamaño para el cual están pensadas las bases de datos ya que los brokers borran los mensajes al procesarlos

3. No suelen soportar consultas arbitrarias, sino que notifican a los clientes cuando los datos cambian según patrones de suscripción.

4. A diferencia de las bases de datos donde se suele realizar una consulta (polling), los brokers notifican activamente a los clientes cuando hay nuevos datos disponibles.

##### Principales features

1. Comunicación Asíncrona: Cuando un productor envía un mensaje, normalmente solo espera a que el broker confirme que lo ha recibido y almacenado en un búfer, sin esperar a que los consumidores lo procesen.

2.  Pueden actuar como un búfer si el receptor está saturado o no disponible, mejorando la fiabilidad del sistema.

3. Tiene 2 patrones de consumo. Load Balancing en el que cada mensaje se entrega a uno de los consumidores para repartir el trabajo y Fan-out en el que  cada mensaje se entrega a todos los consumidores suscritos.

4. Confirmaciones (Acknowledgments): Los brokers usan confirmaciones para asegurar la entrega. Si un consumidor se desconecta o falla antes de confirmar el procesamiento, el broker reenvía el mensaje a otro consumidor o lo guarda hasta que sea procesado finalmente.

#### Usando Partitioned Logs

Este tipo de mensajería se utiliza como contraparte a la de los Message Brokers tradicionales para sistemas donde se necesita guardar durante un tiempo prolongado los eventos, se prioriza el orden y hay muchos consumidores interesados en los mismos datos. También cuando se espera que los datos sean persistentes para poder regresar en el tiempo y auditar.

Funciona como un híbrido entre las bases de datos y los brokers ya que se basa en el uso de un log, que es una secuencia de registros en disco a los que solo se pueden añadir datos (append-only).

Esto se llama partitioned log y tiene en cuenta 2 estrategias para el rendimiento y la escalabilidad:

1. Particionamiento: Para lograr un rendimiento superior al de un solo disco, el log se divide en particiones distribuidas en diferentes máquinas. Un tema (topic) se define como un grupo de particiones que contienen eventos del mismo tipo.

2. Offsets: Dentro de cada partición, el broker asigna a cada mensaje un número de secuencia monótonamente creciente llamado offset. Esto garantiza un orden total de los mensajes dentro de una partición, aunque no existe una garantía de orden entre diferentes particiones.

##### Principales features

1. Asignación de particiones: El broker asigna particiones enteras a los nodos de un grupo de consumidores. Cada cliente consume todos los mensajes de sus particiones asignadas de forma secuencial.

2. Seguimiento del progreso: El uso de offsets simplifica saber qué mensajes se han procesado. Si un consumidor falla y se reinicia, simplemente consulta su último offset registrado para saber desde dónde continuar la lectura.

3. Reordenamiento y bloqueos: A diferencia de los brokers tradicionales, si un mensaje es lento de procesar, detiene el progreso de todos los mensajes posteriores en esa misma partición, un efecto conocido como head-of-line blocking.

4. Lectura no destructiva: A diferencia de los sistemas de message broker tradicionales donde los mensajes se borran tras ser confirmados, en un log particionado la lectura es una operación de solo lectura que no modifica el log.

5. Replay: Esto permite que un consumidor pueda "volver atrás" en el tiempo, manipulando su offset para volver a procesar datos históricos si es necesario.

6. Gestión de espacio: El log se divide en segmentos; periódicamente, los segmentos viejos se borran o se archivan para liberar espacio en disco. El log actúa esencialmente como un búfer circular de gran tamaño almacenado en disco.

## Bases de datos y streams

El objetivo principal de leer la sección "Databases and Streams" es comprender la conexión profunda y fundamental que existe entre las bases de datos y los flujos de eventos, planteando que no son categorías separadas, sino formas distintas de ver los mismos datos.

Por lo que usarlos en conjunto ayudan a implementar varios de los problemas que aparecen en los sistemas distribuídos como por ejemplo:

### Problema de la sincronización entre sistemas

El problema de la sincronización entre sistemas surge porque las aplicaciones modernas suelen requerir una combinación de diferentes tecnologías (como bases de datos OLTP, cachés, índices de búsqueda y almacenes de datos para analítica) para satisfacer sus necesidades, y cada una de ellas mantiene su propia copia de los mismos datos.

Una estrategia común pero problemática es la escritura dual, donde la aplicación escribe explícitamente en cada sistema por separado como actualizar la base de datos y luego el índice de búsqueda y luego el caché. Esto presenta dos fallos graves:

1. Condiciones de carrera (Race Conditions): Si dos clientes intentan actualizar el mismo dato simultáneamente, los sistemas pueden procesar esas escrituras en un orden diferente. Por ejemplo, la base de datos podría ver primero la escritura A y luego la B, mientras que el índice de búsqueda ve primero la B y luego la A, dejando a los dos sistemas permanentemente inconsistentes.

2. Fallas parciales: Una de las escrituras puede tener éxito mientras la otra falla debido a una interrupción de red. Sin un protocolo de atomic commit costoso, los sistemas quedan fuera de sincronía sin una forma fácil de solucionarlo.

### Change Data Capture (CDC)

Change Data Capture es una de las implementaciones que utiliza Stream Processing en conjunto con base de datos para resolver el problema de mantener los datos sincronizados entre sistemas.

La CDC consiste en observar todos los cambios escritos en una base de datos (generalmente extrayéndolos del log de replicación como el binlog en MySQL o el write-ahead log en PostgreSQL) y enviarlos a otros sistemas via message broker para que estos puedas procesar los cambios.

Esto permite que la base de datos sea el líder y los demás sistemas (índices, cachés) sean sus seguidores, asegurando que los cambios se apliquen en el mismo orden.

Para evitar guardar toda la historia, se utiliza la compactación de logs, que retiene solo el valor más reciente de cada clave, permitiendo reconstruir el estado actual sin snapshots costosos.

Muchas veces cuando el log es muy grande se utilizan snapshots iniciales (copias del estado de la base de datos en un punto) sobre los cuales realizar la sincronización para evitar procesar grandes cantidades de datos. Esto acortaría el tamaño del log a procesar.

Diversos proyectos que implementan estas ideas, como Databus (LinkedIn), Wormhole (Facebook), Maxwell y Debezium (MySQL), y Bottled Water (PostgreSQL)

### Event Sourcing

Es otra técnica para mantener sistemas sincronizados, pero a diferencia de Change Data Capture esta utiliza un enfoque de almacenar el log eventos inmutables en una base de datos para su posterior distribución en mensajes.

Es muy utilizado en el mundo de Domain Driven Design.

Event Sourcing asume que el estado actual de los datos no se guarda en una base de datos mutable con datos que cambian sino que se guardan como una serie de eventos que han ocurrido y que no se pueden modificar que si se ejecutan en serie, el estado final del sistema queda representado.

Mientras que el CDC extrae cambios técnicos (ej. "se borró una fila"), el Event Sourcing registra la intención del usuario a nivel de aplicación (ej. "el estudiante canceló su inscripción").

Una vez que un comando (una petición que puede fallar) es validado y aceptado, se convierte en un evento, que es un hecho duradero e inmutable que no puede ser rechazado por los consumidores del log.

#### Ventajas del event Sourcing

1. Auditabilidad y diagnóstico: Al no borrar nunca los datos (solo añadir nuevos eventos), es mucho más fácil diagnosticar por qué sucedió algo o recuperar el sistema tras un error de software rebotando el historial.

2. CQRS: El Event Sourcing facilita la separación entre la forma en que se escriben los datos (log de eventos) y la forma en que se leen (vistas derivadas), permitiendo crear múltiples vistas optimizadas para diferentes consultas a partir de una única fuente de verdad.

3. Captura de información valiosa: Permite registrar no solo el resultado final, sino también el proceso como saber que un usuario añadió y luego quitó un artículo del carrito, lo cual es útil para analítica de comportamiento.

En Change Data Capture, la base de datos (ej. PostgreSQL) es el origen de la verdad; el log de eventos es simplemente un subproducto temporal para avisar a otros sistemas. En Event Sourcing, el log inmutable ES el origen de la verdad. Las bases de datos que leen ese log son sistemas derivados (vistas). Si la base de datos se corrompe, se borra y se vuelve a crear leyendo el log desde el principio.

#### Inmutabilidad

##### Ventajas

1. Auditabilidad: Mantener un registro inmutable permite diagnosticar errores y entender por qué sucedió algo en el sistema, incluso años después.

2. Human Fault Tolerance: Si un bug escribe datos incorrectos en una base de datos mutable, el daño es difícil de reparar; con un log inmutable, se puede corregir el código y reprocesar los eventos para reconstruir el estado correcto.

3. Captura de información valiosa: Un log inmutable guarda no solo el resultado final, sino también el proceso por el cual llegó a ese punto.

4. Beneficios en la concurrencia: El uso de un log inmutable simplifica ciertos aspectos de la concurrencia. Al diseñar eventos que describen acciones de forma autónoma, la actualización del estado requiere solo una escritura única (añadir al log), la cual es fácil de hacer atómica, eliminando la necesidad de bloqueos complejos (locks).

##### Desventajas

1. En cargas de trabajo con updates constantes sobre conjuntos de datos pequeños, el historial inmutable puede crecer excesivamente, requiriendo mecanismos eficientes de compactación y recolección de basura

2. Existen circunstancias administrativas o legales (como la privacidad de datos) donde es necesario borrar información de forma real y definitiva, lo que obliga a "reescribir la historia" en el log, algo técnicamente complejo en sistemas inmutables

## Procesando los streams

### Usos comunes del stream processing

Una vez que se sabe cómo difundir los flujos de datos y llegan a su destino, debemos preguntarnos qué hacer con ellos. Sus casos de uso más repetidos en la industria son los siguientes:

1. Detección de fraude: Para determinar si los patrones de uso de una tarjeta de crédito han cambiado inesperadamente y bloquearla si es necesario.

2. Sistemas de trading: Para examinar cambios de precios en mercados financieros y ejecutar transacciones según reglas predefinidas.

3. Monitorización de manufactura: Para identificar rápidamente problemas en máquinas de una fábrica.

4. Sistemas militares e inteligencia: Para rastrear actividades y generar alarmas ante posibles ataques.

A continuación se exponen distintas técnicas que se utilizan en sistemas de Stream Processing para resolver determinados problemas.

#### Complex Event Processing (CEP)

Similar a usar expresiones regulares para buscar patrones en cadenas de texto, el CEP permite especificar reglas para detectar patrones de eventos específicos en un flujo. Cuando se encuentra una coincidencia, se emite un "evento complejo". Esto se usa para reaccionar a un cierto tipo de eventos y poder detectarlo.

#### Stream Analytics

A diferencia del CEP, la analítica de flujos se orienta más a operaciones de agregaciones y métricas estadísticas sobre un gran volumen de eventos que van llegando. Se utiliza comúnmente para calcular promedios, tasas de eventos por intervalo de tiempo o comparaciones de estadísticas actuales con periodos anteriores para detectar tendencias. Estos sistemas suelen emplear ventanas temporales y, en ocasiones, algoritmos probabilísticos como los filtros de Bloom o HyperLogLog para optimizar el uso de memoria.

#### Stream Analytics

Consiste en utilizar un flujo de cambios en una base de datos para mantener actualizados sistemas derivados como cachés, índices de búsqueda o almacenes de datos. A diferencia de la analítica, este uso requiere considerar eventos a lo largo de un periodo de tiempo potencialmente infinito, a menudo apoyándose en la compactación de logs para retener solo el estado más reciente de cada clave.

#### Búsqueda en flujos 

Algunos sistemas requieren buscar eventos individuales basándose en criterios complejos, como consultas de búsqueda de texto completo. En este modelo, las consultas se almacenan y los eventos pasan por ellas para encontrar coincidencias en tiempo real. Un ejemplo común son los servicios de alertas de noticias o las notificaciones en portales inmobiliarios cuando aparece una propiedad que cumple con los requisitos del usuario.

#### Message Passing y RPC

Se puede utilizar para ejecutar consultas complejas que combinan datos de varias particiones, como calcular cuántas personas han visto una URL en una red social o evaluar el riesgo de fraude cruzando datos de reputación de IP, direcciones de envío y correos electrónicos. En estos casos, el procesador de flujos actúa como una infraestructura para el enrutamiento y la unión (join) de mensajes.

### Manejando el tiempo

Uno de los principales desafíos del Stream Processing es medir el tiempo de procesamiento de los streams ya que pueden haber muchas confusiones.

#### Tiempo del Evento vs. Tiempo de Procesamiento

1. El tiempo del evento es el momento exacto en el que ocurrió la acción (por ejemplo, el usuario hizo clic en un anuncio), según el reloj del dispositivo de origen.

2. Es el momento en que el evento llega a la máquina que lo procesa.

> [!warning]
> Debido a fallos en la red, congestión, reinicios o reprocesamiento de datos históricos, un evento puede ser procesado mucho después de haber ocurrido. Si se miden métricas basadas en el tiempo de procesamiento, los datos pueden verse distorsionados por picos artificiales que no reflejan la realidad de los eventos

#### Cuando se considera lista una ventana de tiempo

Cuando se procesan eventos un gran problema es decidir cuándo cerrar una ventana de tiempo (por ejemplo, "ventas por minuto"). Nunca se puede estar seguro de que han llegado todos los eventos de un minuto específico, ya que algunos pueden estar retrasados (estos se llaman stragglers o eventos rezagados).

Para manejarlos, existen dos opciones: ignorar los eventos que lleguen tarde o publicar una corrección de los resultados anteriores.

##### Watermarks

Algunos sistemas usan marcas de agua (watermarks), que son mensajes especiales que indican que no llegarán más eventos con una marca de tiempo anterior a cierto punto.

Las watermarks son el mecanismo oficial para declarar el fin de una ventana de tiempo en sistemas asíncronos. Si el sistema emite una marca de agua con la etiqueta `10:05`, le está diciendo a la ventana de las `10:00-10:05` "Ya he esperado suficiente por los eventos rezagados (stragglers) debido al retraso de la red. Cierra la ventana, calcula el resultado final y emítelo. Cualquier evento de las 10:04 que llegue después de esta marca, será descartado o enviado a una cola de errores"

#### Problema de los relojes

Para medir el tiempo no se puede confiar ciegamente en el reloj del dispositivo de un usuario (como un teléfono móvil), ya que puede estar mal configurado.

Para ajustar esto, una técnica consiste en registrar tres marcas de tiempo:

1. Cuándo ocurrió el evento (reloj del dispositivo).
2. Cuándo se envió al servidor (reloj del dispositivo).
3. Cuándo se recibió en el servidor (reloj del servidor). Calculando la diferencia entre los últimos dos, se puede estimar el desfase del reloj del dispositivo y ajustar el tiempo real del evento.

#### Tipos de ventanas de tiempo

Las ventanas de tiempo se utilizan para agrupar eventos en intervalos específicos con el fin de realizar agregaciones, como contar eventos o calcular promedios.

##### Tumbling window

Tienen una longitud fija y cada evento pertenece a exactamente una ventana. Por ejemplo, si se define una ventana de un minuto, todos los eventos con marcas de tiempo entre las 10:03:00 y las 10:03:59 se agrupan en una ventana, los del siguiente minuto en otra, y así sucesivamente.

##### Hopping window

También tienen una longitud fija, pero permiten que las ventanas se solapen para suavizar las métricas. Un ejemplo sería una ventana de cinco minutos que "salta" cada minuto; en este caso, la primera ventana cubriría de las 10:03:00 a las 10:07:59, la segunda de las 10:04:00 a las 10:08:59, etc.

##### Sliding window

Contiene todos los eventos que ocurren dentro de un intervalo específico entre sí. Se implementan manteniendo un búfer de eventos ordenados por tiempo y eliminando los registros antiguos cuando expiran del intervalo de la ventana.

##### Session window

A diferencia de las anteriores, no tienen una duración fija. Se definen agrupando todos los eventos de un mismo usuario que ocurren cerca en el tiempo; la ventana finaliza cuando el usuario ha estado inactivo durante un periodo determinado, como 30 minutos.

### Stream Joins

Hacer joins sobre los eventos es bastante complejo ya que no se sabe cuantos hay ni cual es el final a diferencia de batch processing, pero no es imposible, aquí hay varias técnicas.

#### Stream-Stream Join (window join)

También conocida como unión de ventana, ocurre cuando se intentan combinar dos flujos de eventos distintos que están relacionados por una clave común dentro de un intervalo de tiempo específico.

Ejemplo: Unir eventos de "búsqueda" con eventos de "clic" mediante un ID de sesión para calcular la efectividad de los resultados.

Mecanismo: El procesador debe mantener un estado (un búfer) con los eventos ocurridos en una ventana de tiempo (por ejemplo, una hora). Si llega un clic, se busca su búsqueda correspondiente; si una búsqueda expira sin su clic, se puede emitir un evento indicando que no hubo interacción.

#### Table-Table Join (materialized view maintenance)

Se utiliza principalmente para el mantenimiento de vistas materializadas. En este caso, ambos flujos de entrada son en realidad logs de cambios de bases de datos. En el caso de twitter para aumentar el rendimiento el feed de los usuarios no es una query que se hace a la db cada vez que el usuario recarga el feed sino más bien un caché que es una vista materializada entre followers y twits.

Ese procesamiento de que cada vez que se actualiza un tuit (borrar, actualizar, crear), se deben actualizar los feeds de los usuarios si estos son followers es un join de 2 tipos de eventos el de tuit y el de follow o unfollow.

#### Stream-Table Join (Stream Enrichment)

Ocurre cuando un flujo de eventos rápidos (el stream) necesita cruzarse con datos estáticos o de lentos cambios (la tabla) para añadir contexto.

Por ejemplo tienes un flujo de eventos de compras que solo contiene el `user_id` y el `monto`. Necesitas cruzarlo con la base de datos de `usuarios` (la tabla) para saber el correo y la edad del usuario y enviar esa información enriquecida a un modelo de Machine Learning.

El desafío: Hacer una consulta de red a la base de datos por cada evento del stream destrozaría el rendimiento.

La solución: El procesador de flujos carga una copia local (o una vista materializada actualizada vía Change Data Capture) de la tabla de usuarios en su propia memoria o disco local. Así, hace el join de forma instantánea sin depender de la red.

#### Desafío de la dependencia temporal

Existe un problema con el tiempo a la hora de usar los joins. Imagina que tienes dos hilos de pedidos (streams):

1. Stream A (El Cliente): Pide una hamburguesa "Sin Cebolla" a las 12:00.
2. Stream B (El Cocinero): Cambia el menú a las 12:01 y ahora todas las hamburguesas llevan "Cebolla Caramelizada" por defecto.

Si el sistema es lento y procesa el pedido del cliente a las 12:02, tiene un dilema: ¿Le pone la cebolla nueva o respeta lo que había cuando el cliente pidió?

En los logs particionados, como los datos vienen por "tuberías" distintas, el sistema puede confundirse si no tiene una regla clara de tiempo. A esto se le llama No-determinismo: si repites la película, a veces sale con cebolla y otras no.

##### Uso de versiones

Para que el inventario del restaurante esté bien, el resultado total cambia de dos formas:

Si cambia el pedido: Se cruza con el menú actual.
Si cambia el menú: Se tiene que aplicar a los pedidos que están entrando.

Es decir, el "Join" es como una reacción química constante: en cuanto algo cambia en un lado, golpea al otro inmediatamente.

Para que no haya errores (como cobrar un impuesto que no era o poner un ingrediente equivocado), los sistemas usan Versiones.

Imagina que en lugar de borrar el "Menú Viejo" y poner el "Menú Nuevo", el restaurante guarda una carpeta con:

- Menú V1: (10:00 a 12:00) - Hamburguesa normal.
- Menú V2: (12:01 en adelante) - Hamburguesa con cebolla.

Cuando el cliente hace su pedido, el ticket no dice solo "Hamburguesa", dice: "Hamburguesa usando el Menú V1".

### Tolerancia a Fallos

En el procesamiento de flujos la tolerancia a fallos es fundamental porque, a diferencia del procesamiento por lotes (donde una tarea fallida simplemente se reinicia desde el principio), los flujos son infinitos y no es viable reiniciarlos desde el "comienzo de los tiempos" tras un fallo

#### Enfoque de Exactly-Once

El objetivo principal es lograr que el efecto final del procesamiento sea el mismo que si cada evento se hubiera procesado exactamente una vez, incluso si hubo fallos y reintentos internamente. El autor aclara que un término más preciso sería "efectivamente una vez", ya que en realidad los eventos pueden procesarse varias veces, pero sus efectos visibles se gestionan para que no se dupliquen.

Esto garantiza consistencia por si ocurre un fallo en el procesamiento.

#### Estrategias de recuperación

##### Microbatching

El flujo se divide en bloques pequeños que se tratan como lotes minúsculos. Si un lote falla, se reintenta por completo. Este enfoque proporciona una ventana implícita igual al tamaño del lote. 

##### Checkpointing

Se generan periódicamente copias de seguridad del estado del procesador en un almacenamiento duradero. Si un operador falla, puede reiniciarse desde su último checkpoint y descartar cualquier salida generada entre el checkpoint y el fallo.


### Idempotencia

Lograr que el procesamiento sea "exactly-once" es más difícil cuando el sistema escribe en servicios externos (como enviar un email o escribir en una base de datos externa), ya que el marco de trabajo no siempre puede "deshacer" estas acciones tras un fallo. Las soluciones propuestas son:

Diseñar las operaciones para que ejecutarlas varias veces tenga el mismo efecto que ejecutarlas solo una vez (por ejemplo, usando identificadores de operación únicos para descartar duplicados en la base de datos de salida) o de lo contrario hacer que una operación que no es idempotente como aumentar un contador se convierta en idempotente como `setCounter(counter + 1)`.

##### Atomic Committed Revisited

Es básicamente hacer que a la hora de procesar un stream que desencadene varias opciones, como puede ser:

Se envía un mensaje al siguiente paso (Logística).
Se actualiza una base de datos (Inventario).
Se envía un email al cliente.
Se marca el mensaje original como "leído" (mover el offset).

O pasan las 4 cosas, o no pasa ninguna. Si el sistema se apaga justo después de enviar el email pero antes de actualizar el inventario, tenemos un problema de sincronización.

Esto lo resuelven varias tecnologías como Google Cloud Dataflow o Apache Kafka que hacen que este tipo de operaciones se haga de forma interna.

###  Reconstrucción del Estado

Si un procesador de flujos mantiene un estado (como el contenido de una ventana o una tabla de agregación), este debe ser recuperable tras una caída. Las estrategias incluyen:

1. Mantener el estado en una base de datos remota y replicada (lo cual puede ser lento).

2. Mantener el estado localmente y replicarlo periódicamente, por ejemplo, enviando los cambios de estado a un log dedicado (como un tópico de Kafka compactado) para que el nuevo nodo pueda reconstruir el estado rápidamente al reiniciar.