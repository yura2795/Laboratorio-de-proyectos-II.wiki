Para realizar la comunicación serial entre el DEMOQE128 y la computadora, se utilizó el programa code warrior.

En el nuevo proyecto, haciendo uso de processor expert, se programaron los archivos main.c events.c y events.h subido al respositorio

**Events.c**

En esta sección se encuentran los procedimientos o funciones vacía correspondientes a cada componente utilizado, así como la inicialización de la interrupción programada para que ocurra cada 0.5ms

Si el estado es esperar, una vez que se entra en la interrupción se cambia a medir, de manera que la acción de tomar los datos enviados por puerto serial ocurra cada vez que el programa entra en una interrupción. 

**Events.h**

Se encuentran todas las cabeceras de las funciones o procedimientos, así como la declaración de la variable externa estado y la asignación de las siguientes variables a las que se igualara estado según sea el caso

•	esperar = 0

•	medir = 1

•	enviar = 2

**Main.c**

En este archivo se encuentra el desarrollo del código como tal, que permite la realización de la comunicación serial.
Se crean 3 estructuras llamadas iADC, donde se guarda la información recibida por cable serial , así como  byte 1 y byte 2, que constituye parte del arreglo a enviar según el protocolo implementado. Este arreglo donde se guardan los bytes se le denomina array y posee tres celdas, donde la primera es para la cabecera, la segunda para el byte 1 y la tercera para el byte 2 de información

La variable estado se inicializa como esperar. Dentro del ciclo infinito, se implementa un switch, que según  el valor que tenga la variable estado el programa realiza una acción u otra.

•	Si el estado es igual a esperar: se rompe el ciclo

•	Si el estado es igual a medir: se toma el valor obtenido del puerto, en este caso el del PTA0 para la primera señal analógica y se guarda en la variable de 16 bits iADC A esta variable se le aplican una serie de máscaras y shifteos para obtener la información en la forma del protocolo establecido y se divide la información en dos bytes que posteriormente son guardados en el arreglo junto con la cabecera que indica el numero de canales analógicos enviados. Finalmente se cambia el estado a enviar

•	Si el estado es igual a enviar: se transmite el bloque de información con la función SendBlock y se cambia nuevamente el estado a esperar







