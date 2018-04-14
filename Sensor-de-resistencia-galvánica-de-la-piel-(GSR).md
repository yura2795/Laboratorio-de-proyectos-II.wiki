## Descripción general 

Otra reacción fisiológica común derivada de la acción de mentir consiste en el aumento de la sudoración, debido a las alteraciones del ritmo respiratorio y cardíaco. El sudor provoca, a su vez, un descenso en la resistencia galvánica de la piel, de manera que el nivel de conductividad eléctrica dermal puede utilizarse como un parámetro de análisis en estudios de poligrafía. 

## Circuito de acondicionamiento

Para medir la resistencia eléctrica de la piel, se empleó el circuito mostrado en la figura.

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/GSR.png)

_Circuito de acondicionamiento_

El medidor de sudoración consiste básicamente en un divisor de voltaje colocado en la entrada de uno de los amplificadores operacionales del TL082 configurado como seguidor de voltaje no inversor. 

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/tl082-integrado-amplificador-dual-alto-ancho-de-banda-D_NQ_NP_682315-MLV25199433395_112016-F.jpg)

_Diagrama de pines del TL082_

En la rama inferior del divisor de voltaje, en paralelo con una de las resistencias, se conectan dos electrodos sobre los cuales el individuo bajo prueba colocará los dedos índice y medio. En la rama superior, se coloca una resistencia en paralelo con un condensador para filtrar parte del ruido presente en la señal de voltaje. Las resistencias se escogieron con un valor de 100 kΩ pues previo al diseño del circuito se demostró empíricamente que la resistencia eléctrica promedio entre el dedo índice y medio posee el mismo orden de magnitud. Si se denomina Rs la resistencia efectiva de la piel, el voltaje de salida vendrá dado por la siguiente expresión:

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/ecuacion_rs.png)

Nótese que si la resistencia de la piel disminuye, el factor del divisor de voltaje se hará más pequeño y, por consiguiente, el voltaje de salida disminuye. Si el par de electrodos están en circuito abierto, el factor de división de voltaje es de 0,5, de manera que el voltaje de salida es de 2,5 V. Por otro lado, al colocar ambos dedos con la piel seca, la salida de voltaje disminuye a un rango comprendido entre los 2,2 V y 2,3 V. Cuando la persona empieza a transpirar, la resistencia de la piel disminuye, y también lo hace el voltaje de salida. Con la piel húmeda, se verificó que el voltaje de salida se encuentra alrededor de los 2 V. 

Ahora bien, a fin de proporcionar un medio de alerta adicional para la detección de mentiras, se incorpora un sensor digital a la salida del medidor de resistencia galvánica de la piel. Éste, está conformado por un comparador comercial LM311, que recibe como entradas la salida del medidor de GSR y un voltaje de referencia. Para la salida, se utilizó una resistencia de pull-up de 20 kΩ

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/comparador-lm311.jpg)

_Comparador comercial LM311_

El voltaje de referencia es proveído por un circuito seguidor de voltaje montado con un amplificador operacional UA741 de uso general y un divisor de voltaje con resistencias de 2 kΩ y 3,3 kΩ para producir un voltaje de salida de 1,9 V.

![](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/Voltaje%20de%20referencia.png)

_Circuito para voltaje de referencia_

Cuando el voltaje de salida del sensor de GSR caiga por debajo de los 1,9 V, el comparador proveerá un voltaje alto o bajo de 5 ó 0 V. Dicho valor binario es recibido por el DEMOQE con el objetivo de alertar visualmente al usuario, mediante la interfaz de alto nivel, que hay una alta probabilidad de que el individuo bajo evaluación esté mintiendo.
