Se hizo uso del Processing para la realización de la interfaz del proyecto. Esta interfaz permite observar a tiempo real las señales analógicas proveniente de los tres sensores utilizados para el  polígrafo:  

* Sensor de temperatura: para medir la respiración de la persona entrevistada
* Micrófono: utilizado para crear una especie de estetoscopio que permita visualizar las pulsaciones por minutos de una persona, y según la cantidad de picos detectados en un tiempo finito determinar si la persona esta o no mintiendo
* Medidor de resistencia galvánica de la piel: aumenta su resistencia si la persona suda por nervios disminuyendo así el voltaje

Además, la interfaz también muestra los resultados obtenidos a partir de la de codificación de los sensores digitales. Indica la respuesta del entrevistado ante cierta pregunta o si el programa se encuentra en espera con un circulo en la parte inferior derecha que cambia de color según sea el caso y de un cuadrado en la esquina inferior derecha que titila de color rojo, si la persona suda por nervios y se envía un 0 de la salida del comparador empleado en el GSR.

![Interfaz del polígrafo](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/Interfaz.png)

Haciendo un análisis más a detalle de cada una de las funciones utilizadas para la realización de la interfaz. Inicialmente se inicializan todas las variables a utilizar en el desarrollo del programa.

**void setup**

Esta función se ejecuta a lo largo de todo el programa y en ella se define el numero de bytes que posee el puerto o arreglo, así como los buffers a usar para poder volcar la información transmitida sobre la pantalla y las grillas sobre las cuales se grafican las señales de los tres sensores analógicos utilizados

**void draw**

Dentro de esta función se pintan sobre la pantalla los elementos correspondientes a los canales digitales usados, además se desapila la información contenida en cada uno de los tres buffers que corresponden a cada analógico, justo cuando el buffer tiene un tamaño mayor o igual a cinco. En caso que la gráfica haya llegado al final de la pantalla, implementando una serie de condicionales se le indica al programa que debe restaurar todas las posiciones al comienzo de la pantalla.

Para lograr que la señal se vea a tiempo real se aplico un buff.clear(), para limpiar el buffer constantemente

**void serialEvent(Serial Port)**

Puede ser considera la función responsable de captar los datos enviados desde el code warrior, ya que en ella se hace uso de switch y diferentes casos que permiten reconocer que byte se esta recibiendo  para así guardar la información en el correspondiente buffer. 

Si se lee del puerto la cabecera correspondiente (en este caso -14), se toman los siguientes seis bytes de información que contienen la información de los canales analógicos y digitales, para lograr esto se hace uso de una máquina de estados, con siete estados en total. Dentro de este switch se hace un llamado a funciones que decodifican la información enviada  de distintas maneras, dependiendo de si la información recibida se corresponde a un canal digital o a cada uno de los tres canales analógicos que transmiten la información captada por los sensores utilizados de diferente grado de sensibilidad cada uno.

**void grid()**

Se crearon tres funciones similares que permiten graficar sobre la pantalla de la interfaz, las grillas con sus respectivas escalas, sobre las se vuelca la información de cada buffer.

A continuación se encuentra un link con el código completo realizado para la interfaz:

[interfaz del polígrafo (código)](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/SOFTWARE/Processing/interfaz_0904/interfaz_0904.pde)   