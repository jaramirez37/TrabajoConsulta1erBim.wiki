## Introducción
La programación concurrente es un paradigma esencial en el desarrollo de software moderno, permitiendo que múltiples tareas se ejecuten simultáneamente. Esto es crucial para aplicaciones que requieren alta disponibilidad y rendimiento, como servidores web, sistemas en tiempo real, y aplicaciones móviles. En este informe, exploraremos los modelos de programación concurrente utilizados en Java y Kotlin, compararemos sus similitudes y diferencias, y discutiremos cómo estos lenguajes manejan la comunicación entre tareas concurrentes y los problemas comunes en la programación concurrente.

## Modelos de Programación Concurrente en Java y Kotlin
## Programación Concurrente en Java
Java utiliza un modelo basado en hilos (threads) para la programación concurrente. Un hilo es una unidad de ejecución dentro de un proceso, y Java proporciona varias formas de crear y manejar hilos.

**Creación y Gestión de Hilos en Java**
En Java, los hilos pueden ser creados extendiendo la clase Thread o implementando la interfaz Runnable.

**Ejemplo:**


`// Extending the Thread class
public class ThreadExample extends Thread {
    public void run() {
        System.out.println("Thread is running");
    }
    
    public static void main(String args[]) {
        ThreadExample t1 = new ThreadExample();
        t1.start();
    }
}

// Implementing the Runnable interface
public class RunnableExample implements Runnable {
    public void run() {
        System.out.println("Runnable is running");
    }
    
    public static void main(String args[]) {
        Thread t1 = new Thread(new RunnableExample());
        t1.start();
    }
}
`


**API de Concurrencia en Java**
Java también proporciona un conjunto robusto de utilidades para manejar la concurrencia a través del paquete java.util.concurrent. Esto incluye clases como ExecutorService, Future, Callable, y más.

**Ejemplo con ExecutorService:**


`import java.util.concurrent.*;

public class ExecutorServiceExample {
    public static void main(String[] args) {
        ExecutorService executor = Executors.newFixedThreadPool(2);
        
        Runnable worker = () -> {
            System.out.println("Task is running");
        };
        
        executor.execute(worker);
        executor.shutdown();
    }
}
`


## Programación Concurrente en Kotlin
Kotlin introduce corutinas como su modelo principal para la programación concurrente. Las corutinas son más ligeras que los hilos y permiten escribir código asíncrono de manera más sencilla y mantenible.

Creación y Gestión de Corutinas en Kotlin
Las corutinas en Kotlin se manejan a través de la biblioteca kotlinx.coroutines, que proporciona funciones como launch, async, y runBlocking.

**Ejemplo:**


`import kotlinx.coroutines.*

fun main() = runBlocking {
    launch {
        println("Coroutine is running")
    }
}
`


**Estructuras de Alto Nivel en Kotlin**
Kotlin ofrece varias estructuras de alto nivel para manejar concurrencia, como Channels para comunicación y Deferred para resultados diferidos.

**Ejemplo con Channels:**


`import kotlinx.coroutines.*
import kotlinx.coroutines.channels.Channel

fun main() = runBlocking {
    val channel = Channel<Int>()
    launch {
        for (x in 1..5) channel.send(x * x)
        channel.close()
    }
    for (y in channel) println(y)
}
`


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


`public class WaitNotifyExample {
    private static final Object lock = new Object();

    public static void main(String[] args) {
        Thread t1 = new Thread(() -> {
            synchronized (lock) {
                try {
                    System.out.println("Thread 1 waiting");
                    lock.wait();
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
                System.out.println("Thread 1 resumed");
            }
        });

        Thread t2 = new Thread(() -> {
            synchronized (lock) {
                System.out.println("Thread 2 notifying");
                lock.notify();
            }
        });

        t1.start();
        t2.start();
    }
}
`


**En Kotlin**
Kotlin facilita la comunicación entre corutinas usando Channels, que permiten el envío y recepción de mensajes de manera segura y eficiente.

**Ejemplo con Channel:**


`import kotlinx.coroutines.*
import kotlinx.coroutines.channels.Channel

fun main() = runBlocking {
    val channel = Channel<Int>()
    launch {
        for (x in 1..5) channel.send(x * x)
        channel.close()
    }
    for (y in channel) println(y)
}
`


## Manejo de Problemas Comunes en Programación Concurrente
# Data Race Condition
**Java:**
Para evitar condiciones de carrera, Java utiliza el bloque synchronized y la palabra clave volatile.

**Ejemplo:**


`public class Counter {
    private volatile int count = 0;

    public synchronized void increment() {
        count++;
    }
    
    public int getCount() {
        return count;
    }
}
`


**Kotlin:**
Kotlin utiliza corutinas con contextos de sincronización como Mutex.

**Ejemplo:**


`import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock

class SafeCounter {
    private val mutex = Mutex()
    private var count = 0

    suspend fun increment() {
        mutex.withLock {
            count++
        }
    }

    suspend fun getCount(): Int {
        return mutex.withLock {
            count
        }
    }
}
`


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
