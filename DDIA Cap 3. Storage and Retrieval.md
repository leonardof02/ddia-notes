## Estructuras de datos utilizadas en motores de almacenamiento

En esta sección el autor se encarga de darte un mínimo técnico sobre las estructuras de datos que utilizan por detrás los motores de almacenamiento de las bases de datos, para poder entender cómo funcionan las queries y el guardado de datos y así poder estimar qué tecnologías de base de datos usar para cada caso. La mayor parte de estas estructuras de datos se utilizan para crear índices.

### Hash Map Log Structured Databases

Es el sistemas más simple para bases de datos eficientes.

Para que una base de datos de este tipo guarde datos en el disco de forma eficiente se suele utilizar el modelo append-only (Log structured), esto es bueno ya que cada dato nuevo se añade, eliminando el coste de tener que reinsertar el valor en una posición intermedia.

Cada vez que un dato se añade, si este tiene la misma clave que otro previamente añadido, automáticamente vuelve al anterior obsoleto.

Cada vez que se elimina un dato, se crea un nuevo dato llamado **Tombstone**, indicando que el dato ya no existe.

#### Hash Map Index

Este modelo guarda un índice de todos los datos en el disco usando un diccionario clave valor, donde la clave es el id y el valor es un puntero en el disco a donde está ese dato (offset). Este índice se guarda enteramente en la memoria RAM por lo que requiere mucho espacio.

Un ejemplo de este modelo es la base de datos Bitcask.

> [!tip]
> Log Structured significa que la base de datos consiste en un grupo de logs (registros) que se guardan de forma secuencial

#### Segmentación

Con el objetivo de poder procesar de forma más eficiente los datos, cada log se guarda en un archivo que tiene un tamaño limite, una vez alcanza ese tamaño, ese archivo se queda inmutable y se crea un nuevo archivo para seguir escribiendo nuevos datos, esto se llama segmentación

#### Compactación

Es el proceso por el cual este tipo de bases de datos se somete para optimizar el espacio en disco, como los datos viejos pueden quedarse obsoletos debido a nuevos datos, el sistema crea nuevos segmentos con los datos actualizados:

1. Escaneo de segmentos: Toma uno o varios segmentos antiguos.
2. Descarte de duplicados: Recorre los registros y, para cada clave, solo conserva el valor más reciente (el último que se escribió).
3. Nuevo segmento limpio: Escribe esos valores únicos en un nuevo segmento consolidado.

#### Merging

Luego de realizar la compactación, para reducir la cantidad de segmentos, se toman varios segmentos pequeños y se mezclan, mientras se eliminan segmentos viejos y se actualiza el índice para que apunten a los nuevos archivos.

> [!important]
> Los procesos de compactación y merging se hacen en segundo plano así se puede seguir escribiendo en la base de datos sin interferir con la limpieza de datos

#### Ventajas y Desventajas

##### Ventajas

🟩 Escrituras muy rápidas ya que siempre se agregan al final del archivo

🟩 Lecturas de alto rendimiento ya que todo el índice se encuentra en la RAM

##### Desventajas

🟥 Todas las claves deben caber en la RAM por lo que requiere mucha memoria

🟥 Debido a que usa un hash map, las consultas de rango son ineficientes

🟥 Como los datos están desordenados, la compactación

#### Casos de uso
Situaciones donde hay un número limitado de claves únicas pero cada clave se actualiza con mucha frecuencia (por ejemplo, contadores de clics o perfiles de usuario que se consultan mucho), como en el motor Bitcask de Riak.

### LSM-Trees (Log-Structured Merge-Trees)

<div style="background-color:white; border-radius: 10px">
<img src="https://kflu.github.io/2018/02/09/2018-02-09-lsm-tree/lsm.png" />
</div>

Es un conjunto de componentes que implementan de forma más optimizada de el tipo de base de datos append-only o log structured manteniendo los datos ordenados para poder realizar más fácil la compactación y el merging.

#### Memtable

Para insertar datos usa el mismo principio que los log-structured pero esta vez antes de escribir el log en el disco duro se hace en la memoria escribiendo en una estructura de datos llamada **memtable** (que es un generalmente árbol rojo-negro o AVL con una capacidad máxima de memoria que puede aguantar).

Esto permite que al escribir un archivo siempre esté ordenado en una complejidad $O(logn)$.

> [!important]
> Antes de escribir directamente en la RAM existe en el disco una copia de seguridad por si se va la luz que se llama Write-Ahead Log sobre el cual después se puede reconstruir el memtable

#### SSTable

Cuando la MemTable se llena (por ejemplo, llega a 16 MB) se escribe en el disco duro en forma de SSTable, que es básicamente pares clave valor pero que está ordenado por clave, haciendo que sea mucho más fácil realizar el Merge (utilizando un algoritmo similar al merge sort) y la Compactación.

#### Sparse Index

Como los datos en una SSTable están ordenados alfabéticamente, no necesitamos guardar la posición de cada una de las claves en la RAM, en cambio se guardan las claves cada cierto numero de KBs, reduciendo así la cantidad de índices a guardar.

#### Bloom Filters

El gran problema de los LSM-Trees es que, si una clave no existe, el motor tendría que buscar en todos los archivos de la base de datos hasta confirmarlo. Para evitar esto, se usan los Bloom Filters que es una estructura de datos que vive en la memoria encargada de decir si existe o no una clave.

#### Ventajas y Desventajas

##### Ventajas

🟩 Alto rendimiento de escritura ya que las escrituras aleatorias se transforman en escrituras secuenciales, esta escritura secuencial es rápida porque se encuentra en posiciones adyacentes del disco.

🟩 Mejor compresión y eficiencia de espacio gracias al merging y compactation

🟩 Consultas de rango eficientes (datos entre un valor y otro)

##### Desventajas

🟥 El proceso de compactación en segundo plano puede consumir recursos del disco causando latencia inesperada en algunas ocasiones

🟥 Lentitud en lecturas: Buscar una clave puede requerir revisar la memtable y varios segmentos de SSTables en diferentes niveles antes de encontrar el valor o confirmar que no existe

🟥 A persar de que su escritura secuencial es muy rápida sufren de Write Amplification. Un mismo dato se escribe y se mueve varias veces durante los procesos de compactación y merging

#### Casos de uso

Aplicaciones con cargas de escritura intensiva donde el conjunto de datos es mucho mayor que la memoria disponible, como en Cassandra, HBase, LevelDB y RocksDB.

### B-Trees

En bases de datos basadas en B-Trees los datos se guardan en el disco en bloques de tamaño fijo llamadas páginas (generalmente de 4KB). El B-Tree no es más que la forma en la que se guardan estos archivos optimizada para que estén ordenados por ID.

El B-Tree mantiene bloques de páginas que tiene una cantidad llamada Branching Factor, cada bloque puede mantener cientos de páginas ordenadas por rango. Si un bloque se llena, se crea otro y la mitad de él pasa a ser del otro bloque, de esta forma el árbol va creciendo poco a poco manteniendo todos los datos ordenados.

En el arbol, las hojas contienen los datos reales, y los nodos no hoja contienen referencias a esos datos divididos por rango, mientras más a la raíz más separado y menos específico el rango.

#### Escritura

 La operación básica de escritura en un B-tree consiste en buscar la página correspondiente y sobrescribirla en el disco con los nuevos datos, manteniendo intactas las referencias a esa página

#####  WAL (Write Ahead Log)

Dado que algunas operaciones requieren sobrescribir varias páginas (como una división de nodos), lo cual es arriesgado si el sistema falla, se utiliza un WAL. Este es un archivo de logs apend-only donde se registran todas las modificaciones antes de aplicarlas a las páginas del árbol para poder recuperarlas tras un desastre.

#####  Índices secundarios

Existen varios tipos de índices en una base de datos de este tipo.

###### Clustered Index

La base de datos guarda las filas reales de datos directamente dentro del índice, normalmente el índice de la Clave Primaria. Es muy rápido porque encontrar la clave significa encontrar el dato.

###### Non-clustered/Secondary Index

El índice solo guarda un puntero (una referencia o dirección) hacia donde están los datos reales en el disco en un archivo llamado Heap file. Esto requiere un "salto" extra al disco para leer el dato, lo que ralentiza la consulta.

###### Covering Index

Es el "punto medio" ideal. Consiste en guardar algunas columnas adicionales de la tabla dentro del propio índice no agrupado. Esto permite que la base de datos responda a una consulta utilizando únicamente el índice, sin tener que ir a buscar a la tabla principal o al heap file. 


> [!example]
> Si tienes un índice por `email` que también incluye la columna `nombre`, y haces una consulta buscando el `nombre` de un usuario por su `email`, el motor devuelve el dato inmediatamente desde el índice.

Esto elimina el costo de los saltos de lectura al disco (disk seeks), haciendo que las lecturas sean muchísimo más rápidas.

#### Ventajas y desventajas

##### Ventajas

🟩 Alto rendimiento en las lecturas

🟩 Buen soporte para realizar transacciones debido a los bloqueos

🟩 Rendimiento estable, ya que no ocurren latencias inesperadas por la compactación y el merging

🟩 Los B-Trees son más fáciles de bloquear a nivel de página, lo que facilita implementar aislamiento de transacciones de forma robusta.

##### Desventajas

🟥 Lento en la escritura, debido a que tiene que escribir minimo 2 veces, una al WAL y otra al B-Tree el cual requiere un recorrido para insertar donde van los datos

🟥 Fragmentación debido al limitado tamaño de las páginas y que muchas veces los datos son más pequeños o más grandes

#### Casos de uso
- Sistemas transaccionales con alto nivel de aislamiento
- Sistemas donde las consultas deben ser muy rápidas y la escritura no importa tanto

## OLTP vs. OLAP

Estos dos son patrones de acceso a la base de datos, las bases de datos se dividen en estos 2 patrones de acceso.

### OLTP (Online Transaction Processing)

Usado principalmente por las aplicaciones orientadas al usuario final. Cada consulta suele tocar un pequeño número de registros. Y principalmente son pocos datos los que se manejan en una consulta (paginación). También requiere soporte para transacciones.

Normalmente para este caso se utilizan bases de datos relacionales, o NoSQL tradicional.

### OLAP (Online Analytic Processing)

Se orienta al análisis de datos. En lugar de buscar un registro específico, las consultas escanean millones de filas para calcular estadísticas agregadas (como sumas o promedios),. Es utilizado principalmente por analistas internos para el apoyo en la toma de decisiones empresariales (business intelligence).

Se utilizan bases de datos columnares ya que se requiere realizar muchas veces operaciones de Agregación (Sum, Avg) que implican millones de datos.

#### Data Warehouses

Es una base de datos separada que implementa para análisis de datos y evitar bloquear la base de datos principal, esta normalmente es una base de datos relacional que utiliza SQL pero que está organizada (desnormalizada) con el objetivo de analizar los datos y realizar consultas de análisis.

##### ETL

Como la base de datos principal está normalizada, para construir el Warehouse se utiliza el proceso ETL.

1. Extract (Extraer): Sacar los datos de las bases de datos originales.
2. Transform (Transformar): Limpiar los datos, quitar duplicados, convertir monedas y cambiar el formato para que sea fácil de entender.
3. Load (Cargar): Meter los datos transformados en el Data Warehouse.

##### Modelado dimensional

Es el tipo de modelado que utilizan los data warehouses, a diferencia de los modelos normalizados, este utiliza modelos dimensionales:

- Tablas de Hechos (Fact Tables): Son tablas gigantescas donde cada fila es un evento (una venta, un clic, un movimiento de sensor). Tienen muchas columnas numéricas.

- Tablas de Dimensiones (Dimension Tables): Son tablas que dan contexto a los hechos (¿Quién compró? ¿En qué tienda? ¿Qué producto?).

>[!tip]
>El modelo más común es el Star Schema (Esquema de Estrella), donde una tabla de hechos central se conecta a varias dimensiones. Se llama así porque, visualmente, las dimensiones rodean al hecho como las puntas de una estrella.

#### Columnar Databases

Se suele utilizan en Data Warehouses y su principal ventaja es que los procesos se realizan por columna, permitiendo una gran optimización en las consultas de agregación como Sum o Avg.

También permite una compresión eficiente ya que valores repetidos como ids repetidos o categorías repetidas que se ven a menudo se pueden mezclar y comprimir, haciendo que ocupe menos espacio en disco. Esto se conoce como Bitmap Encoding o Run-length Encoding.

> [!example]
> En una columna con pocos valores distintos, en lugar de guardar "España, España, España", la base de datos guarda España: [1, 2, 3] indicando las filas. Esto permite que el CPU procese miles de filas en un solo ciclo de reloj (instrucciones SIMD).

La principal desventaja de la base de datos columnar es que las inserciones son muy lentas, es por eso que se debe usar como base de datos de solo lectura y asíncrona a la principal.