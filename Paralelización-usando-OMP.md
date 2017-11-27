En la paralelizacion de OMP del algoritmo utilizamos como base el algoritmo secuencial que teníamos inicialmente con pequeñas modificaciones para mejorar el proceso debido a que es el mismo procedimiento.   
La manera en como se utilizó hilos con OMP es usando una función `omp set num threads(n threads)` para la asignación de hilos a utilizar y luego empezamos la paralelización con la sentencia `pragma omp parallel` y su bloque de sentencia donde se corre un ciclo y este llama a el algoritmo blur que tuvo una pequeña modificación en la forma de recorrer el arreglo. 

## Experimentos
Se utilizó la siguiente configuración para utilizar la librería de OpenMp en el manejo del algoritmo paralelo, el tamaño del kernel como 3, 5, 7, 9, 11, 13 y 15. En cuanto a la asignación de hilos se usaron 2, 4, 6, 8 12 y 16 para cada tamaño del kernel.

## Resultados
Como se puede observar en la siguiente figura comparamos la forma secuencial y la de hilos OMP, se ve a simple vista una mejora en cuanto al tiempo para el algoritmo paralelo. En cuanto a la asignación de dos hilos con OMP el programa mejora respecto al secuencial, luego al asignar 6 o más hilos el programa mejoro en cuanto a la de dos hilos pero se evidencia que al asignar muchos hilos el programa no va a mejorar, ya que la asignación de hilos es un poco costosa.
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/OMP/graficas%20resultados/720OMP.png)

En cuanto a las dos figuras de a continuación, se ve el mismo comportamiento que la figura anterior pero con la diferencia de que a medida que la imagen crece, es decir cuando tiene mas pixeles, los tiempos al ejecutar el efecto blur van aumentar, ya que tienen que hacer más recorridos.\\
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/OMP/graficas%20resultados/1080OMP.png)
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/OMP/graficas%20resultados/4kOMP.png)

En la siguiente figura se observa una mejora exponencial con respecto al algoritmo secuencial hasta 4 hilos, de allí en adelante se nota que el algoritmo mantiene la mejora. También se puede mirar que la imagen que tiene mejor speedup es la de 1080p, seguida de 720p y por ultimo tenemos la de 4k.
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/OMP/graficas%20resultados/speedupk3omp.png)

En las tres figuras siguientes se puede ver que el speedup tiende a ser exponencial hasta los 4 hilos, y en adelante la mejora del speedup se mantiene para los demás hilos.
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/OMP/graficas%20resultados/speedupk7omp.png)
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/OMP/graficas%20resultados/speedupk11omp.png)
![](https://github.com/NicolasZon/algoritmo-borroso/blob/master/OMP/graficas%20resultados/speedupk15omp.png)