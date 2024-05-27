## Introducción
La programación concurrente es un paradigma esencial en el desarrollo de software moderno, permitiendo que múltiples tareas se ejecuten simultáneamente. Esto es crucial para aplicaciones que requieren alta disponibilidad y rendimiento, como servidores web, sistemas en tiempo real, y aplicaciones móviles. En este informe, exploraremos los modelos de programación concurrente utilizados en Java y Kotlin, compararemos sus similitudes y diferencias, y discutiremos cómo estos lenguajes manejan la comunicación entre tareas concurrentes y los problemas comunes en la programación concurrente.

## Modelos de Programación Concurrente en Java y Kotlin
## Programación Concurrente en Java
Java utiliza un modelo basado en hilos (threads) para la programación concurrente. Un hilo es una unidad de ejecución dentro de un proceso, y Java proporciona varias formas de crear y manejar hilos.

**Creación y Gestión de Hilos en Java**
En Java, los hilos pueden ser creados extendiendo la clase Thread o implementando la interfaz Runnable.

**Ejemplo:**


![image](https://github.com/jaramirez37/TrabajoConsulta1erBim/assets/73543524/a4202e08-f0b4-4169-8674-0005390c06ef)

**API de Concurrencia en Java**
Java también proporciona un conjunto robusto de utilidades para manejar la concurrencia a través del paquete java.util.concurrent. Esto incluye clases como ExecutorService, Future, Callable, y más.

**Ejemplo con ExecutorService:**


![image](https://github.com/jaramirez37/TrabajoConsulta1erBim/assets/73543524/a37f4b9d-324e-43ea-a378-c906267e9db7)


## Programación Concurrente en Kotlin
Kotlin introduce corutinas como su modelo principal para la programación concurrente. Las corutinas son más ligeras que los hilos y permiten escribir código asíncrono de manera más sencilla y mantenible.

Creación y Gestión de Corutinas en Kotlin
Las corutinas en Kotlin se manejan a través de la biblioteca kotlinx.coroutines, que proporciona funciones como launch, async, y runBlocking.

**Ejemplo:**


![image](https://github.com/jaramirez37/TrabajoConsulta1erBim/assets/73543524/847d0161-1009-4104-bb73-12a118be1707)


**Estructuras de Alto Nivel en Kotlin**
Kotlin ofrece varias estructuras de alto nivel para manejar concurrencia, como Channels para comunicación y Deferred para resultados diferidos.

**Ejemplo con Channels:**


![image](https://github.com/jaramirez37/TrabajoConsulta1erBim/assets/73543524/d2aa160a-5d96-415e-9817-ad1e49f56ac9)


## Comparación entre Java y Kotlin
# Modelos de Concurrencia:
Java utiliza hilos (threads), que son más pesados y requieren más recursos.
Kotlin utiliza corutinas, que son más ligeras y eficientes en términos de recursos.
# Simplicidad y Mantenibilidad:
El manejo de concurrencia en Java puede ser más complejo debido a la necesidad de sincronización explícita.
Kotlin simplifica la concurrencia con corutinas, proporcionando una sintaxis más limpia y fácil de entender.
## Comunicación y Colaboración entre Tareas Concurrentes
**En Java**
La comunicación entre hilos en Java se maneja utilizando constructos como synchronized, wait(), notify(), y notifyAll(). También se pueden utilizar clases del paquete java.util.concurrent para una comunicación más estructurada.

**Ejemplo con wait() y notify():**


![image](https://github.com/jaramirez37/TrabajoConsulta1erBim/assets/73543524/078187b4-2fee-4c21-87f7-f30e7d575b9b)


**En Kotlin**
Kotlin facilita la comunicación entre corutinas usando Channels, que permiten el envío y recepción de mensajes de manera segura y eficiente.

**Ejemplo con Channel:**


![image](https://github.com/jaramirez37/TrabajoConsulta1erBim/assets/73543524/5ab368d4-5cd7-4318-9734-7e57ec72ffd9)

Asi se veria la ejecucion:

![image](https://github.com/jaramirez37/TrabajoConsulta1erBim/assets/73543524/3268ae47-2ea6-4a5b-a7d0-28fd96173da7)

## Manejo de Problemas Comunes en Programación Concurrente
# Data Race Condition
**Java:**
Para evitar condiciones de carrera, Java utiliza el bloque synchronized y la palabra clave volatile.

**Ejemplo:**


![image](https://github.com/jaramirez37/TrabajoConsulta1erBim/assets/73543524/dc353cf1-d60c-4f8a-8287-8af5fb93c673)


**Kotlin:**
Kotlin utiliza corutinas con contextos de sincronización como Mutex.

**Ejemplo:**


![image](https://github.com/jaramirez37/TrabajoConsulta1erBim/assets/73543524/81f87e72-fd69-45ce-b9df-df43402ea81e)


# Deadlock
**Java y Kotlin:**
Evitar deadlocks implica diseñar cuidadosamente el orden en que se adquieren los bloqueos y utilizar técnicas de prevención y detección.

# Livelock
**Java y Kotlin:**
Livelocks pueden ser prevenidos utilizando algoritmos de retroceso exponencial y otras estrategias de recuperación.

# Resource Starvation
**Java:**
Uso de políticas de equidad en la planificación de hilos.

**Kotlin:**
Uso de corutinas con planificación equitativa para asegurar que todas las tareas tengan acceso a los recursos.

# Priority Inversion
**Java:**
Uso de inversores de prioridad como el protocolo de herencia de prioridad.

**Kotlin:**
Mecanismos de corutinas que permiten evitar la inversión de prioridades al controlar la ejecución de tareas de manera equitativa.

## Conclusión
La programación concurrente es un área crucial en el desarrollo de software. Java y Kotlin ofrecen modelos diferentes para manejar la concurrencia, cada uno con sus ventajas y desventajas. Java se basa en hilos, que son poderosos pero más complejos de manejar, mientras que Kotlin utiliza corutinas, que son más ligeras y fáciles de usar. Ambos lenguajes tienen mecanismos para manejar problemas comunes en programación concurrente, como condiciones de carrera, deadlocks, y starvation.
