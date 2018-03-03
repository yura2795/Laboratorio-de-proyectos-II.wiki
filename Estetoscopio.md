## Descripción general

Un parámetro fisiológico estudiado en un análisis poligráfico es el ritmo cardiaco. En polígrafos comerciales suelen utilizarse dispositivos de electrocardiografía para monitorear el pulso del individuo. Sin embargo, para este proyecto por cuestiones de simplicidad se decidió realizar la medición del ritmo cardiaco por medio de un estetoscopio.  

Puesto que la variable de interés consiste básicamente en el número de pulsaciones por minuto del individuo, se reemplaza la señal electrocardiográfica por una señal fonocardiográfica, cuya circuitería de adquisición es mucho más simple que un ECG. En este caso, el estetoscopio está constituido por un micrófono electret, acompañado de un circuito simple de amplificación.

_Micrófono electret, y modelo equivalente con circuito de polarización_ 

## Señal fonocardiográfica

Antes de proceder con el diseño del circuito de acondicionamiento, fue necesario caracterizar la salida del micrófono para la aplicación utilizada. En este sentido, puesto que se desea la mayor claridad posible en la señal fonocardiográfica, se escogió colocar el micrófono en la superficie de la piel del individuo, justo sobre la vena yugular, a fin de captar la mejor señal acústica posible.

Para que el micrófono pueda funcionar, es necesario montar un pequeño circuito de polarización formado por una resistencia conectada a una fuente de voltaje de 3 V a 10 V, y un capacitor de salida que permite filtrar parte de la componente DC de polarización. En el proyecto, se utilizó una resistencia de 2,2 kΩ y un capacitor de poliéster de 330 nF. Con estos elementos, el micrófono ubicado sin hacer mucha presión sobre el cuello del sujeto produce una señal de 500 mV pico – pico, constituida por una porción AC negativa entre -200 mV y 0 mV, y una sección positiva con un pico máximo ubicado entre los 0 mV y 300 mV. Dicha señal AC, dado el valor del capacitor seleccionado, va acompañada de un nivel DC de 200 mV. Experimentalmente, se corroboró que mientras mayor sea el valor del capacitor utilizado, mayor es el valor de la componente DC de la señal de salida. El condensador empleado se escogió de suerte tal que el nivel DC fuese lo suficientemente alto como para asegurar que la salida fuese unipolar.

_Forma de onda de la señal fonocardiográfica_

De la misma manera, utilizando la operación matemática de transformada rápida de Fourier (FFT), se observó el contenido espectral de la señal para obtener información acerca de las frecuencias de interés. Como puede observarse en la figura, la mayor densidad espectral se ubica en las franjas inferiores a los 30 Hz.

_Espectro frecuencial de la señal fonocardiográfica_
