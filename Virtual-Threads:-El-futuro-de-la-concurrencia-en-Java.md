¿Qué son los Virtual Threads?
Los Virtual Threads son un tipo de hilo introducido en Java a partir de JDK 19 (como preview) y estabilizados en JDK 21. A diferencia de los hilos tradicionales, se ejecutan sobre un número reducido de carrier threads (hilos del sistema operativo), y son gestionados directamente por la JVM. Esta arquitectura permite crear y manejar miles o millones de hilos de forma eficiente, con un impacto mínimo en el rendimiento del sistema.

🧠 Conceptos fundamentales
Carrier Threads
Un Carrier Thread (también conocido como platform thread) es un hilo tradicional del sistema operativo. Java ha dependido históricamente de estos hilos para ejecutar tareas concurrentes. Sin embargo, este enfoque es costoso, ya que cada hilo consume una gran cantidad de recursos.

Características:

Controlado por el sistema operativo.

Alto consumo de memoria (~1 MB por hilo).

Cambio de contexto lento entre hilos.

Escalabilidad limitada por la capacidad del sistema.

Virtual Threads
Un Virtual Thread es un nuevo tipo de hilo gestionado por la JVM, introducido como parte del Project Loom. Estos hilos son livianos y se ejecutan sobre carrier threads, pero la JVM se encarga de programarlos, pausarlos y reanudarlos de forma cooperativa, sin intervención del sistema operativo.

Características:

Controlado por la JVM.

Muy bajo consumo de memoria (~kilobytes por hilo).

Permiten ejecutar millones de hilos simultáneamente.

Son ideales para operaciones con alta latencia o I/O intensivo.

Bloqueo y Escalabilidad
En los hilos tradicionales, una operación bloqueante (como leer un archivo o esperar una respuesta de red) congela el hilo y retiene recursos del sistema. En cambio, los virtual threads permiten bloqueos no costosos, ya que la JVM los gestiona de forma cooperativa y puede reasignar el carrier thread sin bloquear recursos del sistema operativo.

Cambios y Extensiones en Java
Para integrar esta nueva arquitectura, Java ha incorporado nuevas API y mejoras:

Thread.ofVirtual().start(...) — Para crear virtual threads fácilmente.

Executors.newVirtualThreadPerTaskExecutor() — Para ejecutar múltiples tareas concurrentes con virtual threads.

Adaptaciones en APIs tradicionales para ser thread-friendly y compatibles con este modelo.

🧩 Structured Concurrency
Structured Concurrency es un paradigma de programación que organiza la vida de los hilos como si fueran bloques de código anidados. Esto significa que si una función inicia varios hilos, todos deben terminar dentro del mismo bloque antes de continuar.

¿Por qué es útil?
Evita que queden hilos huérfanos ejecutándose en segundo plano.

Mejora la legibilidad del código concurrente.

Permite controlar mejor los errores y excepciones.

Hace que el ciclo de vida de los hilos sea más predecible y seguro.

Structured Concurrency se apoya en clases como StructuredTaskScope, que permiten agrupar tareas, esperar su finalización y gestionar fallos en grupo.

✅ Ventajas y Desventajas de usar Virtual Threads
Ventajas
Bajo consumo de memoria.

Escalabilidad masiva: millones de hilos posibles.

Código más sencillo con estilo imperativo, pero rendimiento de programación asíncrona.

Ideal para tareas de I/O, como servidores web, clientes HTTP, conexiones a base de datos, etc.

Desventajas
Algunas bibliotecas aún no están adaptadas para virtual threads.

No es adecuado para tareas que requieren control fino sobre el sistema operativo.

Aún en evolución, puede presentar cambios en versiones futuras.

🎯 Casos de uso ideales
Servidores web de alto rendimiento (como microservicios).

Aplicaciones que manejan muchas peticiones pequeñas o simultáneas.

Sistemas que requieren alta concurrencia con operaciones ligeras.

Programas donde el rendimiento de I/O es más importante que el uso intensivo de CPU.