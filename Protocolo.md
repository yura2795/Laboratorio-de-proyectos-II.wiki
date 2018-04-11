El protocolo utilizado consta de una cabecera en donde se indican el número de canales analógicos, y de dos bytes de información  por cada dos canales digitales (2 bits) más un canal analógico (12 bits)

En el caso del proyecto actual el protocolo se implemento de la siguiente manera: 

1. 0xFN- Encabezado, para reconocer cuando comienza la comunicación, donde N se corresponde al número de canales a partir de 0 (N=0,1,2...), es decir para tres canales N=3

2. 

3.

4.

5.