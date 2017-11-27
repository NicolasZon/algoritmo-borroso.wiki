En la paralelizacion de OMP del algoritmo utilizamos como base el algoritmo secuencial que teníamos inicialmente con pequeñas modificaciones para mejorar el proceso debido a que es el mismo procedimiento.   
La manera en como se utilizó hilos con OMP es usando una función `omp set num threads(n threads)` para la asignación de hilos a utilizar y luego empezamos la paralelización con la sentencia `pragma omp parallel` y su bloque de sentencia donde se corre un ciclo y este llama a el algoritmo blur que tuvo una pequeña modificación en la forma de recorrer el arreglo. 

## Experimentos
Acá van experimentos

## Resultados
Acá van resultados