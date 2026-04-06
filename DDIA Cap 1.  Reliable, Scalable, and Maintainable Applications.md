
Los principales pilares que conforman una buena calidad de software hoy en día son los siguientes:

## Confiabilidad (Reliability)

El sistema debe seguir funcionando correctamente (realizando la función esperada al nivel de rendimiento deseado) incluso frente a adversidades como fallos de hardware, errores de software o errores humanos.

### Diferencias entre fallo y error

El autor distingue entre un "fallo" (fault) (un componente que se desvía de su especificación) y un "error" (failure) (cuando el sistema completo deja de funcionar para el usuario), sugiriendo que se deben diseñar mecanismos de tolerancia a fallos para evitar que los fallos individuales provoquen errores totales.

#### (Fault)

Una pieza o parte del sistema que deja de funcionar correctamente de forma individual. Los fallos pueden ser de hardware (un disco duro que se rompe), de software (un bug específico) o humanos (un error de configuración).

#### (Failure)

Ocurre cuando el sistema en su conjunto deja de proporcionar el servicio requerido al usuario. Es el impacto final que percibe el cliente cuando las salvaguardas no funcionan

>[!tip]
> Un sistema debe ser constuido para ser lo más tolerante a los fallos que sea posible ya que no se puede reducir a cero la probabilidad de que ocurra un fallo, esto quiere decir que aunque existan Faults tratar de que esto no desemboque en un Failure 

#### Errores humanos

Hay estudios donde se demuestra que los errores de configuración de los operadores (humanos) son la causa de la mayoría de las caídas, no el hardware.

Para mitigar esto se necesita: Sandbox (entornos de prueba), Unit Testing automatizado y Rollbacks rápidos.

## Escalabilidad

El autor dice que la escalabilidad no es una etiqueta que se le pone a un sistema (como decir "el sistema X es escalable"), sino la capacidad de un sistema para manejar un aumento en la carga de manera razonable.

En lugar de ser una propiedad binaria de escala o no escala, implica analizar cómo podemos añadir recursos de computación para lidiar con el crecimiento en volumen de datos, tráfico o complejidad.

Para medir que si un proyecto escala hay que tener unas métricas definidas:

### Parámetros de carga

Los parámetros de carga nos permiten cuantificar qué está sucediendo en el sistema antes de poder analizar qué pasaría si esa carga se duplicara o triplicara. Cada sistema se mide por lo que más lo pone a prueba.

Estos parámetros son:

#### Peticiones por segundo
Es el parámetro típico para medir la carga en un servidor web.

#### Proporción de lecturas / escrituras en una base de datos
Es fundamental en las bases de datos para entender si el sistema está optimizado para recuperar información o para registrarla

#### El número de usuarios activos
Este parámetro suele ser la métrica clave en aplicaciones interactivas, como una sala de chat

#### La tasa de aciertos (hit rate) en una caché
Se utiliza para medir qué tan efectiva es la caché al evitar peticiones al sistema de almacenamiento principal.

#### Fan-out
En sistemas de redes sociales como Twitter, este es un parámetro de carga crítico. No se trata solo del volumen total de tweets, sino de cuántos seguidores tiene el autor de un tweet, ya que esto determina cuántas operaciones de escritura debe realizar el sistema para actualizar el "muro" o home timeline de cada seguidor.

### Parámetros de rendimiento

#### Rendimiento (Throughput)
Este representa el número de registros que se pueden procesar por segundo o el tiempo total que tarda en ejecutarse un trabajo sobre un conjunto de datos de cierto tamaño. La rapidez del programa. En sistemas de alto procesamiento de datos, esta es la métrica más importante.

#### Tiempo de respuesta (Response Time)

En los sistemas en línea (online), la métrica más importante es el tiempo de respuesta, que es el tiempo transcurrido entre que un cliente envía una solicitud y recibe una respuesta. Este tiempo incluye:

- El tiempo de servicio (el procesamiento real de la solicitud).
- Los retardos de red y los retardos por colas (donde la solicitud espera a ser atendida).

El autor distingue el tiempo de respuesta de la latencia, definiendo esta última específicamente como el tiempo que una solicitud pasa esperando antes de ser procesada.

##### Medir los tiempos de respuesta

Para medir los tiempos de respuesta de manera efectiva en sistemas en línea, el autor enfatiza que no se debe ver el rendimiento como un número único, sino como una distribución de valores que pueden medirse.

###### Uso de percentiles en lugar de promedios

El autor advierte que el promedio (media aritmética) es una métrica pobre porque no indica cuántos usuarios experimentaron realmente un retraso. En su lugar, se deben utilizar percentiles:

La mediana (p50): Es el punto medio de la distribución. Indica el tiempo de respuesta "típico": la mitad de las peticiones son más rápidas y la otra mitad más lentas.

Latencias de cola (p95, p99 y p99.9): Estos percentiles superiores muestran qué tan malos son los casos atípicos. 

> [!important]
> Son fundamentales porque los usuarios con los tiempos de respuesta más lentos suelen ser los que tienen más datos acumulados y, por lo tanto, suelen ser los clientes más valiosos para el negocio.

> [!warning]
> Si una petición depende de varias llamadas paralelas, basta con que una sola llamada sea lenta (p99) para que toda la respuesta del usuario se ralentice.

## Mantenibilidad

La mantenibilidad se refiere a la capacidad de un sistema para que muchas personas diferentes (tanto de ingeniería como de operaciones) puedan trabajar en él de manera productiva a lo largo del tiempo. La mayor parte del costo del software no reside en su desarrollo inicial, sino en su mantenimiento continuo, que incluye corregir errores, investigar fallos, adaptar el sistema a nuevas plataformas y añadir nuevas funciones.

Para lograr un sistema mantenible, el autor propone tres principios de diseño fundamentales:

### Operabilidad (Operability)

Consiste en facilitar el trabajo del equipo de operaciones (Dev Ops) para que puedan mantener el sistema funcionando sin sobresaltos. Un sistema con buena operabilidad debe permitir:

- Monitorear la salud del sistema y restaurar el servicio rápidamente si falla.
- Rastrear la causa de problemas o degradaciones en el rendimiento.
- Realizar tareas de mantenimiento de forma sencilla, como aplicar parches de seguridad o mover el sistema de una plataforma a otra.
- Proporcionar visibilidad sobre el comportamiento interno del sistema mediante buenas herramientas de monitoreo y documentación clara.

### Simplicidad (Simplicity)

El objetivo es gestionar la complejidad para que los nuevos ingenieros puedan entender el sistema fácilmente. A medida que los proyectos crecen, a menudo se vuelven "big ball of mud", llenas de dependencias enredadas y parches para problemas de rendimiento.

La simplicidad no significa reducir la funcionalidad, sino eliminar la complejidad accidental, que es aquella que surge de la implementación y no del problema real que el software intenta resolver.

#### Abstracción

La mejor herramienta para lograr esto es el uso de abstracciones que oculten detalles de implementación complejos tras una interfaz limpia. Una buena abstracción oculta detalles de implementación y permite que el sistema sea comprensible. Por ejemplo, SQL es una abstracción que nos permite ignorar cómo se guardan los bytes en el disco.

### Evolvability

También conocida como extensibilidad o plasticidad, se refiere a la facilidad para realizar cambios en el futuro. Dado que los requisitos de un sistema están en constante cambio (debido a nuevas leyes, prioridades comerciales o crecimiento del tráfico), el sistema debe poder adaptarse sin fricciones.

El autor señala que los sistemas simples y con buenas abstracciones suelen ser mucho más fáciles de modificar que los complejos.

Aquí es donde entran las arquitecturas

- [[Clean Architecture]]
- [[Microservices Architecture]]
- [[Serverless Architecture]]


### Conclusión

En conclusión, el capítulo argumenta que no existe una "salsa mágica" para la escalabilidad, sino que el éxito depende de construir sistemas sobre estos tres pilares de forma específica para cada aplicación.