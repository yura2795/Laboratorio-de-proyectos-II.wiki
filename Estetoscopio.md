## Descripción general

Un parámetro fisiológico estudiado en un análisis poligráfico es el ritmo cardiaco. En polígrafos comerciales suelen utilizarse dispositivos de electrocardiografía para monitorear el pulso del individuo. Sin embargo, para este proyecto por cuestiones de simplicidad se decidió realizar la medición del ritmo cardiaco por medio de un estetoscopio.  

Puesto que la variable de interés consiste básicamente en el número de pulsaciones por minuto del individuo, se reemplaza la señal electrocardiográfica por una señal fonocardiográfica, cuya circuitería de adquisición es mucho más simple que un ECG. En este caso, el estetoscopio está constituido por un micrófono electret, acompañado de un circuito simple de amplificación.

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/220px-Electret_condenser_microphone_schematic.png)

_Circuito equivalente del micrófono electret_

## Señal fonocardiográfica

Antes de proceder con el diseño del circuito de acondicionamiento, fue necesario caracterizar la salida del micrófono para la aplicación utilizada. En este sentido, puesto que se desea la mayor claridad posible en la señal fonocardiográfica, se escogió colocar el micrófono en la superficie de la piel del individuo, justo sobre la vena yugular, a fin de captar la mejor señal acústica posible.

Para que el micrófono pueda funcionar, es necesario montar un pequeño circuito de polarización formado por una resistencia conectada a una fuente de voltaje de 3 V a 10 V, y un capacitor de salida que permite filtrar parte de la componente DC de polarización. En el proyecto, se utilizó una resistencia de 2,2 kΩ y un capacitor electrolítico de 10 uF. Con estos elementos, el micrófono ubicado sin hacer mucha presión sobre el cuello del sujeto produce una señal de 500 mV pico – pico, constituida por una porción AC negativa entre -200 mV y 0 mV, y una sección positiva con un pico máximo ubicado entre los 0 mV y 300 mV. 

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/WIN_20180302_085941.JPG)

_Forma de onda de la señal fonocardiográfica_

De la misma manera, utilizando la operación matemática de transformada rápida de Fourier (FFT), se observó el contenido espectral de la señal para obtener información acerca de las frecuencias de interés. Como puede observarse en la figura, la mayor densidad espectral se ubica en las franjas inferiores a los 30 Hz.

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/WIN_20180302_085702.JPG)

_Espectro de la señal fonocardiográfica_

## Circuito de acondicionamiento

Si bien es cierto que el micrófono electret permite obtener una señal clara que permite caracterizar el ritmo cardíaco, el voltaje de salida debe ser acondicionado antes de ser digitalizado. Ahora bien, para poder introducir la señal del micrófono al microcontrolador, la señal de voltaje debe ser unipolar. En este sentido, para convertir el voltaje del electret en una señal sin componentes negativas, así como también amplificarla y limitar su ancho de banda, se diseñó el siguiente circuito:

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/Electret.png)

_Circuito de acondicionamiento para micrófono electret_

Puesto que una función fundamental del canal de acondicionamiento consiste en la polarización de la señal con un nivel DC, y que además en el proyecto solo se empleó una alimentación entre 0 V y 5 V, es conveniente utilizar un amplificador single supply, de forma tal que se escogió uno de los amplificadores operacionales disponibles en el integrado LM324.

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/amplificador-operacional-lm324.jpg)

_Diagrama de pines del integrado LM324_

La fuente de voltaje del circuito consiste en la salida del micrófono electret. Éste debe ser polarizado para su funcionamiento, por lo que es colocado a la fuente de alimentación de 5 V con una resistencia de 2,2 kΩ. Para suprimir el voltaje DC de polarización, se agrega un capacitor electrolítico de 10 uF. 

Luego, se utiliza un divisor de voltaje con resistencias de 10 kΩ y 22 kΩ para producir un nivel DC de 1,56 V a partir de la fuente de alimentación. Nótese que la resistencia equivalente conformada por el paralelo de ambas resistencias, junto con el capacitor de 10 uF forman un primer filtro pasa-altas con una frecuencia de corte de 2,31 Hz. 

El circuito amplificador consiste en un filtro activo de ganancia 6,1. Para el factor de ganancia se escogieron resistencias de 510 kΩ y 100 kΩ. A cada resistencia, se le asocian capacitores de 330 pF y 100 uF para producir unas frecuencias de corte de 945,66 Hz y 0,016 Hz respectivamente. Es importante añadir que la ganancia resultante también se ve afectada por el divisor de voltaje para la polarización de la salida, pues la señal AC del micrófono se ve dividida por el mismo factor.

A continuación, se muestran los resultados del barrido de frecuencias realizado al circuito para verificar su funcionamiento.

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/tabla_electret.png)

_Barrido en frecuencias del circuito de acondicionamiento del micrófono electret_

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/Bode_electret.png)

_Diagrama de Bode de magnitud del circuito de acondicionamiento del micrófono electret_