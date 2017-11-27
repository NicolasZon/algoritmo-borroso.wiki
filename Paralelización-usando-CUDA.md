En la paralelización usando Cuda, para su correcta ejecución en GPU, la implementación es un poco más larga y trabajada. Usamos como base el programa de posix anteriormente mencionado. Lo diferente es que se agregó una reserva de la memoria y una copia de los datos para `host-device` y `device-host`. Se utiliza una sección para identificar cuantos procesadores hay en el `device` por multiprocesador y para balancear de forma correcta las cargas por bloque. Los hilos aumentan en razón igual de cada numero de hilos invocados y a su vez, la identificación de cada hilo está definida por las funciones que trae por defecto Cuda. Además agregamos un par de lineas de código para optimizar el uso de núcleos en el `device`.

## Experimentos
Se utilizó la siguiente configuración en Cuda para probar el manejo del algoritmo paralelo, el tamaño del kernel como 3, 5, 7, 9, 11, 13 y 15. En cuanto a la asignación de hilos se usaron 16, 192, 384,576, 768, 960 y 1152 para cada tamaño del kernel.

## Resultados
En la siguiente figura se pueden ver los resultados de la imagen de 720p. Con un primer análisis de la imagen podemos ver que la cantidad de hilos necesarios para el correcto funcionamiento del algoritmo fueron los múltiplos de 192 que corresponden a los cores de la GPU.
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/OMP/graficas%20resultados/720OMP.png)

Al comparar las dos figuras de a continuación con la anterior se observa que las 3 tienen el mismo comportamiento y que las diferencias se aprecian en el tiempo, el cual aumenta proporcionalmente al tamaño del kernel y al tamaño de imagen. En cuanto a los hilos, se observa una mejora con respecto al tiempo en cuanto más hilos pongamos, pero esta mejora se va haciendo menor y poco detectable, cuando la cantidad de hilos llega a aproximadamente los 1125.
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/OMP/graficas%20resultados/1080OMP.png)
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/OMP/graficas%20resultados/4kOMP.png)

Finalmente se pueden ver los resultados obtenidos del speedup, el cual no fue comparado con un tiempo secuencial, ya que el mismo demoraba mucho en correr, y no se disponía de mucho tiempo para dejar el algoritmo corriendo. Para solventar el problema, se decidió correr el algoritmo con 16 hilos y a partir de ahí hacer las comparaciones necesarias y obtener los resultados que observamos.\\

En la siguiente figura se puede observar que existe una mejora que crece considerablemente hasta los 576 hilos en GPU, y después la mejora es menos considerable.
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/OMP/graficas%20resultados/speedupk3omp.png)

En la figura de a continuación se puede ver que para un kernel de 7 el speedup tiene el mismo comportamiento que el de kernel 3, pero se empieza a notar más la mejora en las imágenes de 4k y 1080p que en la de 720 para cuando los hilos son mas que 576.
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/OMP/graficas%20resultados/speedupk7omp.png)

En la figura siguiente se puede observar un comportamiento sublinear en el speedup cuanto analizamos el kernel de 7, esta imagen tiene el mismo comportamiento que la figura anterior, donde para 720p el speed up es menos favorable.
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/OMP/graficas%20resultados/speedupk11omp.png)

Finalmente, en la siguiente figura se observa un comportamiento mas linear que en las anteriores gráficas de speedup, esto se debe a que el algoritmo es muy eficiente si ejecuta para problemas grandes. Lo anterior se comprueba ya que para la imagen de 720p el speedup esta un por debajo desde 576 hilos en adelante comparado con las otras dos imágenes de 4k y 1080p. 
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/OMP/graficas%20resultados/speedupk15omp.png)