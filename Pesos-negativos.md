## Inconvenientes

El algoritmo de Dijkstra requiere que las aristas no tengan pesos negativos. Esto se debe a que el algoritmo obvia los caminos que hasta el siguiente nivel son los mas largos.

![esquema1](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/pesos-negativos/esquema1.png)

Otro problema que uno podria encontrar estudiando los grafos con pesos negativos son ciclos con pesos negativos.

![](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/pesos-negativos/restricciones.png)

## Algoritmo de Bellman-Ford

Este es un algoritmo antiguo que es ligeramente mas especifico que el algoritmo generico de caminos minimos.
Siendo V la cantidad de vertices, 

- Inicializa las distancias desde la fuente a infinito, excepto por la distancia con el mismo vertice que deberia ser 0.  
- Repite V veces: Relaja cada arista.

## Encontrando un ciclo negativo

**Observacion:** Si hay un ciclo negativo, el algoritmo de Bellman-Ford se queda atrapado en un loop infinito, actualizando distancias y aristas infinitamente.

**Proposicion:** Si un vertice v es actualizado en la fase v, entonces existe un ciclo negativo.