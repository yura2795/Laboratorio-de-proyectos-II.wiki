## Descripción general

Una respuesta fisiológica natural de una persona que miente es el aumento del ritmo respiratorio, de manera que éste constituye una variable de interés en un estudio de poigrafía.

A fin de medir el ritmo respiratorio del individuo sometido al polígrafo, se emplea un sensor de temperatura lineal LM35. El sensor se coloca cerca de los orificios nasales o bucales del sujeto, colocando el sensor en el interior de una mascarilla, de suerte tal que con cada exhalación se produzca un aumento de voltaje por temperatura, mientras que al exhalar el sensor se enfríe parcialmente de manera que se restablezca la salida original de voltaje. 

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/sensor-lm35.jpg)

_Sensor de temperatura LM35_

## Circuito de acondicionamiento
Puesto que el sensor de temperatura produce un voltaje DC de salida, para el acondicionamiento de la señal basta un amplificador en configuración no inversora junto con un filtro pasa bajas para limitar el ancho de banda del circuito.

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/Sensor%20de%20respiraci%C3%B3n.png)

_Circuito de acondicionamiento_

El sensor LM35 produce una salida lineal de voltaje en función de la temperatura con una pendiente de 10 mV/°C. Por ejemplo, a temperatura ambiente de 25 °C la salida del sensor es de 250 mV. Empíricamente, se determinó que la respiración produce una deriva de entre 1°C y 2°C, es decir, la mayor salida de voltaje esperada con cada exhalación ronda los 270 mV. De acuerdo con estas medidas, se escogió un factor de ganancia de 6 V/V. Si se asume una temperatura máxima de 40 °C, a la cual le corresponde una salida de 400 mV, el amplificador tendrá un voltaje de salida comprendido en el rango de 1,5 V y 2,4 V, inferior al límite superior de 3 V impuesto por las características del DEMOQE.

En la práctica, se utilizó un amplificador TL082, con resistencias de 56 kΩ y 10 kΩ para el amplificador no inversor, de forma que la ganancia resulta con un factor de 6,6

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/Ext-2240-455.jpg)

_Diagrama de pines del TL082_

Para limitar el ancho de banda del circuito, se agregó simplemente un filtro pasivo pasa bajas de primer orden a la salida del amplificador no inversor. Al escoger una resistencia de 15 kΩ y un capacitor de 10 nF se obtiene una frecuencia de corte de 994,72 Hz

Con el objetivo de evaluar el funcionamiento del circuito, se realizó un barrido de frecuencias con una entrada sinusoidal de amplitud fija en 200 mV pico. Es importante añadir que a la entrada se añadió un nivel DC para evitar la saturación del amplificador a 0 V durante cada ciclo negativo. A continuación se reconstruye la respuesta en frecuencia del circuito de acondicionamiento.

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/tabla_lm35.png)

_Barrido en frecuencias del circuito de acondicionamiento para sensor de temperatura_

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/Bode_lm35.png)

_Diagrama de Bode de magnitud del circuito del circuito de acondicionamiento para sensor de temperatura_
