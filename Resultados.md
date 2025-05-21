# Esperados
La Raspberry Pi 4 será capaz de representar sin errores cada uno de los dígitos hexadecimales del 0 al F con un retardo de 1 segundo, reiniciando el conteo al alcanzar el valor máximo de 15 (F).
Cada uno de los pines **GPIO** se configurarán como salidas y actuarán como tal, ofreciendo una sincronía entre el valor hexadecimal impreso en la terminal y el mostrado en el display de 7 segmentos.

# Obtenidos
Los resultados del proyecto son los esperados, mostrando correctamente los dígitos de 0 a F con 1000ms de intervalo en un bucle infinito. Donde cada vez que se llegaba al valor máximo, volvía a representar sin errores cada valor en el display de 7 segmentos.

## Video de demostración
https://drive.google.com/file/d/1Mss9Xfx9fGaoVeRvG1g9bjiFYPOqplu7/view?usp=sharing