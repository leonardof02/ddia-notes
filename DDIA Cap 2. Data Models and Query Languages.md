El autor profundiza en cómo la representación de la información es el factor más determinante en el desarrollo de software, ya que afecta no solo cómo se escribe el código, sino también cómo pensamos sobre el problema que estamos resolviendo.

El autor sostiene que no existe un modelo único ideal, sino que la elección depende de la naturaleza de los datos de la aplicación.

Este capítulo trata sobre la tecnología que usamos para representar los datos de nuestra app, las bases de datos, los modelos y los lenguajes de consulta usados sobre esos modelos para analizar los datos.

## Modelos de datos

### Modelo relacional

Organiza la información en relaciones (llamadas tablas), donde cada relación es una colección desordenada de tuplas (filas). Durante décadas, ha sido el modelo dominante para el procesamiento de datos empresariales, como transacciones bancarias, reservas de vuelos y gestión de inventarios, extendiéndose luego a casi cualquier aplicación en la web.

> [!info]
> Antes del modelo relacional existía el Modelo de Red (`CODASYL`). En él, para moverte por los datos tenías que seguir punteros manuales (como navegar por un grafo manualmente). El modelo relacional triunfó frente a este porque el Optimizador de consultas permitía al desarrollador olvidarse de cómo navegar por los datos. Fue una liberación cognitiva.

#### Características
##### SQL

El modelo relacional utiliza SQL, un lenguaje declarativo donde el programador solo especifica qué datos desea y no cómo obtenerlos. El modelo declarativo es muy fácil de optimizar lo que hace el motor por detrás ya que solamente pides que datos quieres no como se obtienen permitiendo implementar por separado los detalles.

Si usas lenguajes de programación imperativo para filtrar datos, estás atado a una implementación específica y es mucho más difícil de optimizar automáticamente.

##### Optimizador de consultas

Una de las grandes innovaciones es que el sistema cuenta con un optimizador que decide automáticamente qué índices usar y en qué orden ejecutar las partes de la consulta para ser más eficiente. Esto oculta los detalles de implementación del motor de la base de datos al desarrollador.

> [!warning]
> En [[Clean Architecture]] debido al persistence ignorance, se suelen hacer los JOINS manualmente, esto desemboca en una pérdida de rendimiento ya que no se está ejecutando el optimizador de consultas de la base de datos, hay que tener esto en cuenta para escalar sistemas

##### Normalización

El principio clave es eliminar la duplicación almacenando la información que tiene significado para los humanos en un solo lugar y refiriéndose a ella mediante identificadores (IDs) que no tienen significado fuera de la base de datos.

#### Ventajas

- Este modelo es especialmente fuerte en el manejo de relaciones muchos a uno y muchos a muchos mediante el uso de claves foráneas y la operación de unión (join) en el momento de la consulta. Es bueno usarlo si el sistema se trata de varias entidades interrelacionadas.

- Esquema en la escritura (Schema-on-write): En una base de datos relacional, el esquema es explícito y el motor garantiza que todos los datos escritos cumplan con esa estructura. Esto es similar a la comprobación de tipos estática en los lenguajes de programación

- Para adaptarse a las nuevas necesidades, los sistemas relacionales han incorporado soporte para guardar datos estructurados como XML y JSON, permitiendo modelos más flexibles similares a los de las bases de datos de documentos.

#### Desventajas

- Lento para cambiar la estructura: Los cambios de esquema (como añadir una columna) han tenido fama de ser lentos y requerir tiempo de inactividad, aunque la mayoría de los sistemas modernos permiten realizar estas operaciones en milisegundos.

- Impedance Mismatch: Existe una desconexión técnica entre los objetos en el código de la aplicación (programación orientada a objetos) y el modelo de tablas, filas y columnas de la base de datos, lo que a menudo requiere capas de traducción complejas como los ORM.

### Modelo documental

Consiste en guardar cada entidad en un documento en formato JSON, XML, BSON o cualquier otro con una jerarquía en forma de árbol.

#### Ventajas

- El modelo de documentos (usualmente representado en formato JSON) reduce el desajuste de impedancia al permitir que los datos se almacenen en estructuras que guardan una mayor similitud con las que utilizan los desarrolladores en su código.

- Es especialmente bueno manejando datos en estructura de árbol (relaciones de uno a muchos), y que estos documentos (entidades no estén muy relacionados entre sí)

- Localidad de los datos: En una base de datos de documentos, toda la información relevante sobre una entidad está en un solo lugar, lo que permite recuperarla con una sola consulta a diferencia del modelo relacional que puede estar divida en tablas, siempre que se necesite acceder a gran parte del documento simultáneamente

- Flexibilidad en el esquema: El autor aclara que el término "sin esquema" (schemaless) es engañoso. En su lugar, propone el término esquema en la lectura (schema-on-read). Quiere decir que el esquema importa a la hora de leer los datos. Lo que lo hace flexible para contener datos de cualquier tipo y cualquier estructura.

### Desventajas

- Deficiencia en manejar relaciones de entidades altamente conectadas como muchos a uno y mucho a muchos. El modelo documental tiene debilidades significativas cuando los datos están altamente interconectados. Muchas bases de datos de documentos tienen un soporte débil o inexistente para las operaciones de unión (joins). Si la aplicación requiere relaciones de "muchos a muchos", el modelo documental se vuelve incómodo, obligando a emular las uniones en el código de la aplicación o a lidiar con datos desnormalizados.

- Si tienes un documento JSON gigante y solo quieres cambiar el nombre de una calle, la mayoría de las bases de datos de documentos tienen que reescribir el documento entero mientras que en el relacional solamente habría que actualizar la fila o columnas de direcciones.

>[!tip]
> Los modelos relacional y documentales están convergiendo y convirtiéndose en un híbrido desde que las tablas en los modelos relacionales soportan guardado de documentos JSON. Mientras que algunas bases de datos de documentos están incorporando capacidades de consulta similares a las relacionales (como los joins en RethinkDB)

### Modelos de Grafo

El autor presenta los modelos de grafos como la opción más natural cuando los datos están altamente interconectados y las relaciones de muchos a muchos son la norma.

Mientras que el modelo documental es ideal para estructuras jerárquicas simples, los grafos sobresalen cuando "cualquier cosa puede estar relacionada con todo".

La base de datos es un grafo. Un grafo consta de dos tipos de objetos:

- Vértices: También conocidos como nodos o entidades (ej. personas, páginas web, ciudades).

- Aristas: También llamadas relaciones o arcos, que conectan los vértices entre sí (ej. es amigo de, enlaza a, está ubicado en).

#### Modelo Property Graph

En este modelo, cada vértice tiene un identificador único y conjuntos de aristas entrantes y salientes. 

> Este modelo es usado por la base de datos `neo4j`

- Tanto los vértices como las aristas pueden tener propiedades que lo describen (pares clave-valor) y etiquetas que describen la naturaleza de la relación.

- Flexibilidad: Cualquier vértice puede conectarse con cualquier otro; no hay un esquema rígido que restrinja qué puede asociarse.

- Evolvability: Es muy fácil extender el grafo para añadir nuevas características a la aplicación sin romper las estructuras existentes.

- Consultas: Se utiliza el lenguaje Cypher, que es declarativo y utiliza una notación de flechas (como `(A)-[:REL]->(B))` para que los patrones de búsqueda sean fáciles de leer.


>[!tip]
> Los grafos también se pueden modelar en SQL utilizando Recursive Common Table Expressions, es bastante más difícil de hacer pero es totalmente posible

> [!success] Recomendación
> El Property Graph es más cómodo para aplicaciones de software donde los nodos tienen muchos atributos (como un perfil de usuario)

#### Modelo Triple-Stores (RDF)

Aunque también representa a un grafo, es un modelo diferente a Property Graph. Es el modelo que utilizan bases de datos como Datomic o Apache Jena.

En lugar de tener objetos complejos, todo se descompone en la forma más simple posible: Triples. Toda la información se almacena en sentencias de tres partes: (sujeto, predicado, objeto).

Ejemplo: (Jim, edad, 33), (Jim, le_gusta, pizza).

El objeto puede ser un valor (como el número 33) o puede ser otro sujeto, lo que crea el enlace del grafo.

El lenguaje estándar es SPARQL.

> [!success] Recomendación
> El Triple-Store es más potente para la integración de datos a gran escala provenientes de diferentes fuentes (como la Web Semántica), donde lo importante es que los identificadores sean universales (URIs).

#### Datalog

Datalog es un lenguaje mucho más antiguo que sirve de base para los lenguajes de grafos modernos. A diferencia de Cypher o SPARQL, Datalog define reglas que permiten al sistema derivar nueva información a partir de datos existentes, facilitando la creación de consultas complejas y recursivas dividiéndolas en pasos pequeños y reutilizables.