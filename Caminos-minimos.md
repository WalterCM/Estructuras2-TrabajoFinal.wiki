Es un problema recurrente en la teoría de los grafos que consiste en encontrar el camino mas corto entre vértices del mismo grafo.

![ejemplo de caminos minimos](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/caminos-minimos/sp1.png)

## Terminología

**Vértices:** Se le llama vértice a cada uno de los nodos del grafo.  
  
**Arista :** Es la conexión entre dos vértices. Estos dos vértices se consideran adyacentes.  

**Camino:** Es una secuencia de vértices conectados.      

**Grafo dirigido:** Es un grafo en el que sus aristas permiten su paso en ambos sentidos.     

**Grafo no dirigido:** Es un grafo en el que sus aristas permiten su paso solo en un sentido.    

## Variaciones del problema:

**Caminos mínimo de una sola fuente:** Esta variación consiste en hallar desde un punto de partida los caminos más cortos hacía los demás vértices.  

**Caminos mínimo de un solo destino:** Esta variación consiste en hallar desde todos los vértices los caminos más cortos hacía un solo vértice.  

**Caminos mínimos de todos los pares:** Esta variación consiste en hallar los caminos más cortos que conecten a todos los vértices entre sí.  

## Algoritmos:

**Algoritmo de Dijkstra.**  
**Algoritmo de Bellman–Ford.**  
Algoritmo de busqueda A*.  
Algoritmo de Floyd–Warshall.   
Algoritmo de Johnson.   
Algoritmo de Viterbi.  

## API

Primero se crea una clase que representa las aristas dirigidas. Tienen como campos de clase, el vértice inicial, el vértice final y el tamaño o peso de la arista.

![API de la arista](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/caminos-minimos/sp_api1.png)

Luego se crea una clase para el grafo de aristas dirigidas; el cual almacenará las aristas en un arreglo de listas.  
Cada índice del arreglo tendrá una lista de aristas que parten desde el vértice que es representado por dicho indice. Por ejemplo, en el indice 0, estarán todas las aristas que parten del vértice 0.

![API del grafo](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/caminos-minimos/sp_api2.png)

El API del propio algoritmo posee un arreglo en donde se guardan las distancias más cortas desde el source hasta todos los vértices.

Además, posee un vector en donde se guardan las aristas que pertenecen al camino más corto hacía cualquier vértice. Es decir; que por cada índice se guardará la arista de la cual provino y que es parte del camino más corto.

![API de caminos cortos](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/caminos-minimos/sp_api3.png)

Aquí un ejemplo de un cliente.

![API de caminos cortos](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/caminos-minimos/sp_api4.png)

Y los resultados se verían así:

![API de caminos cortos](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/caminos-minimos/results.png)