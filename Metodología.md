## Diseño de la Solución
Se conecta el display de 7 segmentos a los pines GPIO de la Raspberry Pi, se genera una lista de listas que guarde la posición de cada segmento para formar cada dígito, se ejecuta un bucle que recorre los 16 elementos y ejecuta el estado encendido y apagado de cada segmento individualmente, el programa se ejecuta en un bucle infinito.

## Conexiones de hardware
Se conecta cada ánodo de un segmento a un pin de salida GPIO

- A-> Pin 6
- B-> Pin 13
- C-> Pin 19
- D-> Pin 26
- E-> Pin 16
- F-> Pin 20
- G-> Pin 21
- Gnd -> Resistencia 330omh -> Gnd

## Entradas y Salidas
- Entrada: No se recibe ningún parámetro de entra en la Raspberry.
- Salida: Se envía como parámetro de salida por los pines GPIO asignados, el patrón correspondiente a cada número hexadecimal.

## Condiciones de operación
El circuito funciona correctamente mientras los segmentos sean conectados al pin correcto correspondiente al mapa de los dígitos 