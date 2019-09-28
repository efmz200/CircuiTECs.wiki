# Lista enlazada 
Para la realización de este proyecto se creó una lista enlazada con doble apuntador al final con el fin de almacenar datos necesarios para el funcionamiento de la aplicación. Se decidió utilizar esta estructura debido a que la cantidad de datos no está definida y ya que la lista se puede ampliar conforme se le agregan datos se decidió que era la mejor opción para el proyecto
La lista está presente en distintas partes del programa por ejemplo:
* Hay una lista que contiene las compuertas conforme se van creando para poder tener una referencia a ellas
* Se utiliza una lista para guardar las entradas que recibe cada compuerta dado que la mayoría de estas recibe 2 o más entradas
* En la interfaz se utilizó una lista para poder guardar la combinación de colores utilizada en una linea para evitar que los colores se repitan
* También se utilizó una lista en la interfaz para poder almacenar las imágenes de las compuertas que se crean en la interfaz con el fin de tener una referencia a dichas imágenes y obtener información de ellas.