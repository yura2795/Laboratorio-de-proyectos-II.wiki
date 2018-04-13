El polígrafo se encuentra constituido por tres dispositivos: un estetoscopio, un medidor de resistencia galvánica de la piel, y un medidor de ritmo respiratorio.

(diagrama de bloques)

Cada uno de los canales de adquisición acondicionan las señales de salida de cada uno de los sensores antes de introducirlas al microprocesador DEMOQE128, que actúa como puente entre el hardware y la interfaz de alto nivel desarrollada en Processing. 

 (foto demoqe)

En la siguiente figura se muestra el cableado del polígrafo sobre la placa de pruebas, junto con una leyenda para facilitar la comprensión del cableado.

(Foto protoboard) 

Amarillo: Conexión a fuente de voltaje

Rojo: Fuente de voltaje regulada (5 V)

Negro: Tierra (GND)

Azul: Canal 1 (Sensor de respiración)

Naranja: Canal 2 (Estetoscopio)

Marrón: Canal 3 (Medidor de resistencia galvánica de la piel)

Morado: Voltaje de referencia para comparador (1,56 V)

Blanco: Indicador de nivel de GSR (salida digital)

Verde: Protección contra sobrevoltaje