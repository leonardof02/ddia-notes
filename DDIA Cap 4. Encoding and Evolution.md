## Encoding / Serialization

Es el proceso por el cual un objeto que está guardado en memoria se convierte en una secuencia de bytes con el objetivo de guardarse en el disco o enviarse por la red. Debido a que está guardado en la memoria este objeto debe pasar por el formato de encoding para que pueda satisfactoriamente ser enviado por la red o guardado en disco de forma eficiente, segura y predecible.

### Compatibilidad y Evolvability

Es la característica que deben tener todos los datos que han sido serializados y las aplicaciones que usan esos datos para que estos se puedan adaptar al código nuevo y viejo.

#### Forward compatibility

Es cuando los datos serializados son nuevos pero el código es viejo (de una versión anterior) y hay nuevos datos que se incluyen en el archivo serializado. El código debe ser capaz de leer estos datos sin importar si contienen campos nuevos que el código no conoce.

Esto se logra ignorando los campos nuevos asumiendo que no existen y que los datos que ya existían no han cambiado, o sea que el archivo serializado ha crecido en propiedades, pero no ha cambiado su estructura mas allá de añadir nuevos campos.

#### Backward compatibility

Es cuando los datos serializados son de una versión anterior pero mi código está actualizado para leer datos más recientes, o sea trabajo normalmente con datos serializados con propiedades adicionales del archivo que me envían que es de una versión anterior.

Mi código debe ser capaz de reconocer todos esos datos viejos sin romperse. Para que no haya un error, los campos nuevos deben tener valores por defecto o ser marcados como opcionales. Así, el código nuevo simplemente rellena el espacio vacío con ese valor predeterminado al recibir el serializable y continúa la ejecución sin romperse.

### Lenguajes de encoding

#### Formatos específicos del lenguaje

Es el menos recomendado, algunos ejemplos son el objeto `java.io.Serializable`, la librería `picke` de Python, entre otros.

Su principales problemas son:
- La seguridad, deserializar datos de una fuente no confiable puede exponerte a ataques de inyección de código en los objetos serializado
- Estás cerrado al lenguaje de programación dueño de la librería.
- Son ineficientes en cuanto a rendimiento y uso de recursos

#### JSON, XML y Formatos Binarios de Texto

Para interconexión de datos entre organizaciones está bastante bien ya que es ligero y además legible para los humanos además bastante ligero a ser texto plano.

Su principales problemas son:

- El tamaño, al serializarse como texto y al tener clave valor, se están repitiendo datos redundantes y el tamaño del archivo crece poco a poco.
- Confusión  a la hora de indentificar tipos de datos al parsear, como por ejemplo no distinguir entre un string y un número o entre un entero, un float o un entero largo (un ejemplo es el problema con los IDs (números enteros) de Twitter que es un número de 64 bits y al convertir a JSON no puede manejar la precisión)

#### Derivados binarios de JSON (BSON, [[Serialización binaria de objetos con MessagePack + Serialization en C Sharp|Message Pack]], etc...)

Puede que sean un poco más eficientes y que ahora sí se puedan idenficar tipos de datos pero su principal problema es que incluye el string que identifica a las claves, haciendo que se repitan datos binarios innecesarios aumentando el espacio que ocupa el archivo.

#### Formatos binarios

##### Esquemas de formatos binarios

Una de las principales características de los datos binarios es que no podemos saber que campo tiene que valor ya que en vez de usar clave valor usamos tags y los datos están escrito enteramente en binario a diferencia de JSON.

El esquema es la opción preferida ya que funciona como documentación y como fuente de verdad.


>[!tip]
>El autor dice que los datos son más importantes que el código, es por eso que recomienda que el esquema de los archivos serializable sea la principal fuente de verdad para el servicio que se está implementado.

##### Protocol Buffers y Thrift

Ambos son formatos de serialización binarios creados por Google y Facebook en ese orden, utilizan un protocolo y herramientas de generación de código para implementar la serialización.

En lugar de guardar el nombre del campo (como `userName`), guardan un número de etiqueta (un tag como 1 en binario). Esto reduce drásticamente el tamaño del mensaje.

Al usar etiquetas se puede cambiar el nombre de un campo y mientras la etiqueta sea la misma seguirá funcionando.

Tiene tipado estricto, por lo que se puede aprovechar la utilidad de lenguajes tipados para serializar y deserializar.

##### Apache Avro

Este es uno de los formatos binarios de serialización más eficiente en espacio ya que este a diferencia de sus otros amigos no guarda tags ni nada solo guarda los tipos de datos uno seguido del otro y usa un esquema para poder descifrarlo.

Avro utiliza dos esquemas: el Writer's Schema el que se usó para serializar el archivo) y el Reader's Schema (el que tiene la aplicación que intenta leerlo). La biblioteca de Avro compara ambos esquemas y mapea los campos por nombre. Si el orden de los campos cambió, no importa, porque los empareja por nombre.

Cuando se leen los datos se debe usar el mismo esquema que lo serializó. 

Avro tiene la capacidad de generar esquemas de forma dinámica sin importar la estructura de los datos, esto lo hace ideal para usarlo con lenguajes con tipado dinámico y para volcar datos de bases de datos y para cargarlo y procesar millones de registros de forma eficiente.

También permite una evolución de esquemas mucho más flexible que Protobuf donde los números de las etiquetas son sagrados y no se pueden cambiar nunca.

## Modos de Dataflow

Con esto el autor se refiere a como fluyen (se intercambian) datos entre varios procesos distintos, vamos a ver cuál es el mejor approach para cada caso.

### Database Data Flow

Si 2 sistemas tienen que intercambiar datos, ambos se conectan a la misma base de datos y un escribe y el otro lee, es bastante sencillo. Para lograr esto es necesario que la compatibilidad forward y backward esté cubierta ya que usar la base de datos como flujo de datos es como enviar un mensaje a tu yo del futuro porque los datos pueden cambiar. Los datos duran más que el código.

Problemas:

- Pérdida de datos si se escribe en una tabla con código viejo con campos que no existen esto puede sobreescribir el dato y borrar los datos que ya existían 

###  Data Flow Through Services

Un servicio web es todo aquel que haga una funcionalidad de servidor y está encapsulado a través de una API. Eso puede ser un frontend hablando con un backend o un backend actuando como cliente de otro backend. Para esto los servicios REST y [[Areas/Software Engineering - Architecture - Seniority/gRPC Essentials |gRPC]] son ideales.

Cada uno utiliza su propio lenguaje de serialización.

| Característica | REST                            | gRPC (Protobuf)                           |
| -------------- | ------------------------------- | ----------------------------------------- |
| Formato        | Texto (JSON)                    | Binario                                   |
| Legibilidad    | Alta (puedes usar curl)         | Baja (necesitas herramientas)             |
| Rendimiento    | Medio (overhead de texto)       | Muy Alto (compacto)                       |
| Uso ideal      | APIs públicas / Integración web | Comunicación interna entre microservicios |

#### Peligros de RPC

Remote Procedural Call es una forma de llamar a una funcion remota abstrayendote de que estás en una red, de forma tal que parezca que la estás ejecutando en en el código local.

Realmente hacer una petición RPC está lejos de ser una llamada a una función remota por los siguientes problemas:

1. Imprevisibilidad: Una red puede perder paquetes o ser lenta; una función local siempre responde (o el proceso muere).

2. Timeouts: En RPC, si no recibes respuesta, no sabes si la petición falló, si el servidor está lento o si la respuesta se perdió en el camino.

3. Idempotencia: Debido a lo anterior, si reintentas una petición RPC, debes asegurarte de que no se ejecute dos veces (como no cobrar dos veces una factura).

#### Evolución en microservicios

La ventaja de los microservicios permite que siempre se puedan desplegar nuevos servicios desacoplados con funcionalidad, aún así no puedes actualizar todos los servicios a la vez.

Siempre hay que asumir que habrá servidores viejos y nuevos, y también clientes viejos y nuevos conviviendo al mismo tiempo. Por eso la Forward Compatibility y Backward Compatibility no es un "lujo", es un requisito para poder hacer despliegues Zero-downtime.

###  Message Passing Data Flow

Es un punto medio entre las bases de datos y usar comunicación entre servicios. Para lograrlo es necesario contar con un message broker como Kafka, RabbitMQ o ActiveMQ. Permite implementar el [[Patrón Observer]] pero en una red de servicios.

La comunicación vía mensajes es asíncrona, por lo que el emisor no sabe ni necesita saber si le van a responder.

Al igual que en las bases de datos, el flujo de mensajes requiere mucha atención a la compatibilidad. Si el consumidor se actualiza después que el productor, podrías tener código viejo intentando procesar mensajes nuevos. 

Esto se resuelve manejando los mensajes con *idempotencia*.

Ventajas
- Si el receptor está caído o sobrecargado, el broker guarda los mensajes.
- Un mismo mensaje puede ser enviado a muchos consumidores. (Fanout)
- El emisor no necesita esperar a que el receptor procese el mensaje.

#### Serialización y registro de los mensajes

A diferencia de los servicios web, los message brokers pueden usar como serializables cualquier lenguaje de serialización gracias a que soporta cualquier dato binario. Es problema del dev traducir y parsear el mensaje una vez recibido.

Como los mensajes son binarios y asíncronos, los equipos suelen usar un Schema Registry centralizado. El productor envía el ID del esquema en el mensaje, y el consumidor descarga el esquema correcto del registro para poder deserializar el binario.