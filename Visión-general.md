El polígrafo se encuentra constituido por tres dispositivos: un estetoscopio, un medidor de resistencia galvánica de la piel, y un medidor de ritmo respiratorio.

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/Diagrama%20de%20bloques.png)

Cada uno de los canales de adquisición acondicionan las señales de salida de cada uno de los sensores antes de introducirlas al microprocesador DEMOQE128, que actúa como puente entre el hardware y la interfaz de alto nivel desarrollada en Processing. 

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/500px-DEMOQE128%2BMC9S08QE128.png)

_Módulo de desarrollo DEMOQE128_

En la siguiente figura se muestra el cableado del polígrafo sobre la placa de pruebas, junto con una leyenda para facilitar la comprensión del cableado.

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/WIN_20180411_135020.JPG)

Amarillo: Conexión a fuente de voltaje

Rojo: Fuente de voltaje regulada (5 V)

Negro: Tierra (GND)

Azul: Canal 1 (Sensor de respiración)

Naranja: Canal 2 (Estetoscopio)

Marrón: Canal 3 (Medidor de resistencia galvánica de la piel)

Morado: Voltaje de referencia para comparador (1,56 V)

Blanco: Indicador de nivel de GSR (salida digital)

Verde: Protección contra sobrevoltaje