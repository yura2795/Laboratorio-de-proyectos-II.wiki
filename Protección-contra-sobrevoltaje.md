El módulo de desarrollo DEMOQE empleado para el diseño del proyecto solo puede recibir señales de voltaje con 3 V de amplitud máxima. Por otro lado, los circuitos amplificadores implementados en los canales de adquisición del polígrafo son alimentados con un voltaje común de 5 V. Con el objetivo de evitar posibles sobrevoltajes accidentales, que amenazan con estropear el microprocesador, se emplearon varias contramedidas.

# Fuente de voltaje regulada de 5 V

En primer lugar, se añadió un circuito de regulación para suministrar un voltaje fijo de 5 V al resto de los componentes del polígrafo. Esto permite proteger al microcontrolador ante subidas inesperadas de la fuente de voltaje conectada a la línea. La fuente de voltaje regulada se muestra en la figura siguiente.

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/Regulador%20de%20voltaje.png)

_Fuente de voltaje regulada_

El elemento regulador consiste en un integrado equivalente al LM7805. El diodo Schotky protege a la fuente de corrientes inversas. El condensador electrolítico de 10 uF en la entrada filtra la tensión de posibles transitorios y picos indeseables. El capacitor electrolítico de 100 uF a la salida disminuye el voltaje de rizado, a la vez que evita oscilaciones. El capacitor cerámico de 100 nF colocado en paralelo con el capacitor electrolítico de salida permite disminuir la resistencia equivalente en serie de éste último sin alterar significativamente el valor de la capacitancia de salida. Esta técnica reduce la impedancia de salida de la fuente de voltaje regulada.

# Circuitos de protección para canales digitales y analógicos

En segundo lugar, incluso con una fuente de alimentación regulada, el microcontrolador podría recibir señales de voltaje con amplitudes superiores a los 3 V permitidos. Es por ello que a la salida de cada canal de adquisición de los sensores digitales y analógicos, se incorporaron circuitos de protección. 

Por un lado, para la protección contra picos de voltaje provenientes de los canales analógicos, se utilizó el siguiente montaje.

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/Protecci%C3%B3n%20anal%C3%B3gica.png)

_Circuito de protección para canal analógico_

Un integrado quad-package LM324 con amplificadores operacionales single-supply se empleó para añadir tres circuitos de protección para cada canal de adquisición analógico. 

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/amplificador-operacional-lm324.jpg)

_Diagrama de pines del integrado LM324_

La resistencia de salida de 100 Ω actúa como limitador de corriente, y el diodo Zener de 3 V sirve de elemento regulador en paralelo para evitar que la salida del cualquier canal analógico sobrepase la máxima tensión admisible por el DEMOQE.

Por otro lado, para el canal digital se empleó un dispositivo equivalente, empleando un integrado de compuertas NOT 74LS04.

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/SN74LS04.jpg)

_Diagrama de pines del integrado 74ls04_

Las resistencias de 15 kΩ y de 22 kΩ dividen el voltaje de 5 V al nivel de 3 V admisible para el microcontrolador, la resistencia de 100 Ω limita la corriente de entrada excesiva al microcontrolador, y el diodo Zener protege al módulo contra subidas de voltaje.

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/Protecci%C3%B3n%20digital.png)

_Circuito de protección para canal digital_

