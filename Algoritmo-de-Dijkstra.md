El algoritmo de Dijkstra es un algoritmo de caminos minimos propuesto por Edsgerr Dijkstra en 1959.

El algoritmo de Dijkstra es una variacion del algoritmo generico de caminos minimos y se considera una mejora considerable porque propone los vertices por donde se realiza el metodo de relajacion, reduciendo asi el tiempo de ejecucion y aumentando las posibilidades aplicativas.

Algoritmo basico:

- Comience con una estructura vacia que representara el arbol de caminos minimos.
- Considere vertices en orden creciente de distancia desde s (vertice fuente), es decir vertices que no se encuentren en el arbol de caminos minimo con el mejor valor en dist[].  
- Agregue el vertice al arbol y relaje todas las aristas que apuntan desde ese vertice.

![demo1](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo1.png)

![demo2](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo2.png)

![demo3](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo3.png)

![demo4](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo4.png)

![demo5](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo5.png)

![demo6](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo6.png)

![demo7](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo7.png)

![demo8](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo8.png)

![demo9](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/dijkstra/demo9.png)