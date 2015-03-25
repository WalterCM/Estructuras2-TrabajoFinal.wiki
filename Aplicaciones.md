
Las aplicaciones de los algoritmos de caminos minimos son muy diversas y de gran importancia en distintas áreas del conocimiento. 
A continuación vamos a presentar algunas de ellas.

## Seam carving (Reescalado de Imagen)
Es un algoritmo para cambiar el tamaño de imagen.                   
Funciona mediante el establecimiento de una serie de costuras (caminos de menor importancia) en una imagen y automáticamente elimina las costuras para reducir tamaño de la imagen o inserta costuras para extenderla. Seam Carving también permite áreas que definen de forma manual en el que los píxeles no se pueden modificar, y cuenta con la capacidad de eliminar objetos completos de fotografías.
El objetivo del algoritmo es para mostrar imágenes sin distorsión en diversos medios de comunicación (teléfonos celulares, PDAs) que utilizan estándares de documentos, como HTML, que ya soporta cambios dinámicos en el diseño de página y el texto, pero no imágenes.
# ![](http://upload.wikimedia.org/wikipedia/commons/thumb/c/cb/Broadway_tower_edit.jpg/320px-Broadway_tower_edit.jpg)
Si intentáramos ajustar la imagen la deformaríamos y si la recortamos tendríamos un peor problema porque perderíamos partes importantes de la costura, como se muestra en las siguientes imágenes.

![](http://upload.wikimedia.org/wikipedia/commons/thumb/e/ef/Broadway_tower_edit_cropped.png/237px-Broadway_tower_edit_cropped.png)                                                                         ![](http://upload.wikimedia.org/wikipedia/commons/thumb/a/a3/Broadway_tower_edit_scale.png/237px-Broadway_tower_edit_scale.png)

**Costuras :**
Las costuras pueden ser vertical u horizontal. Una costura vertical es un camino de píxeles conectados de arriba a abajo en una imagen con un píxel en cada fila. Una costura horizontal es similar, con la excepción de la conexión de ser de izquierda a derecha. La función de importancia / energía valora un píxel mediante la medición de su contraste con sus píxeles vecinos.

**Calculo de Costuras :**
Cálculo de la costura consiste en encontrar el camino de coste mínimo de energía desde un extremo de la imagen a otro. Esto se puede hacer a través de algoritmo de Dijkstra , programación dinámica, o cortes de gráfico .

Para este algoritmo utilizaremos la programación dinámica que es un método de programación que almacena los resultados de las sub-cálculos con el fin de simplificar el cálculo de un resultado más compleja. La programación dinámica se utiliza en la costura talla para calcular costuras.

Si al intento de calcular una costura vertical de la energía más bajo, para cada píxel en una fila calculamos la energía del píxel actual más la energía de una de los tres posibles píxeles por encima de ella.

Esto se describe mejor por esta imagen:
![](http://upload.wikimedia.org/wikipedia/commons/1/14/DynamicProgrammingLeastEnergyPathA.png)
![](http://upload.wikimedia.org/wikipedia/commons/8/8d/DynamicProgrammingLeastEnergyPathB.png)
![](http://upload.wikimedia.org/wikipedia/commons/b/b7/DynamicProgrammingLeastEnergyPathC.png)

A continuación los resultados del algoritmo:

![](http://upload.wikimedia.org/wikipedia/commons/e/e2/BroadwayTowerSeamCarvingA.png)
![](http://upload.wikimedia.org/wikipedia/commons/6/6f/BroadwayTowerSeamCarvingD.png)
![](http://upload.wikimedia.org/wikipedia/commons/3/33/BroadwayTowerSeamCarvingE.png)

## La planificación del transporte 

La planificación del transporte, está involucrado en la evaluación, diseño y la ubicación de instalaciones del transporte (generalmente calles , carreteras , carriles para bicicletas y transporte público líneas).
![](http://www.elcorreo.com/RC/201009/14/Media/red-basica-p--647x489.jpg)
**Google Maps:**
En el caso de Google maps hay una aplicación consistente en calcular el camino más corto entre dos nodos. Cuando uno intenta buscar opciones en Google maps para ir de un sitio a otro, eso es en esencia un problema de teoría de grafos que en el caso fundamental está resuelto por el algoritmo de Dijkstra. Este algoritmo, también denominado de caminos mínimos, permite determinar el camino más corto dado un vértice origen al resto de vértices en un grafo con pesos en cada arista.

La imagen muestra el resultado de la ruta, conduciendo por el centro de la ciudad. En este resultado se han tenido en cuenta las vías rápidas y el sentido de circulación de las calles.

![](http://arodriguez.blogs.upv.es/files/2008/07/Driving_GoogleMaps.jpg)
La siguiente imagen muestra el resultado para el mismo conjunto de puntos de paso pero caminando. Todas las calles son de doble dirección.
![](http://arodriguez.blogs.upv.es/files/2008/07/Walking_GoogleMaps.jpg)

## Navegación del Robot

Navegación del robot significa la capacidad del robot para determinar su propia posición en su marco de referencia y luego planificar un camino hacia alguna localización meta. Para navegar en su entorno, el robot o cualquier otro dispositivo de movilidad requieren la representación, es decir, un mapa del entorno y la capacidad de interpretar esa representación.
Se presenta un algoritmo para la planeación y optimización de rutas en un robot móvil. Este algoritmo se desarrolló utilizando una técnica basada en el algoritmo de Dijkstra para la planeación de rutas y el algoritmo de localización de Montecarlo (Montecarlo Localization ó MCL) para optimizar la ruta.
Para poder modelar el comportamiento de este algoritmo: Dijkstra-Montecarlo, se construye el ambiente por el cual el Robot tendrá que navegar. En éste laberinto, el robot navegará desde el inicio (nodo 1) hasta alcanzar la meta (en este caso el nodo 25).

![](https://lh4.googleusercontent.com/-rXzkRRfxChM/VRIDg6BjSYI/AAAAAAAAACY/G_BD-r_XYY4/w396-h200-no/Dibujo.jpg)  ![](http://www.zappablamma.com/zb/wp-content/uploads/2010/06/DO-THE-ROBOT-editd-sm.jpg)

Se muestran las paredes (líneas solidas), mientras que las puertas por donde el Robot puede navegar hasta encontrar su objetivo se muestra mediante las líneas punteadas. Para encontrar el camino más corto dentro del laberinto, se utilizara el algoritmo de Dijkstra y la teoría de grafos. A continuación se muestra el camino que siguió el robot navegando en el laberinto.

![](https://lh5.googleusercontent.com/-uuXbJjCistI/VRIHxEck1EI/AAAAAAAAADM/mNQRrj5SxM4/w294-h587-no/Dibujo.jpg)

En el caso la ruta más corta es; 1,2,7,8,13,12,17,18,23,24,25 . Una vez obtenida se traza la trayectoria por la cual navegara el Robot. 
![](https://lh4.googleusercontent.com/-iotGRZix2fA/VRIH1_U_JZI/AAAAAAAAADU/VPghVpUuZPQ/w381-h211-no/Dibujo.jpg)

Simulación de la navegación del Robot en una ruta establecida mediante Localización Monte Carlo.

Monte Carlo Localization (MCL): es un algoritmo para robots. El cual usa un mapa del entorno, este algoritmo estima la posición y la orientación de un robot a medida que se mueve y detecta el medio ambiente.

## Enrutamiento

Es la función de buscar un camino entre todos los posibles en una red de paquetes cuyas topologías poseen una gran conectividad. 

**Mejor Ruta:** Entendemos por mejor ruta aquella que cumple las siguientes condiciones:

Consigue mantener acotado el retardo entre pares de nodos de la red.

Consigue ofrecer altas cadencias efectivas independientemente del retardo medio de tránsito.

Permite ofrecer el menor costo.

El criterio más sencillo es elegir el camino más corto, es decir la ruta que pasa por el menor número de nodos. Una generalización de este criterio es el de “coste mínimo”. 

**Enrutamiento adaptivo con algoritmos distribuidos**

El encaminamiento mediante algoritmos distribuidos constituye el prototipo de modelo de encaminamiento adaptativo. Los algoritmos se ejecutan en los nodos de la red con los últimos datos que han recibido sobre su estado y convergen rápidamente optimizando sus nuevas rutas.

Existen dos tipos principales de algoritmos de encaminamiento adaptativo distribuido:

**Algoritmos por “vector de distancias”**

Estos métodos utilizan el algoritmo de Bellman-Ford. Busca la ruta de menor coste por el método de búsqueda indirecta. El vector de distancias asociado al nodo de una red, es un paquete de control que contiene la distancia a los nodos de la red conocidos hasta el momento.
Cada nodo envía a sus vecinos las distancias que conoce a través de este paquete. Los nodos vecinos examinan esta información y la comparan con la que ya tienen, actualizando su tabla de encaminamiento.

Ejemplos de protocolos por vector de distancias: RIP, IGRP.

**Algoritmos de “estado de enlace”**

Este tipo de encaminamiento se basa en que cada nodo llegue a conocer la topología de la red y los costes (retardos) asociados a los enlaces, para que a partir de estos datos, pueda obtener el árbol y la tabla de encaminamiento tras aplicar el algoritmo de coste mínimo (algoritmo de Dijkstra) al grafo de la red.

Los protocolos estado de enlace incluyen OSPF e IS-IS.




