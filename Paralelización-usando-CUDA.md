En la paralelización usando Cuda, para su correcta ejecución en GPU, la implementación es un poco más larga y trabajada. Usamos como base el programa de posix anteriormente mencionado. Lo diferente es que se agregó una reserva de la memoria y una copia de los datos para `host-device` y `device-host`. Se utiliza una sección para identificar cuantos procesadores hay en el `device` por multiprocesador y para balancear de forma correcta las cargas por bloque. Los hilos aumentan en razón igual de cada numero de hilos invocados y a su vez, la identificación de cada hilo está definida por las funciones que trae por defecto Cuda. Además agregamos un par de lineas de código para optimizar el uso de núcleos en el `device`.

## Experimentos
Acá van experimentos

## Resultados
Acá van resultados