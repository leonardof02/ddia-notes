## Pesimismo

Debido a que el entorno donde se desarrollan los sistemas distribuidos no es un entorno controlado y cosas raras pueden ocurrir debido a fallos no controlados hay que mantener una mentalidad sobre todo pesimista.

Esto ayuda a mitigar posibles problemas que pueden ocurrir y que se pueden controlar si asumimos que pueden ocurrir.

Aunque se arreglen los problemas que estamos seguros que pueden ocurrir aún así pueden ocurrir otros problemas que nunca nos imaginamos que ocurrieran, por eso en el entorno distribuido las fallas están garantizadas.

"Todo lo que puede salir mal, saldrá mal en algún momento".

En un sistema con muchos nodos distribuidos está garantizado que al menos 1 nodo estará inactivo en algún momento, es por ello que en este capítulo están resumidos los problemas que pueden ocurrir en un entorno distribuido.

## Problemas de los sistemas distribuídos

### No confiar en las redes

Está garantizado que ninguna red es confiable, no importa que tan bien conectados estén los nodos pueden ocurrir problemas como:

1. Pérdida de la request: El paquete se perdió antes de llegar al receptor
2. Fallo del receptor: El receptor está caído por lo que no puede responder
3. Pérdida de la respuesta: El receptor respondió pero pudo haber ocurrido algo que evitara que el paquete de la respuesta llegue a ti

También pueden ocurrir errores no tan relacionados con la red como:

1. Receptor lento: Puede ocurrir algo como un cuello de botella del recolector de basura que hace que el server se demore un poco más en responder
2. Fallos de configuración: Debido a errores humanos se puede estar ignorando tu respuesta o tu petición.

Todos estos errores tienen algo en común y es que **no tenemos como saber a nivel de software qué ocurrió realmente** por lo que hay que tener un buen sistema de manejo de errores a nivel de red.

#### Fallas de red

Hay sistemas en los que es crucial detectar fallos de red, algunos ejemplos son:

1. Un Load Balancer necesita saber cuando un nodo está caído para evitar redirigir peticiones hacia él.
2. En una base de datos distribuída con replicación Single Leader si uno de los leaders falla es necesario hacer un Failover.

Desgraciadamente es imposible saber la causa de por qué un nodo fallo en la red. En algunos casos al menos podemos obtener feedback importante:

1. Si el nodo está funcionando pero el proceso está caído este envía la flag TCP por el puerto correspondiente `RST` o `FIN` indicando que el proceso está caído (el puerto no está disponible). Igualmente si el nodo realmente está caído no sabemos a ciencia cierta que cantidad de datos fue procesado por él antes de caerse.

2. Si un proceso en un nodo está caído pero este está encendido, puede notificar a otros nodos vía script para se hagan cargo (esto lo hace HBase)

3. Si tienes acceso a la interfaz de administración de un datacenter puedes hacer queries para saber que interfaces están fallando. Esto no es posible si no se tiene acceso de admin al datacenter.

4. Si por alguna razón el router al que estás conectado te asegura que la IP de destino no es alcanzable puede mandarte un packet ICMP Destination Unreachable, aún así el router no sabe a qué se debe.

#### Timeouts y Unbounded Delays

El timeout es la forma más segura de controlar fallos de red, el problema está en decidir cuánto dura el timeout.

Problemas pueden surgir si el timeout es muy pequeño. Si envías una petición a un nodo y asumes que por timeout este no está activo puedes hacer un retry o puedes redirigir a otro nodo, en el peor de los casos esto solo se debió a lentitud en la red y puede pasar que la petición se ejecute dos veces.

No hay garantía en la red de un timeout estable debido a que no sabes si eventualmente llegará el paquete o no, por tanto el tiempo del timeout debe tener esto en cuenta.

> [!warning]
> No hay un timeout "perfecto", se debe determinar a base de experimentación y otras cosas

> [!tip]
> Una buena idea para definir un timeout es medir a nivel de sistema los tiempos de respuesta que ocurren bajo varias circunstancias e ir modificando progresivamente el timeout usando el Phi Accrual Failure (Cassandra y Akka lo usan)

#### Congestión en la red

Al igual que en la carretera pueden haber muchos carros atascados debido a congestión lo mismo suele pasar con los paquetes de red lo que suele generar retraso en el despacho de peticiones.

Esto puede afectar al timeout ya que no necesariamente quiere decir que el nodo está caído.

1. Si se están enviando muchas peticiones de red a un destino el switch encola todos los paquetes, pero su cola tiene un límite, si ese límite se rompe el paquete debe ser reenviado. Esto puede ocurrir aunque la red funcione bien.

2. Si en el nodo destino, la CPU está ocupada manejando procesos pesados, se encolan las peticiones y se van manejando mientras la CPU pueda asumir.

3. En entornos virtualizados un sistema operativo puede detenerse debido a que otra máquina virtual está utilizando recursos del CPU core, haciendo que se pongan en cola las peticiones que tiene hasta ahora para manejarlas luego de que se desocupe la CPU

4. TCP tiene la feature del flow control que puede ser utilizada por un nodo para reducir la cantidad de peticiones para así poder evitar el encolamiento excesivo.

### No confiar en los relojes

#### Tipos de relojes

El sistema operativo usa 2 tipos de relojes según el propósito que se tenga.

##### Time-of-Day Clock

El reloj que el sistema operativo usa para darte la hora, es meramente informativo y si estás conectado a internet es posible que use sincronización con la hora internacional a través del protocolo NTP.

Este reloj no es confiable para hacer mediciones exactas porque puede que al sincronizarse con la hora internacional pierda exactitud ya que a veces se adelanta o retrocede solo.

##### Monotonic Clocks

Es un reloj que siempre avanza, comienza a avanzar una vez se enciende el servidor o la computadora y es utilizado por el sistema operativo para medir el intervalo de tiempo entre 2 momentos.

Este reloj es más exacto ya que utiliza milisegundos e incluso medidas más exactas. El valor absoluto de este reloj (tiempo que lleva encendido el servidor) puede variar entre máquina y máquina e incluso de CPU a CPU

> [!important]
> El protocolo NTP puede modificar la velocidad del reloj monotónico con el objetivo de los segundos entre los 2 relojes se sincronicen, pero solo puede acelerarlo o frenarlo no retrocederlo ni moverlo a delante, esto es conocido como "slewing"

#### ¿Por qué los relojes se equivocan?

1. Clock Drift: Los segundos de los relojes no son exactos. Se ven afectados por la temperatura. Se pueden obtener desfases de hasta 17 segundos si solamente se sincroniza una vez al día

2. La sincronización de los relojes vía NTP depende de la red, si la red está mal pues la sincronización no ocurrirá en los momentos adecuados

3. Problemas de configuración debido a errores humanos hacen que los servers NTP fallen a menudo, un error común es que el firewall bloquea los packets NTP

4. Debido a los Leap Seconds (segundos que se le añaden extra al final del año para poder sincronizar con la rotación de la tierra) se pueden romper lógicas que dependan del tiempo

5. Código que utilice la hora de los clientes como los de un celular o un tablet no es confiable porque el usuario puede cambiar la hora.

6. Cuando se virtualiza un servidor el reloj está virtualizado también por lo que la CPU real puede detener la VM y el reloj puede haber dado saltos repentinos de segundos

#### Problemas de relojes entre nodos

##### Timestamps de los eventos

En muchos sistemas de replicación como el multi-leader muchas veces se usan los timestamps para saber qué evento ocurrió primero y ver las relaciones de causalidad.

Puede que los relojes estén desincronizados y cuando en realidad un evento A ocurrió antes que B, el reloj de uno estaba más atrasado haciendo que parezca que B ocurrió antes que A leyendo los timestamps.

Esto en sistemas con resolución de conflictos "Last Write Wins" puede hacer que datos desaparezcan de repente aunque hayan ocurrido realmente después.

También se pueden romper la causalidad de los eventos, por ejemplo, cuando 2 personas hacen una acción al mismo tiempo, por ejemplo, cuando el cliente B escribió lo que leyó del cliente A pero el cliente A escribió al mismo tiempo. Si vemos cual de los 2 ocurrió primero basado en los timestamps es imposible.

Para resolver este problema es mejor confiar en los "Logical clocks", que son números que se incrementan a forma de contador, por ejemplo si un evento ocurre después de otro uno tendrá el 3 y otro el 4, así se evita tener que confiar en los relojes.

##### La lectura imprecisa del tiempo

La hora exacta no existe, cuando un reloj da la hora, aunque incluya nanosegundos esa hora no es la hora real debido a cómo están construidos por dentro los relojes y que deben sincronizarse vía NTP, por lo que hay un error de precisión.

Por lo que la hora real es un intervalo de confianza más que un número fijo.

Y lo que determina ese intervalo es el error de precisión, los factores que determinan el error de precisión es:

1. La deriva esperada del cuarzo desde la última sincronización.
2. La incertidumbre propia del servidor NTP al que le preguntaste.
3. El tiempo que tardó el paquete en ir y volver por la red (Round-trip time).

Google resolvió esto en la API TrueTime de su base de datos global Spanner aceptando que la hora es un intervalo, él realiza el cálculo de la incertidumbre y a partir de ahí calcula el intervalo de confianza.

##### Ordenamiento Global y Snapshot Isolation

Para que una base de datos distribuida sea consistente, necesita que las transacciones tengan un orden claro. El método más común para lograr esto es la Snapshot Isolation, que permite leer datos sin bloquear las escrituras.

En un solo nodo: Es fácil generar IDs de transacción (1, 2, 3...) usando un contador simple.

Pero en nodos distribuidos generar un contador global que crezca siempre hacia adelante es un cuello de botella, porque todas las máquinas tendrían que "ponerse de acuerdo" antes de cada transacción.

Si los relojes estuvieran perfectamente sincronizados, el timestamp sería el ID perfecto. Pero como ya vimos, la incertidumbre del reloj lo hace peligroso. Google Spanner resuelve esto usando su API `TrueTime` de la siguiente manera:

Si tenemos dos transacciones, A y B, con sus respectivos intervalos de confianza:$A = [A_{mínimo}, A_{máximo}]$$B = [B_{mínimo}, B_{máximo}]$

Solo podemos decir que B ocurrió después de A si los intervalos no se solapan. Es decir, si el final del error de A es menor que el inicio del error de B ($A_{máximo} < B_{mínimo}$).

Para garantizar que los intervalos nunca se solapen y que la causalidad se respete (que un efecto no parezca ocurrir antes que su causa), Spanner aplica una regla de infraestructura:

> [!important]
> Commit Wait: Antes de finalizar una escritura, el servidor espera deliberadamente un tiempo igual a la longitud de su intervalo de confianza. Esto asegura que cualquier transacción futura obtenga un timestamp que esté fuera de toda duda por encima del actual.

Para que esta "espera" no destruya el rendimiento del sistema, el intervalo de incertidumbre debe ser mínimo.

Google usa relojes atómicos y receptores GPS en cada datacenter para mantener la incertidumbre en unos 7ms.

Sin este hardware especial, la espera (latencia) sería demasiado alta para ser práctica en una base de datos de alto rendimiento.

> [!warning]
> La infraestructura para poder tener un sistema de confianza en los relojes es muy cara, tanto que no se aconseja hacerlo en bases de datos normales, solo en las empresas con presupuesto suficiente para montarse la infraestructura suficiente


##### Pausa de procesos

En particiones Single Leader para un nodo saber que todavía es leader obtiene un "lease" que es un derecho para escribir datos en él con tiempo de expiración, esto es similar a un lock con un timeout. Solamente un nodo puede tener este "lease" por un tiempo determinado, mientras lo tenga sabe que es el líder.

Para saber si realmente sigue siendo leader o no, el nodo renueva el "lease" para que no expire. Si el nodo líder falla entonces se dejan de obtener "leases" por su parte y los otros nodos se enteran, luego otro líder es designado.

Si se depende del tiempo para verificar la renovación pueden ocurrir errores debido a las pausas. Por ejemplo este código:

```java
while (true) {
  request = getIncomingRequest();
  
  // Si quedan menos de 10s, intenta renovar
  if (lease.expiryTime - System.currentTimeMillis() < 10000) {
    lease = lease.renew();
  }
  
  if (lease.isValid()) {
    process(request); 
  }
}
```

Si quedan menos de 10s el leader intenta renovar, pero si por alguna razón ocurre una pausa a nivel de sistema antes del if, pueden haber pasado 10 segundos y aún así este nodo puede enviar el "lease" aunque se haya vencido. Puede haberse seleccionado otro leader durante esa pausa y este leader pudo haber creído que es leader todavía, creando así un leader zombie.

> [!note]
> Este problema se conoce como Split Brain que ocurre cuando la red se divide en dos (ocurre un Network Partition), y los nodos de un lado eligen a un nuevo líder mientras el líder antiguo sigue vivo en el otro lado. Ambos aceptan escrituras creyendo ser el jefe y corrompiendo los datos.

Estas pausas son muy peligrosas, las razones de las pausas pueden ser:

1. Pausas del Garbage Collector
2. Pausas de la máquina virtual por latencia en el CPU físico
3. Paginación de memoria (swapping) 
4. Latencia de entrada / salida
5. Context switching (Concurrencia)

> [!warning]
> El tiempo transcurrido entre una línea de código y otra no es casi cero, puede durar segundos o minutos dependiendo de las circunstancias.

> [!warning]
> Algunos garbage collectors de lenguajes como Java o C# pausan absolutamente todos los hilos de ejecución para limpiar memoria, esto es conocido como Stop-The-World (STW). Si un nodo de Elasticsearch sufre un STW de 15 segundos, los otros nodos creerán que ha muerto, activarán un rebalanceo masivo de particiones (moviendo gigabytes de datos por la red) y, justo cuando terminen, el nodo despertará causando aún más caos.

### Knowledge, Truth and Lies

En un sistema distribuido muchas cosas pueden fallar debido a los fallos expuestos anteriormente. Sabiendo que esto es un hecho hay que determinar cómo se puede saber que algo es verdadero, por ejemplo un mensaje que viene de un nodo, puede ser un mensaje atrasado, que rompa la eventos de causalidad o que sea un mensaje de algún reintento de la red.

#### La verdad es lo que piensa la mayoría

Un nodo nunca puede confiar en sí mismo, pueden haber ocurrido cosas como que ocurrió un failover y piensa que todavía es leader, o recibe un evento y responde en consecuencia siendo este evento un evento atrasado.

Necesitamos mecanismos de confianza.

##### Quorums como verdad

En los sistemas distribuidos la verdad no la tiene un nodo, es democrática, a través de los quorums se puede implementar este mecanismo de verificación, como los nodos pueden estar equivocados si le hacemos caso a la mayoría tenemos más nodos trabajando a nuestra disposición.

Esto puede ayudar a resolver problemas como el problema del líder destronado que es cuando un ocurre un failover y el líder no se entera, este seguirá enviando peticiones como si fuera el leader, pero si el resto de nodos lo marque como muerto, para el sistema está muerto.

##### Fencing Tokens

Son una técnica para resolver el problema del nodo que "cree" que todavía tiene autoridad (Split Brain) cuando en realidad el resto del sistema ya lo ha destituido.

El mecanismo es sencillo pero implacable:

1. Cada vez que el servicio de bloqueo (como ZooKeeper) otorga un permiso o elige a un líder, incrementa un número de versión (el fencing token). Por ejemplo, el Token 34.

2. El servidor de almacenamiento (la base de datos o el sistema de archivos) debe recordar el token más alto que ha procesado.

3. Si el nuevo líder llega con el Token 35, el almacenamiento lo acepta. Si de repente el viejo líder despierta e intenta escribir usando su viejo Token 34, el almacenamiento lo rechaza porque 34 es menor que 35.

#### Fallas Bizantinas

Este es el nivel más duro de problemas en sistemas distribuidos.

Mientras que la mayoría de los fallos que hemos visto (pausas de GC, caídas de red) son fallos de omisión (el nodo deja de responder), las fallas bizantinas son fallos de comisión (el nodo responde, pero miente o es malicioso).

En un entorno con fallas bizantinas, la confianza desaparece. Un nodo puede fingir que es el líder, falsificar un fencing token o alterar el historial de transacciones. Es un entorno de caos.

> [!success]
> En la mayoría de los sistemas de datos internos (Datacenters de una empresa) no suelen estar diseñados para ser tolerantes a fallas bizantinas porque:
> - Los algoritmos Byzantine Fault Tolerance son mucho más complejos y lentos.
> - Se asume que tus propios servidores no van a intentar hackearse entre ellos.

> [!warning]
> La tolerancia a las fallas bizantinas es obligatoria en sistemas donde existe la posibilidad de nodos maliciosos o fallos que puedan ocasionar que los nodos mientan como por ejemplo:
> - Blockchain, que cualquier usuario podría unirse como nodo e intentar hackear la blockchain principal.
> - Sistemas aeroespaciales donde una radiación puede alterar la memoria y los resultados de operaciones

Un bug en el código que haga que los servidores manden datos basura pero que pasa la validación (destruye la consistencia), esto puede ser una falla bizantina. 

###### Formas débiles de mentir

No siempre estas mentiras que generan caos vienen de sistemas maliciosos, a veces son inofensivos pero puede desencadenar un fallo bizantino.

| Problemas                        | Soluciones posibles                                             |
| -------------------------------- | --------------------------------------------------------------- |
| Corrupción de paquetes en la red | Checksums en el protocolo de aplicación (además de los de TCP). |
| Entradas inválidas al sistema    | Sanitización de inputs y límites de tamaño en memoria.          |
| Relojes desincronizados          | Consultar múltiples servidores (quórum) para detectar outliers. |

### La dura realidad y los System Models

Para diseñar los algoritmos que se van a usar para implementar los sistemas los ingenieros utilizan lo que se llaman los System Models. Representan un modelo de lo que puede ocurrir y lo que puede fallar.

#### Modelos de tiempo

##### Synchronous

Asume que hay límites fijos para todo (los mensajes nunca tardan más de $X$ ms, los procesos nunca se pausan).

No es un buen modelo para modelar la realidad puesto ningún sistema real es síncrono, las redes tienen congestión y los sistemas tienen pausas.

##### Asynchronous

No asume nada sobre el tiempo. Un mensaje puede tardar un milisegundo o un año en llegar. Es el modelo más difícil para diseñar algoritmos, pero el más robusto.

##### Partially Synchronous

El modelo más realista. Asume que el sistema se comporta de forma síncrona la mayor parte del tiempo, pero que ocasionalmente hay periodos de caos donde los límites de tiempo se rompen.

#### Los Modelos de Fallos

Define cómo "mueren" o "mienten" los nodos

##### Crash-stop

Un nodo falla al apagarse y nunca vuelve. (Simple pero poco realista).

##### Crash-recovery

Los nodos pueden fallar en cualquier momento, pero vuelven a arrancar después de un tiempo (perdiendo o no su memoria RAM, pero conservando el disco). Este es el modelo estándar para la mayoría de sistemas.

##### Byzantine faults

Los nodos pueden hacer cualquier cosa, incluyendo engañar o enviar datos maliciosos.

> [!tip]
> La mayoría de los sistemas reales se diseñan bajo el modelo Partially Synchronous + Crash-recovery.

#### Correctitud de los algoritmos

¿Cómo determinar si un algoritmo de sistemas distribuidos es correcto? Nunca vamos a poder satisfacer los requisitos de un algoritmo completamente porque la realidad es caótica, por eso hay formas de saber "cual" es el más correcto.

Para ello se tienen en cuenta 2 tipos de propiedades: Safety y Liveness

##### Safety

Significa que que nada malo va a ocurrir.

Son propiedades safety son garantías que de romperse el sistema entraría en caos, si estas se violan es posible que deje el sistema en un estado en el que no haya vuelta atrás, al menos no algorítmicamente.

Ejemplos de propiedades safety son:

- Unicidad: No se pueden generar dos IDs iguales.
- Integridad: Los datos que recibes son exactamente los que se enviaron.
- Exclusión mutua: Solo un nodo puede ser el "líder" a la vez.

> [!important]
> Queremos que la Safety se mantenga siempre, incluso si la red está caída o el sistema es un caos. Es preferible que el sistema se detenga a que devuelva algo incorrecto.

##### Liveness

Significa que algo bueno ocurrirá en algún momento.

Son promesas de algo que va a suceder en el futuro, no garantiza cambios instantáneos pero si que el sistema no se quedará congelado para siempre.

Ejemplo de estas propiedades son:

- Disponibilidad: Si envías una petición, el sistema eventualmente responderá.
- Terminación: Un algoritmo de consenso eventualmente llegará a una decisión.

> [!tip]
> Las propiedades de Liveness suelen depender de que el sistema vuelva a un estado estable (por ejemplo, que la partición de red se arregle).

Muchos sistemas sacrificar Liveness para garantizar Safety, debido a que no se pueden garantizar los 2 a la vez.