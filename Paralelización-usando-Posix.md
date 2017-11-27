En la versión paralela del algoritmo en posix, en el código se utiliza una cola donde se almacenan todas tareas que van a realizar cada uno de los hilos, a los hilos se les da su tarea como una función. Con el uso de la cola se miden los tiempos de cada hilo, independientemente de la imagen y los pixeles que hayan promediado, luego de eso se utiliza una unión para medir la consolidación de los hilos.

La cola se encarga de almacenar los distintos puntos que no se han calculado, con el fin de que los hilos vayan requiriendo cada objeto de la cola para que se vayan llenando de información. Entonces se accede a la información cuando se hace una petición, se utiliza el tipo semáforo para evitar que los hilos se vayan a ejecutar antes de tiempo, finalmente se realiza el cálculo del promedio del punto y almacena la información en un contador.

## Experimentos
Acá van experimentos

## Resultados

![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/hilos2/graficas%20resultados/posix720.png)

![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/hilos2/graficas%20resultados/posix1080.png)

![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/hilos2/graficas%20resultados/posix4k.png)