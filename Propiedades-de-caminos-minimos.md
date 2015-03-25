1. Existe un árbol de caminos mínimos existe en todo grafo.

2. Se puede representar todo árbol de caminos mínimos con dos arreglos; uno de distancias y otro de aristas.  
![Propiedad 2](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/propiedades/repersentation.png)

3. Todos los algoritmos requieren de un metodo de relajacion.  
![Propiedad 2](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/propiedades/relaxation.png)  
![Propiedad 2](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/propiedades/relaxation_code.png)

4. El algoritmo generico de caminos minimos realiza varios pasos desde el vertice fuente hacia adelante, relajando todo los vertices, multiples veces.

5. Antes de iniciar cualquier algoritmo, las distancias deberan ser igualadas a infinito, excepto por la distancia con respecto al mismo vertice, que deberia ser cero.