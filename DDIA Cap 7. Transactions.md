uEn este capítulo se ven las transacciones tanto en apps multinodo como en apps de un solo nodo y la idea esencial es entender cuando las transacciones son importantes y cuando no

## ACID es una estrategia de marketing

El concepto de ACID a pesar de su significado, realmente muchas de las cosas que menciona no son así en la práctica, es simplemente una estrategia para el hype. En la práctica ACID se aplica de la siguiente forma:

### Atomicity

En programación Atomicity significa que las operaciones son atómicas, quiere decir que la operación no se puede descomponer en operaciones más pequeñas que los hilos pueden ver como ejecutándose a medias.

Realmente en las bases de datos con atomicidad se refiere a que todas las operaciones son ejecutadas como una unidad. O se ejecutan juntas o no se ejecuta ninguna, garantizando que si alguna está a medias y ocurre una falla ya sea por electricidad o algo, se abortará la operación como si nunca hubiera ocurrido.

El autor dice que la palabra más adecuada es "Abortability"

### Consistency

En teoría es que la base de datos no permitirá estados inválidos de datos, cuando en realidad esto es responsabilidad de la aplicación validar que los datos estén correctos.

La base de datos solo podrá validar pequeñas cosas como los tipos de datos o los foreign key constraints pero si los datos cumplen o no con las invariantes del negocio es responsabilidad del código de la aplicación.

El autor dice que la C no debería existir en ACID

### Isolation

En teoría la base de datos aísla las operaciones de la transacción para evitar las condiciones de carrera de la concurrencia.

En la práctica el aislamiento real no ocurre realmente (habría muchos problemas de rendimiento por lo costoso que es) lo que ocurre es un concepto llamado "Serializability" que en vez de aislar la operación como si no existiera otra transacción entonces se ejecuta siempre una después de la otra como una "serie"

### Durability

La durabilidad garantiza que siempre los datos existan una vez escritos, esto es relativo porque debido a fallas de hardware los datos pueden romperse todos a la vez y ahí se pierden.

Realmente la durabilidad está asociada a la replicación y al Write-Ahead Log, hay garantáis mínimas de que los datos sean durables porque tienen más de un único punto de falla.

## Tipos de transacciones

### Transacciones Single - Object

Las transacciones single object son las que se ejecutan en un solo objeto o fila de la base de datos. Por ejemplo escribir un JSON de 60kb en una fila puede fallar por lo que se aborta si no se cumple. Esto garantiza que se escriba todo o no se escriba nada.

### Transacciones Multi - Object

Una transacción que implica más de una fila u objeto. Es un poco más lento porque requiere de mecanismos de sincronización. Casi nunca es necesario una transacción multi - object por lo que muchas las base de datos NoSQL optaron por no incluirlo por razones de escalabilidad.

Pero hay situaciones en la que es necesario:

1. Actualización de diferentes filas relacionadas por llaves foráneas. Es necesario involucrar ambas filas para garantizar consistencia.

2. Actualización de datos desnormalizados en bases de datos NoSQL para sincronizarlo con el resto de documentos.

3. Para actualizar los índices si se modificaron columnas indexadas, los índices también necesitan ser actualizados

## Manejo de errores en las transacciones

### Fail and abort

El más simple de todos los errores es el abortar todo si ocurre un error durante la transacción, principalmente porque es lo más sencillo de realizar, debido a que si aplicamos un método de retry puede ser incluso peor:

1. Puede fallar la conexión TCP y se puede haber actualizado el dato correctamente haciendo que el cliente por error repita la transacción

2. Para implementar retry hay que tener en cuenta otras cosas como el exponential backoff. Los timeouts etc. que es mejor no lidiar con eso

3. Efectos secundarios programados como el código del cliente que manda un email si escribe correctamente en la base de datos pueden ocurrir cosas locas y hace que el correo se envíe por cada retry.

## Isolation Levels

Debido a que implementar aislamiento (Isolation) de forma completa para arreglar posibles errores de concurrencia es extremadamente costoso, se opta por elegir "niveles de aislamiento" según el caso de uso ya que no existe aislamiento completamente.

### Read Committed

Es el nivel más básico de aislamiento. Garantiza 2 cosas.

1. Cuando lees de una base de datos solo tienes acceso a los datos luego de haberse commiteado (Los datos nuevos se actualizan realmente luego del `COMMIT` en SQL). Esto se conoce como "No dirty reads".

2. Cuando escribes en la base de datos solo se sobrescriben los datos commiteados previamente (luego del `COMMIT` en SQL). Esto se conoce como "No dirty writes".

Este tipo de transacción es útil en la mayoría de los casos aunque puede aparecer un fenómeno llamado "read skew" o "nonrepeatable read".

#### Non Repeatable read

Es uno de los problemas que trae este nivel de aislamiento, si durante una transacción que no has commiteado estás leyendo un dato y luego dentro de un tiempo vuelves a leerlo sin hacer commit aún, el dato puede haber sido otro debido a que otras transacción lo modificaron e hicieron commit.

Esto evidencia que el nivel de aislamiento de esa transacción no es total, esto puede ser solucionado usando el Snapshot Isolation.

#### Lost Updates

Es un problema de concurrencia que suele ocurrir cuando 2 transacciones necesitan leer el estado de la base de datos para hacer una modificación y termina habiendo un conflicto:

Por ejemplo un contador:

1. Transacción A lee el valor de una fila (ej. el stock es 10).
2. Transacción B lee el mismo valor de la misma fila (también ve 10).
3. Transacción A resta 1 al valor y guarda el resultado (9).
4. Transacción B resta 1 al valor original que leyó (10 - 1) y guarda el resultado (9).

El stock es 9, cuando debería ser 8 (porque se hicieron dos ventas). La actualización de la Transacción A se "perdió" porque la B la sobrescribió sin saber que el valor ya había cambiado.

### Snapshot Isolation

Utilizado en sistemas donde no se puede tolerar el "nonrepeatable read" o "read skew". Esto se hace con la siguiente filosofía:

Los lectores no bloquean a los escritores y los escritores no bloquean a los lectores.

Este nivel utiliza una técnica llamada MVCC (Multi-Version Concurrency Control) con la cual al realizar una transacción tiran una "captura al estado de la base de datos" durante la transacción que solo es visible por esa transacción y a medida que se van modificando los datos mantiene un historial de versiones de cambios aislado que otras transacciones no pueden ver.

Esto garantiza un aislamiento que los datos que ves tu existen desde el momento de creada la transacción. Y también se protege contra los Lost Updates

> [!warning]
> El problema de este tipo de isolation es que puede surgir el problema del write skew (ver más abajo), que no es del todo solucionable usando este aislamiento

#### Protección contra los Lost Updates

Estas son técnicas que se pueden utilizar para combatir los problemas de Lost Updates que tienen las transacciones.

##### Atomicidad y Problema de los ORM

Usar ORM hacen que los procesos de una transacción sea del estilo Read-Modify-Write. Esto hace que una transacción incluya más de una operación haciendo que puedan ocurrir problemas de concurrencia raros.

La mejor opción es directamente modificar la base de datos cuando se quiera, porque ese transporte de datos puede ocasionar bugs.


##### Explicit Locking

Si la base de datos no soporta operaciones atómicas se puede hacer un lock de las filas que se han leído utilizando la siguiente sintaxis

```sql
BEGIN TRANSACTION;

SELECT * FROM figures
	WHERE name = 'robot' AND game_id = 222
	FOR UPDATE; -- Esto hace que se lockeen 
	
-- # Realizar el update correspondiente
COMMIT;
```

Para que otras transacciones de hagan deben esperar a que esta transacción termine.

##### Detección automática

Hay muchas bases de datos que tienen detección automática de Lost Updates, esto es una ventaja porque no requiere que nosotros escribamos lógica de aplicación para esto y se lo dejamos al motor de base de datos.

##### Compare and set

Útil para base de datos que no tienen soporte para transacciones. La idea es simple: "Solo actualiza esta fila si el contenido sigue siendo el mismo que yo vi cuando empecé a editar".

Esto no es seguro si la base de datos utiliza Snapshot Isolation ya que el valor anterior puede existir porque estás leyendo del snapshot en vez de otro lado.

```sql
UPDATE wiki_pages SET content = 'new content'
	WHERE id = 1234 AND content = 'old content';
```

>[!important]
> Siempre comprobar que tipo de isolation usa la base de datos

#### Write Skew

Ocurre cuando la base de datos obtiene un estado inconsistente dado a escrituras realizadas luego de hacer varias lecturas para chequear determinada lógica. Por ejemplo:

En un hospital, siempre debe haber al menos un médico de guardia
Hay dos médicos, Alice y Bob, ambos de guardia. Ambos se sienten mal y deciden pedir la baja al mismo tiempo a través del sistema

Transacción 1 (Alice): Consulta la base de datos: "¿Hay $\geq 2$ médicos de guardia?". El sistema dice que sí (Alice y Bob).
Transacción 2 (Bob): Consulta la base de datos: "¿Hay $\geq 2$ médicos de guardia?". El sistema dice que sí (Alice y Bob).

Transacción 1 (Alice): Como cree que Bob se queda, actualiza su estado a "Fuera de guardia" y hace commit.

Transacción 2 (Bob): Como cree que Alice se queda, actualiza su estado a "Fuera de guardia" y hace commit.

El hospital se queda con 0 médicos de guardia, rompiendo la regla de negocio.

Hay muchos más ejemplos de esto.

> [!warning]
> Al ser este problema derivado de un lost update puedes creer que se resuelve de la siguiente manera, pero no es así. Solamente se pueden resolver usando los enfoques que hay a continuación.

##### Locking de filas

Al igual que el enfoque anterior se puede utilizar el `FOR UPDATE` para que ambas transacciones esperen una por la otra, el problema de esto es el tema de que si la lectura de comprobación no devuelve nada puede crearse lo que se llama "Phantom", por ejemplo.

Solo se puede reservar una habitación si anteriormente no hay reservas, si esto es válido el Select devuelve 0 filas por lo que no se pueden bloquear. Así que no funciona para todos los casos.

##### Materialización de Conflictos

Es para simular el "bloqueo" pero cuando el chequeo de lógica de negocio representa ausencia y pueden aparecen fantasmas. En vez de enfocar la lógica como validada por ausencia, se puede variar para validarse por presencia por ejemplo.

En vez de verificar si no hay reservas realizadas, se hace una tabla con reservas disponibles, esto permite que se puedan bloquear con el `FOR UPDATE`.

Desgraciadamente esto no resuelve todos los casos posibles, así que el enfoque que resuelve esto definitivamente es el Serializability Isolation.

### Serializability

Es el nivel de aislamiento más potente de todos para prevenir las condiciones de carrera. Consiste en evitar a toda costa que ocurra la concurrencia al ejecutar todas las transacciones "en serie" (siempre una detrás de la otra).

Hay varias técnicas utilizadas para ello. A pesar de ser el mejor nivel de aislamiento no todos lo usan debido a las implementaciones que existen actualmente y como funcionan:

#### Actual Serial Execution (con Stored Procedures)

Se trata de literalmente ejecutar una transacción detrás de otra y evitar la concurrencia. Para evitar esto las bases de datos utilizan stored procedures, cada transacción las ejecutan en un stored procedures y tienen una lógica que espera a que el cliente los llame.

Esto utiliza un solo hilo de la CPU para ejecutarlas por lo que el rendimiento está limitado. Además se debe asegurar de que la lógica de la transacción quepa toda en la RAM.

Para aumentar el rendimiento muchas veces se utilizan las particiones, por ejemplo si la CPU tiene 4 hilos se hacen 4 particiones de manera que se utilice un hilo para cada transacción en cada una de ellas.

Como desventaja también está en que el uso de los stored procedures es arcaico y difícil de debuggear haciendo esta opción solo viable en casos donde realmente se necesite.

#### Two-Phase Locking (2PL)

Considerada la mejor solución y la más estable de todas. Es muy similar a la filosofía de Snapshot Isolation pero su implementación es más estricta y compleja. Al igual que el snapshot utiliza el bloqueo de filas para ejecutar transacciones pero aquí si se bloquean las escrituras y las lecturas.

> [!warning]
> No confundir el Two-Phase Locking (2PL) que se usa en transacciones con el Two-Phase Commit (2PC) que se usa en coordinación. Suenan igual, pero resuelven problemas completamente distintos.

##### Flujo

Existen 2 modos de bloqueo. El bloqueo compartido y el exclusivo.

Al leer datos en la transacción, si un hilo lee una fila le pone un bloqueo compartido, si otro hilo quiere leer la misma fila pues si tiene bloqueo compartido lo puede hacer también, la cosa viene con las escrituras.

Para realizar una escritura es necesario ser el dueño del bloqueo exclusivo. Si primero lees una dato y luego escribes algo sobre él, primero se le hace un bloqueo compartido y luego un exclusivo. Nadie puede hacer operaciones concurrentes sobre un bloqueo exclusivo por tanto tiene que esperar a que termine (haga commit o aborte), garantizando la serializabilidad de las operaciones.

> [!tip]
> Se llama Two-Phase locking porque al hacer un bloqueo es necesario esperar a que este termine para desbloquearse, requiriendo una segunda fase

> [!warning]
> Puede ocurrir que al estar bloqueado un dato este no se desbloquee y deje esperando a datos por él, esto se llama deadlock y muchas bases de datos lo detectan de forma automática y abortan automáticamente. El código de la aplicación debe reintentar los deadlocks fallidos.

##### Problemas

El principal problema del 2PL es el rendimiento, al tener que estar bloqueando y esperando por que los bloqueos se retiren puede tener un rendimiento negativamente lento en percentiles altos. Si en el caso de que se use puedan existir muchos deadlocks pues esta opción no es viable.

##### Solución al problema de los fantasmas

###### Predicate Locks

Usado para prevenir los fantasmas (Phantoms). Si se hace una consulta por ejemplo los empleados del departamento de ventas y no hay nadie y de forma concurrente se agrega uno nuevo, la lectura puede no mostrarlo. Esto es un Phantom y si ocurre este comportamiento no es serializable.

Para hacer que sea serializable por ejemplo si la query tiene un filtro (predicado), como `WHERE table.Departments = "Marketing"` los locks se le hacen a los datos de ese rango, evitando que se inserten datos de forma concurrente.

Esto permite que se le haga locks incluso a elementos que no existen en la base de datos, resolviendo el problema de poder implementar el comportamiento cuando no podemos poner el `FOR UPDATE`

> [!warning]
> El problema de este tipo de lock es que es muy lento en temas de rendimiento

###### Index-Range Locking

También se conocen como Next-Key Locking en algunos motores. Es una aproximación de predicate locks pero con más rendimiento al estar basado en los índices.

Se aplica cuando la lógica de filtrado se basa en los índices, si no tiene índice disponible en los campos de la lógica del filtrado se hace un "Full table lock" lo que puede tener mal rendimiento.

#### Serializable Snapshot Isolation (SSI)

Es una nueva forma de implementar serialization con un rendimiento superior a todos los métodos anteriores, es un poco más costoso que el Snapshot Isolation pero muy comparable.

Es un algoritmo presentado en 2008 en la [tesis de Michael Cahill](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=9-arDNQAAAAJ&citation_for_view=9-arDNQAAAAJ:u5HHmVD_uO8C)

A diferencia del resto de formas de implementar Serializability, este que son pesimistas (saben que puede ocurrir lo peor), este es optimista (asume que la mayoría de las veces no habrá ningún problema y si ocurre lo peor se arregla)

Es una variante del Snapshot Isolation, utiliza el mismo principio solo que añade una capa de lógica que detecta posibles errores que puede desembocar en Write Skews.

Mediante patrones puede detectar errores de causalidad que pueden desembocar en Write Skews o errores de consistencias.

Para ello utiliza las siguientes técnicas:

1. Lecturas de una versión obsoleta (Uncommitted dependencies): El sistema detecta si una transacción tomó una decisión basándose en una versión de MVCC que otra transacción ya ha modificado y commiteado por detrás.

2. Escrituras que afectan lecturas previas: El sistema recuerda qué filas leíste. Si al ir a hacer commit, detecta que otra transacción ha modificado esas mismas filas, la tuya se aborta.


## Conclusión

Los desarrolladores solemos ver a las bases de datos como cajas negras infalibles que nunca fallan: tú les das un dato, ellas lo guardan de forma segura, y cuando lo pides, te lo devuelven de forma intacta y ordenada.

La realidad es que las bases de datos son piezas de software extremadamente complejas, están escritas por humanos y se ven limitadas por las leyes de la física (la velocidad de la luz en la red, los tiempos físicos de escritura en un disco, etc.).

### El marketing miente

Como señala el autor, decir que un motor es ACID se ha convertido en una palabra de moda. Casi ninguna base de datos popular te da una garantía transaccional del 100% (Serializability) por defecto, porque el sistema se volvería tan lento que los clientes se quejarían. Para ello tiene distintos niveles de abstracción pero que no resuelven el problema totalmente introduciendo otros nuevos.

### El rendimiento es el enemigo de la seguridad

Si quieremos que nuestra base de datos sea rapidísima y atienda a millones de usuarios al mismo tiempo, hay que relajar el nivel de aislamiento. Al hacer eso, le abres la puerta a los "fantasmas", a las lecturas sucias y a que dos usuarios se sobrescriban sus datos (Lost Updates).

#### Tabla resumen de los niveles de aislamiento

| Problemas de concurrencia  | Causa                                                                          | Nivel mínimo de aislamiento que lo resuelve  |
| -------------------------- | ------------------------------------------------------------------------------ | -------------------------------------------- |
| Dirty Read                 | Leer datos de una Transacción no commiteada aún                                | Read Commited                                |
| Dirty Write                | Sobreescribir datos de una Transacción no commiteada                           | Read Commited                                |
| Read Skew (Non-repeatable) | Leer el mismo dato dos veces y ver cosas distintas.                            | Snapshot Isolation (MVCC)                    |
| Lost Update                | Dos transacciones modifican concurrentemente el mismo objeto.                  | Snapshot Isolation + Locks / Compare-and-set |
| Write Skew / Phantoms      | Dos transacciones modifican objetos distintos basados en una premisa obsoleta. | Serializability (2PL, Ejecución Serial, SSI) |


