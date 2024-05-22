1. Introducción
La programación concurrente permite ejecutar múltiples tareas al mismo tiempo, lo que es crucial para mejorar el rendimiento y la capacidad de respuesta de las aplicaciones. Tanto Java como Kotlin ofrecen diferentes modelos para manejar la concurrencia, lo cual será explorado en este proyecto.

2. Modelos de Programación Concurrente en Kotlin y Java
Java:

java
Copy code
public class ThreadExample extends Thread {
    public void run() {
        System.out.println("Thread is running");
    }
    
    public static void main(String args[]) {
        ThreadExample t1 = new ThreadExample();
        t1.start();
    }
}
Kotlin:

kotlin
Copy code
import kotlinx.coroutines.*

fun main() = runBlocking {
    launch {
        println("Coroutine is running")
    }
}
3. Comunicación y Colaboración entre Tareas Concurrentes
Java:

java
Copy code
public class SynchronizedExample {
    private int count = 0;

    public synchronized void increment() {
        count++;
    }

    public static void main(String[] args) throws InterruptedException {
        SynchronizedExample example = new SynchronizedExample();
        Thread t1 = new Thread(example::increment);
        Thread t2 = new Thread(example::increment);
        t1.start();
        t2.start();
        t1.join();
        t2.join();
        System.out.println(example.count);
    }
}
Kotlin:

kotlin
Copy code
import kotlinx.coroutines.*
import kotlinx.coroutines.channels.Channel

fun main() = runBlocking {
    val channel = Channel<Int>()
    launch {
        for (x in 1..5) channel.send(x * x)
        channel.close()
    }
    for (y in channel) println(y)
}
4. Manejo de Problemas Comunes en Programación Concurrente
Condiciones de Carrera:
Java:

java
Copy code
public class Counter {
    private int count = 0;
    
    public synchronized void increment() {
        count++;
    }
    
    public synchronized int getCount() {
        return count;
    }
}
Kotlin:

kotlin
Copy code
import kotlinx.coroutines.sync.Mutex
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
