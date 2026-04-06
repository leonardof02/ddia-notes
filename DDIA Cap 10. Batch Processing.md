El Batch Processing es el arte de realizar procesamientos masivos sobre datos base con el objetivo de hacer análisis de datos, machine learning, etc. Está diseñado para funcionar en un entorno offline y para que se ejecute mediante tareas programadas.

## Sistemas de procesamiento

Toda aplicación confiable, mantenible y escalable contiene al menos uno de este tipo de sistemas:

1. Servicios (sistemas online): El sistema espera una solicitud de un cliente (usualmente un humano) y responde lo más rápido posible; la métrica principal es el tiempo de respuesta, estos servicios son principalmente APIs o Servicios que sirven aplicaciones web.

2. Sistemas de procesamiento por lotes: Toman una gran cantidad de datos de entrada, ejecutan un "trabajo" para procesarlos y producen datos de salida; se miden principalmente por su rendimiento.

3. Sistemas de procesamiento de flujos (near-real-time): Se sitúan entre los dos anteriores, procesando eventos que van llegando poco después de que ocurren y produciendo una salida, ejemplo de esto está Kafka y los Message Queue.

## Herramienta de UNIX

Las herramientas de UNIX son un buen punto de partida y una excelente tecnología para hacer batch processing. Una de sus principales ventajas es su filosofía de como se procesan los datos en el sistema operativo.

### Filosofía de UNIX

UNIX tiene una filosofía que lo coloca como una de las mejores formas de hacer procesamiento por lotes, entre ellas están las siguientes:

1. Cada programa debe resolver un problema específico de forma excelente, por eso tenemos herramientas separadas como `cat, awk, find, sort`. Cada programa en UNIX es una unidad pequeña especializada

2. El uso de una interfaz común. En UNIX todo es un archivo, que es una secuencia de bytes delimitado por caracteres especiales como el `EOF` o el `\n`. Todo es un archivo, desde los propios archivos hasta los dispositivos, la raíz y las particiones. Permite que cualquier programa se conecte con otro, mediante tuberías o sockets, independientemente de quién lo escribió.

3. Separación de lógica y cableado: El uso de la entrada estándar (`stdin`) y la salida estándar `stdout` permite al usuario decidir de dónde vienen los datos y a dónde van, sin que el programa tenga que gestionar rutas de archivos específicas. Esto se logra con los operadores de redireccionamiento.

4. Inmutabilidad: Los comandos que intentan modificar las entradas se tratan como inmutables, quiere decir que los nuevos datos no cambian los anteriores

5. Control de flujo y debugging: Un flujo de ejecución de comandos mediante tuberías se puede detener en un punto y pasar el resultado hasta ese punto a herramientas como `less` para verificar que los datos que llegan son los que se quieren. Es posible también escribir la salida de una etapa en un archivo intermedio para reiniciar el proceso desde ahí si es necesario, sin tener que volver a ejecutar todo el flujo 

> [!warning]
> Las herramientas de UNIX tienen una limitante y es que están diseñadas para ejecutarse en una máquina haciéndolo imposible para usar en sistemas distribuidos, para eso está Hadoop y MapReduce.

## MapReduce y Filesystems Distribuidos

MapReduce es un sistema que sirve para hacer procesamiento de datos por lotes, usando la misma filosofía de UNIX pero con la ventaja de que se puede ejecutar de forma distribuída. Popularizado por Google.

A diferencia de UNIX este opera sobre un conjunto de datos de entrada de tamaño fijo y conocido (datos acotados) y produce una salida de datos derivados. Esto lo hace mediante los jobs que se encuentran en un sistema de archivos distribuido como HDFS.

### Flujo de ejecución de trabajos de MapReduce 

#### Inicialización y Localidad de Datos

1. Particionado: El framework divide los archivos de entrada en bloques (particiones). Cada bloque es procesado por una tarea de mapeo (map task) independiente.

2. Planificación: El programador (scheduler) intenta asignar las tareas de mapeo a las máquinas que tienen una réplica de los datos de entrada en su disco local. Este principio se conoce como poner el cómputo cerca de los datos, lo que ahorra ancho de banda de red

3. Distribución de código: Antes de empezar, el framework copia el código de la aplicación (por ejemplo, archivos JAR) a las máquinas asignadas

#### Map

1. Procesamiento: El mapper lee los registros de su partición uno a uno y extrae pares clave-valor

2. Escritura local: La salida del mapper no se escribe en HDFS, sino en el disco local del nodo donde se ejecuta la tarea

3. Se ordena por clave y se divide en particiones, una por cada tarea de reducción (reduce task)

#### Shuffle (Mezcla) y Ordenamiento

1. Transferencia: Cuando un mapper termina, el sistema notifica a los reducers. Cada reducer se conecta a todos los mappers para descargar la partición de datos que le corresponde según el hash de la clave.

2. Mezcla y Unión: El reducer recibe múltiples archivos de diferentes mappers. El framework los fusiona (merges) preservando el orden, de modo que todos los registros con la misma clave queden adyacentes antes de ser procesados.

#### Reduce

1. Lógica de usuario: Se llama a la función reducer con una clave y un iterador sobre todos los valores asociados a ella.

2. Salida final: Los resultados generados se escriben como archivos en el sistema de archivos distribuido (HDFS), normalmente con réplicas para asegurar la durabilidad.

#### Tolerancia a Fallos

1. Reintentos automáticos: Si una tarea (map o reduce) falla, el framework la reprograma automáticamente en otro nodo

2. Inmutabilidad: Este sistema es seguro porque las entradas son inmutables y el framework descarta la salida de cualquier tarea fallida. Esto garantiza que el resultado final sea el mismo que si no hubiera ocurrido ningún error (semántica exactamente una vez).

#### Infierno de los JOINs distribuídos

En bases de datos tradicionales hacer un JOIN es sencillo, pero en sistemas distribuidos es un desafío gigantesco porque los datos están esparcidos. Existen dos enfoques principales.

##### Sort-Merge Joins (Reduce-Side Join)

Es el método estándar. Los Mappers extraen la clave de unión de ambas tablas, la fase de Shuffle las agrupa y las ordena. Cuando llegan al Reducer, todos los registros con la misma clave están juntos y se fusionan fácilmente.

##### Broadcast Hash Joins (Map-Side Join)

Se usa para unir una tabla gigante con una muy pequeña (como analíticas con usuarios). La tabla pequeña se copia (broadcast) en la memoria RAM de todos los nodos. El Mapper hace el JOIN en memoria mientras lee la tabla grande, saltándose por completo la costosa fase de Shuffle y Reduce.

### Localidad de los datos y rendimiento

El software de MapReduce está diseñado para ejecutarse en varias máquinas donde estas contienen los datos de la aplicación que se quieren procesar, esto a menudo crea cuellos de botella en el rendimiento y es por ello que los jobs se tienden a ejecutar en un horario de bajo tráfico.

El sistema distribuido de MapReduce es el que se usa para guardar pasos intermedios y salidas. Este está distribuido entre todos los nodos por lo que ocupa espacio del disco de cada uno.

Los trabajos de MapReduce suelen correr con baja prioridad. Si un servicio de producción (como el motor de búsqueda) necesita más CPU, las tareas de MapReduce se detienen o se matan inmediatamente.

### Apache Hadoop

Para implementar MapReduce se utiliza Apache Hadoop, que es un software que implementa un sistema distribuido y un modelo para ejecutar MapReduce usando varios lenguajes donde el estándar es Java.

El gran éxito de Hadoop frente a los Data Warehouses tradicionales (MPP como Teradata) fue su enfoque con los esquemas:

- Schema-on-write (Tradicional): Obliga a limpiar y modelar estrictamente los datos antes de guardarlos.

- Schema-on-read (Hadoop): Permite volcar terabytes de datos crudos (logs, JSON, texto) en el sistema de archivos (HDFS) sin esquema definido. El esquema se impone y se interpreta solo cuando un job de MapReduce decide leer los datos. Esto brinda una agilidad enorme para almacenar datos sin saber de antemano para qué se usarán.



### Limitaciones y Declive de MapReduce

Hoy en Día MapReduce está de capa caída debido a su problema con la materialización del estado intermedio. Si se quieren encadenar varios trabajos, el estado intermedio entre la salida del primero y la entrada del segundo debe guardarse en el sistema de archivos distribuídos, en Hadoop este está replicado en factor 3, quiere decir que si vas a guardar 1GB realmente ocupa 3GB.

Esto hace que herramientas más modernas como los dataflow Engines (Apache Spark, Flink y Tez) estén remplazando masivamente a MapReduce gracias a su modelo de ejecución de grafo acíclico dirigido.

La gran diferencia es cómo manejan ese estado intermedio:

1. En lugar de ejecutar tareas aisladas que mueren y escriben en HDFS, un motor como Spark evalúa todo el flujo de trabajo de antemano.

2. Mantiene el estado intermedio en la memoria RAM y hace pipelining (pasa el resultado de una función directamente a la siguiente en el mismo nodo).

3. Solo escribe en el disco duro si la memoria RAM se llena o al finalizar el trabajo por completo, haciendo que el procesamiento sea órdenes de magnitud más rápido que el MapReduce clásico.