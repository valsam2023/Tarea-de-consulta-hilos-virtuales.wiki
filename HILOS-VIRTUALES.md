## Trabajo de consulta
## JAVA VIRTUAL THREADS
### **¿Qué son los Virtual Threads?**
Los hilos virtuales (virtual threads) son una nueva forma de manejar la concurrencia en Java, introducidos de forma estable en Java 21 como parte del Proyecto Loom. A diferencia de los hilos tradicionales (platform threads) que se asignan directamente a un hilo del sistema operativo (OS), los hilos virtuales son ligeros, baratos y manejados completamente por la JVM (Java Virtual Machine), no por el sistema operativo.
Esto significa que se puede crear millones de hilos virtuales sin agotar recursos del sistema, algo impensable con hilos tradicionales.

![image](https://github.com/user-attachments/assets/e877e792-bc0e-4555-b8a0-b784b0953114)


### **Conceptos Fundamentales**
**Carrier Threads vs Virtual Threads:**


Carrier Thread: Es el hilo físico del sistema operativo que realmente ejecuta el código Java. Cuando un hilo virtual necesita ejecutarse, se monta sobre un carrier thread, como si fuese un jinete sobre un caballo.

Virtual Thread: Es un hilo lógico gestionado por la JVM, que puede ser suspendido y reanudado en diferentes carrier threads sin necesidad de intervención del sistema operativo.

![image](https://github.com/user-attachments/assets/5ff2eec7-f710-4c51-8375-e6087ca9307e)


**Bloqueo y escalabilidad**

Uno de los mayores problemas en sistemas multihilo es el bloqueo (espera por recursos como I/O o bases de datos), lo cual reduce la eficiencia si se usan hilos tradicionales, ya que el hilo queda “ocupado” sin hacer nada.

Virtual Threads solucionan esto:

Cuando un virtual thread se bloquea (por ejemplo, esperando una respuesta HTTP), la JVM lo pausa y libera el carrier thread.

Esto evita el desperdicio de recursos y permite que otros hilos virtuales usen ese mismo carrier thread.

Esto da como resultado que: Se puede tener un millón de tareas concurrentes sin saturar el sistema operativo.


**Cambios o extensiones para crear y gestionar Virtual Threads**

**Hilo tradicional**

```
Thread thread = new Thread(() -> {
    // tarea
});
thread.start();
```

**Ahora (hilo virtual):**

```
Thread.startVirtualThread(() -> {
    // tarea
});
```

También se pueden usar executors especializados:

```
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> {
        // tarea
    });
}
```
Esto crea un executor donde cada tarea usa su propio hilo virtual.


**Structured Concurrency (Concurrencia estructurada)**

Es un modelo de organización y control de hilos, su objetivo es hacer que el ciclo de vida de los hilos sea más claro y estructurado, siguiendo el mismo enfoque que los bloques de código: lo que empieza dentro de un bloque debe terminar dentro del mismo.

```
try (var scope = StructuredTaskScope.ShutdownOnFailure()) {
    Future<String> result1 = scope.fork(() -> tarea1());
    Future<String> result2 = scope.fork(() -> tarea2());

    scope.join(); // espera a que terminen
    scope.throwIfFailed(); // lanza si alguna falló

    String combinado = result1.resultNow() + result2.resultNow();
}
```
El manejo de errores, tiempos de espera y cancelaciones es más claro y robusto.



### **Ventajas y Desventajas de los Virtual Threads**


**Ventajas ✅**


![image](https://github.com/user-attachments/assets/d0835d0b-3fbb-4ffd-8759-b14e5259ec30)


**Desventajas  ❌**


![image](https://github.com/user-attachments/assets/0f3ae00e-44bd-4f7f-882e-f5680843f732)



### **Escenarios ideales para usar Virtual Threads**

Servidores web de alto rendimiento (REST APIs, microservicios)

Aplicaciones que manejan muchas conexiones simultáneas (bases de datos, sockets)

Scraping o procesamiento concurrente de URLs

Tareas de entrada/salida intensiva: leer archivos, hacer llamadas HTTP, etc.

Simulaciones con muchas entidades concurrentes (como en juegos o IA)



### **Lenguajes que implementan ideas similares**

![image](https://github.com/user-attachments/assets/85a1cac1-1180-4d37-97bb-23a7edd60653)



### **Mi opinión personal**

En mi opinión, los virtual threads representan una evolución muy necesaria para la programación concurrente en Java, un lenguaje que por mucho tiempo se ha apoyado en hilos tradicionales que eran potentes, pero pesados.

Nos brindan un futuro prometedor debido a las siguientes razones:

Permiten escalar sin reescribir el código en paradigmas complejos como reactivo.

Mantienen el estilo de programación clásico, imperativo, que es más fácil de entender.

Ayudan a Java a competir con lenguajes modernos en áreas como servidores web, microservicios y procesamiento masivo.

Y sobre todo lo que más me gusto de los hilos virtuales es que no obligan a aprender un paradigma completamente nuevo, sino que optimizan el que ya conocemos.
