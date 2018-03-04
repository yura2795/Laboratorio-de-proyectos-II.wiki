Se hizo uso del Processing para la realización de la interfaz del proyecto.

Inicialmente se estableció un tamaño de pantalla para visualizar los resultados de 1000∙850, se declaró la variable Port que consiste en un buffer de 3 celdas para guardar la información del protocolo, mientras que la variable buf será el buffer que contenga la información obtenida directamente del puerto serial  . Además se pintó el fondo de negro se estableció el puerto 1 para recibir los datos por comunicación serial.

**Void Draw**

Este procedimiento creado permite dibujar en la pantalla el resultado guardado en buf, cada vez que el tamaño del bufer sea mayor o igual  80 datos. 

Si la posición en x es menor al borde de la grilla  entonces se procede a pintar usando líneas que unan los puntos, en este caso y tomando en cuenta la posición actual de y, x y las posiciones anteriores de ambas variables. De lo contrario, si nos encontramos en el borde derecho de la grilla, no se pinta y se restablece las posiciones al inicio de la grilla.

****Void serialEvent(Serial Port)****

En esta función se guardan los bytes de información 1 y 2 discriminando la cabecera del protocolo.
