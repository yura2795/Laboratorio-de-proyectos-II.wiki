Para realizar la comunicación serial entre el DEMOQE128 y la computadora, se utilizó el programa code warrior.

Al crear un nuevo proyecto, haciendo uso de processor expert, se programaron los archivos main.c, events.c y events.h subidos al respositorio

**Events.c**

En esta sección se encuentran los procedimientos o funciones vacía correspondientes a cada componente utilizado, así como la inicialización de la interrupción programada para que ocurra cada 0.5ms

Si el estado es esperar, una vez que se entra en la interrupción se cambia a medir, de manera que la acción de tomar los datos enviados por puerto serial ocurra cada vez que el programa entra en una interrupción. 

**Events.h**

Se encuentran todas las cabeceras de las funciones o procedimientos, así como la declaración de la variable externa estado y la asignación de las siguientes variables a las que se igualara estado según sea el caso

•	esperar = 0

•	medir = 1

•	enviar = 2

**Main.c**

En este archivo se encuentra el desarrollo del código como tal, que permite la realización de la comunicación serial. Se creó un conjunto de estructuras en donde se almacenara la señal obtenida por cable serial, separando cada canal analógico en paquetes de dos bytes, que constituyen parte del arreglo a enviar según el protocolo implementado. Este arreglo donde se guardan los bytes se le denomina array y posee siete celdas, donde la primera es para la cabecera, la segunda para el byte 1 , la tercera para el byte 2, la cuarta para el byte 3, la quinta para el byte 4, la sexta para el byte 5 y la séptima para el byte 6 de información.

Además, se inicializan como TRUE cuatro variables booleanas. Una de ellas llamada GSR que se utiliza para guardar  el valor digital que es igual a TRUE si la persona tiene la piel seca  e igual a FALSE si la persona suda por nerviosismo.
Otras tres de ellas, utilizadas para resivir el valor de los pulsadores del DEMOQUE128 que serviran para indicar la respuesta de la pregunta que este siendo analizada con el polígrafo y para saber si el programa esta o no en espera de una nueva respuesta. Presionar cada pulsador constituye un estado o respuesta diferente:

1. Si se presiona el PTA2 la respuesta a la pregunta es SÍ
2. Si se presiona el PTA3 la respuesta a la pregunta es NO
3. Si se presiona el PTD2 se esta en espera de una nueva respuesta por parte del entrevistado

A continuación, se inicializa con 0 una variable auxiliar _m_ y la variable _estado_ se inicializa como esperar.

 Dentro del ciclo infinito, se implementa un switch, que según  el valor que tenga la variable_ estado_ el programa realiza una acción u otra.

•	Si el estado es igual a esperar: se rompe el ciclo.

•	Si el estado es igual a medir: se toma el valor obtenido del puerto, en este caso el del PTA0 para la primera señal analógica, PTA1 para la segunda señal analógica y PTA6 para la tercera señal analógica y se guardan en la variables de 16 bits iADC, iADC2 e iADC3. A estas variables se le aplican una serie de máscaras y shifteos para obtener la información en la forma del protocolo establecido y se divide la información en dos bytes que posteriormente son guardados en el arreglo junto con la cabecera que indica el numero de canales analógicos enviados. Finalmente, se cambia el estado a enviar

•	Si el estado es igual a enviar: se transmite el bloque de información con la función SendBlock y se cambia nuevamente el estado a esperar

En la siguiente imagen adjunta se puede observar el diagrama de pines del microcontrolador utilizado.

![Esquemático DEMOQE128](https://github.com/yura2795/Laboratorio-de-proyectos-II/blob/master/IMAGENES/Esquem%C3%A1tico%20DEMOQE128.jpg)

Por último el proyecto de code warrior programado puede ser visualizado en el siguiente link:
[Code warrior](https://github.com/yura2795/Laboratorio-de-proyectos-II/tree/master/SOFTWARE/Code%20Warrior/Comunicacion_Serial)

Nota: Dentro de la carpeta Source del proyecto se encuentras los archivos main.c, events.c y events.h 








