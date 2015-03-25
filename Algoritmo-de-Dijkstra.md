El algoritmo de Dijkstra es un algoritmo de caminos minimos propuesto por Edsger Dijkstra en 1959.

El algoritmo de Dijkstra es una variacion del algoritmo generico de caminos minimos y se considera una mejora considerable porque propone los vertices por donde se realiza el metodo de relajacion, reduciendo asi el tiempo de ejecucion y aumentando las posibilidades aplicativas.

## Algoritmo basico:

- Agregue el vertice fuente a una estructura vacia que representara el arbol de caminos minimos..
- Considere vertices en orden creciente de distancia desde s (vertice fuente), es decir vertices que no se encuentren en el arbol de caminos minimo con el mejor valor en dist[].  
- Agregue el vertice al arbol y relaje todas las aristas que apuntan desde ese vertice.

## Ejemplo

En este ejemplo queremos hallar el camino mas corto desde el vertice 0 hasta el vertice 6.

Se empieza desde el vertice 0 y se revisan las aristas que parten desde el vertice, es decir 1, 7, 4.  
![demo1](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo1.png)

Se relajan las aristas que parten desde 0, en este caso simplemente sera una actualizacion de las distancias mas cortas. Ademas, se agregan los vertices al arbol.  
![demo2](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo2.png)

El siguiente vertice del arbol es el 1. Serelajan los vertices y se comparan las distancias.  
![demo3](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo3.png)

El siguiente vertice es el 7. Se encuentran 2 caminos mas cortos y se actualiza.  
![demo4](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo4.png)

Se realiza lo mismo para el 4.  
![demo5](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo5.png)

Ahora solo nos queda preocuparnos por los vertices 5, 2, 3 y 6.

El arbol los ordena por distancia, por lo tanto el siguiente vertice es 5.
Se relajan las aristas que salen del 5 y se actualizan las 2 nuevas distancias y aristas.  
![demo6](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo6.png)

Lo mismo se realiza para el 2.
![demo7](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo7.png)

Y el 3.
![demo8](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo8.png)

Para cuando se llega al vertice objetivo (sink), se habra completado el algoritmo. Se obtiene entonces el arbol de caminos minimos en forma de lista.  
![demo9](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo9.png)

## Implementacion

Hay muchas formas de implementar el algoritmo de Dijkstra en codigo que pueden varian aun mas dependiendo del lenguaje de programacion usado. Para implementarlo en C++, nosotros usamos una cola de prioridad indexada que ordena a las distancias de forma creciente.

![Imagen de implementacion](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/im1.png)

Asi es como se ve la funcion de relajacion dentro del algoritmo.

![Imagen de implementacion](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/im2.png)

## Caracteristicas

- Se usa para problemas en donde los pesos (o distancias) de las aristas no son negativos.
- La velocidad del algoritmo depende de la implementacion de la cola de prioridad (arreglo desordenado, binary heap, d-way heap, Fibonacci heap).