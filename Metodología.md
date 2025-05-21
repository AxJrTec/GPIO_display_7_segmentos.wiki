## Solución propuesta
Se conecta el display de 7 segmentos a los pines GPIO de la Raspberry Pi, se genera una lista de listas que guarde la posición de cada segmento para formar cada dígito, se ejecuta un bucle que recorre los 16 elementos y ejecuta el estado encendido y apagado de cada segmento individualmente, el programa se ejecuta en un bucle infinito  
## Conexiones de hardware
Se conecta cada ánodo de un segmento 