Se hizo uso del Processing para la realización de la interfaz del proyecto.

Inicialmente se inicializantodas las variables a utilizar en el desarrollo del programa.

**void setup**

Esta función se ejecuta a lo largo de todo el programa y en ella se define el numero de bytes que posee el puerto o arreglo, así como los buffers a usar para poder volcar la información transmitida sobre la pantalla y las grillas sobre las cuales se grafican las señales de los tres sensores analógicos utilizados

**void draw**

Dentro de esta función se pintan sobre la pantalla los elementos correspondientes a los canales digitales usados, además se desapila la información contenida en cada uno de los tres buffers que corresponden a cada analógico, justo cuando el buffer tiene un tamaño mayor o igual a cinco. En caso que la gráfica haya llegado al final de la pantalla, implementando una serie de condicionales se le indica al programa que debe restaurar todas las posiciones al comienzo de la pantalla.

Para lograr que la señal se vea a tiempo real se aplico un buff.clear(), para limpiar el buffer constantemente

**void serialEvent(Serial Port)**

Puede ser considera la función responsable de captar los datos enviados desde el code warrior, ya que en ella se hace uso de switch y diferentes casos que permiten reconocerque byte se esta recibiendo del code warrior para así guardar la información en el correspondiente buffer 