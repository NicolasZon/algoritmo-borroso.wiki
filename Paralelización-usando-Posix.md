En la versión paralela del algoritmo en posix, en el código se utiliza una cola donde se almacenan todas tareas que van a realizar cada uno de los hilos, a los hilos se les da su tarea como una función. Con el uso de la cola se miden los tiempos de cada hilo, independientemente de la imagen y los pixeles que hayan promediado, luego de eso se utiliza una unión para medir la consolidación de los hilos.

La cola se encarga de almacenar los distintos puntos que no se han calculado, con el fin de que los hilos vayan requiriendo cada objeto de la cola para que se vayan llenando de información. Entonces se accede a la información cuando se hace una petición, se utiliza el tipo semáforo para evitar que los hilos se vayan a ejecutar antes de tiempo, finalmente se realiza el cálculo del promedio del punto y almacena la información en un contador.

## Experimentos
Se definió el tamaño del kernel como 3, 5, 7, 9, 11, 13 y 15, esto quiere decir el kernel con el cual se aplica el efecto borro a la imagen en cada iteración. En cuanto a la parte paralela en hilos posix se utilizó la siguiente configuración 2, 4, 6, 8 12 y 16 hilos para cada tamaño del kernel.

## Resultados
En la siguiente figura se pueden ver los resultados de la imagen de 720p, se puede analizar que cuanto mayor sea el número de kernel, más tiempo tarda el algoritmo en completar su ejecución. A su vez, es claro que entre más hilos se gasta menos tiempo en ello, pero a medida que los hilos crecen, la mejora es casi imperceptible debido a que la asignación de hilos demora el proceso. 

![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/hilos2/graficas%20resultados/posix720.png)

En los resultados obtenidos con las imágenes de 1080p y 4k se observa que el tiempo de ejecución tiene una mejora en la versión con hilos con respecto a la versión secuencial, ya que al correr los hilos es mucho menor el tiempo para la imágenes más grandes, aunque al asignar demasiados hilos la mejora no se nota por lo explicado anteriormente.

![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/hilos2/graficas%20resultados/posix1080.png)

![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/hilos2/graficas%20resultados/posix4k.png)

En las siguientes 3 figuras se observa el speedup entre el programa secuencial y el de hilos en posix para las imágenes de 720p, 1080p y 4k. El algoritmo mejora de forma superlinear hasta los 4-6 hilos, pero cuando agregamos más hilos el programa mantiene la mejora, incluso llegando a decaer un poco la mejora con respecto al 
anterior hilo y luego volviendo a mejorar pero manteniendo el mismo comportamiento.

![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/hilos2/graficas%20resultados/speedupk3posix.png)
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/hilos2/graficas%20resultados/speedupk7posix.png)
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/hilos2/graficas%20resultados/speedupk15posix.png)

En la siguiente figura observamos el speed para una imagen de 4k con kernels diferentes (3,7,15), hay una mejora de forma superlinear hasta 4 hilos, de allí en adelante la mejora se mantiene para el kernel de 15 pero decae un poco para los kernel 3 y 7.

![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/hilos2/graficas%20resultados/speedup4kposix.png)