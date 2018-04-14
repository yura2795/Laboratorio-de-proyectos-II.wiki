El protocolo utilizado consta de una cabecera en donde se indican el número de canales analógicos, y de dos bytes de información  por cada dos canales digitales (2 bits) más un canal analógico (12 bits)

En el caso del proyecto actual el protocolo se implemento de la siguiente manera: 

1. 0xFN- Encabezado, para reconocer cuando comienza la comunicación, donde N se corresponde al número de canales a partir de 0 (N=0,1,2...), es decir para tres canales N=2

2. 
![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/protocolo%20(canal1).jpg)

3.
![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/protocolo%20(canal%202).jpg)

4.
![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/protocolo%20(canal%203).jpg)

Donde Di (con i= 1,2,3,4,5 o 6) corresponde a cada canal digital, y Aj (con j=1,2 o 3) corresponde a cada bit del par de byte que constituyen cada uno de los canales anlógicos