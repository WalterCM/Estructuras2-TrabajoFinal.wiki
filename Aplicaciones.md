### Seam carving (Reescalado de Imagen)
Es un algoritmo para cambiar el tamaño de imagen.
Funciona mediante el establecimiento de una serie de costuras (caminos de menor importancia) en una imagen y automáticamente elimina las costuras para reducir tamaño de la imagen o inserta costuras para extenderla. Seam Carving también permite áreas que definen de forma manual en el que los píxeles no se pueden modificar, y cuenta con la capacidad de eliminar objetos completos de fotografías.
El objetivo del algoritmo es para mostrar imágenes sin distorsión en diversos medios de comunicación (teléfonos celulares, PDAs) que utilizan estándares de documentos, como HTML, que ya soporta cambios dinámicos en el diseño de página y el texto, pero no imágenes.
# ![](http://upload.wikimedia.org/wikipedia/commons/thumb/c/cb/Broadway_tower_edit.jpg/320px-Broadway_tower_edit.jpg)
Si intentáramos ajustar la imagen la deformaríamos y si la recortamos tendríamos un peor problema porque perderíamos partes importantes de la costura, como se muestra en las siguientes imágenes.

![](http://upload.wikimedia.org/wikipedia/commons/thumb/e/ef/Broadway_tower_edit_cropped.png/237px-Broadway_tower_edit_cropped.png)                                                                         ![](http://upload.wikimedia.org/wikipedia/commons/thumb/a/a3/Broadway_tower_edit_scale.png/237px-Broadway_tower_edit_scale.png)

Costuras :
Las costuras pueden ser vertical u horizontal. Una costura vertical es un camino de píxeles conectados de arriba a abajo en una imagen con un píxel en cada fila. Una costura horizontal es similar, con la excepción de la conexión de ser de izquierda a derecha. La función de importancia / energía valora un píxel mediante la medición de su contraste con sus píxeles vecinos.

Calculo de Costuras :
Cálculo de la costura consiste en encontrar el camino de coste mínimo de energía desde un extremo de la imagen a otro. Esto se puede hacer a través de algoritmo de Dijkstra , programación dinámica, o cortes de gráfico .

Para este algoritmo utilizaremos la programación dinámica que es un método de programación que almacena los resultados de las sub-cálculos con el fin de simplificar el cálculo de un resultado más compleja. La programación dinámica se utiliza en la costura talla para calcular costuras.

Si el intento de calcular una costura vertical (path) de la energía más bajo, para cada píxel en una fila calculamos la energía del píxel actual más la energía de una de las tres posibles píxeles por encima de ella.

Esto se describe mejor por esta imagen:
![](http://upload.wikimedia.org/wikipedia/commons/1/14/DynamicProgrammingLeastEnergyPathA.png)
![](http://upload.wikimedia.org/wikipedia/commons/8/8d/DynamicProgrammingLeastEnergyPathB.png)
![](http://upload.wikimedia.org/wikipedia/commons/b/b7/DynamicProgrammingLeastEnergyPathC.png)

Lo que vamos a ver básicamente es como de la imagen original
![](http://upload.wikimedia.org/wikipedia/commons/e/e2/BroadwayTowerSeamCarvingA.png)
![](http://upload.wikimedia.org/wikipedia/commons/6/6f/BroadwayTowerSeamCarvingD.png)
![](http://upload.wikimedia.org/wikipedia/commons/3/33/BroadwayTowerSeamCarvingE.png)