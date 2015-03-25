1. Existe un árbol de caminos mínimos en todo grafo.

2. Se puede representar todo árbol de caminos mínimos con dos arreglos; uno de distancias y otro de aristas.  
![Propiedad 2](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/propiedades/repersentation.png)

3. Todos los algoritmos requieren de un método de relajación.  
![Propiedad 2](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/propiedades/relaxation.png)  
![Propiedad 2](https://github.com/WalterCM/Estructuras2-TrabajoFinal/blob/master/Wiki/Images/propiedades/relaxation_code.png)

4. El algoritmo genérico de caminos mínimos realiza varios pasos desde el vértice fuente hacia adelante, relajando los vertices hasta que las condiciones necesarias se hayan satisfecho.

5. Antes de iniciar cualquier algoritmo, las distancias deberán ser igualadas a infinito; excepto por la distancia con respecto al mismo vértice, que debería ser cero.