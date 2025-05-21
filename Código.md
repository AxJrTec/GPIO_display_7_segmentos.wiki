# Display de 7 segmentos - python

Importamos la librería **RPi.GPIO** que permite manipular los pines GPIO de la Raspberry Pi 4. Así mismo, importamos la librería **time** que nos permite usar pausas en python con **time.sleep()**.

```python3
import RPi.GPIO as GPIO
import time
```

Creamos una función **setup()** donde estarán las configuraciones iniciales y se declararán los pines necesarios como salidas. Los pines GPIO utilizados son 6, 13, 19, 26, 16, 20, 21 correspondiente a los pines a, b, c, d, e, f y g del display de 7 segmentos.

```python3
def setup():
    GPIO.setmode(GPIO.BCM)  # Usa la numeración BCM para los pines
    GPIO.setwarnings(False)  # Desactiva los mensajes de advertencia

    pines_segmentos = [6, 13, 19, 26, 16, 20, 21]  # Lista de pines GPIO conectados a los segmentos a-g
    for pin in pines_segmentos:
        GPIO.setup(pin, GPIO.OUT)  # Configura cada pin como salida

    return pines_segmentos  # Retorna la lista de pines para su uso en el resto del código
```

Se crea otra función la cual enviara el valor correspondiente por cada pin GPIO (1 o 0) para representar el numero correspondiente al patrón binario recibido.

```python3
def display_number(pines_segmentos, patron):
    for i in range(len(pines_segmentos)):
        GPIO.output(pines_segmentos[i], patron[i])  # Activa o desactiva los segmentos según el patrón

```

Dentro de la función **main()** llamamos a la función **setup()** para inicializar los pines correspondientes.

```python3
def main():
    pines_segmentos = setup()  # Inicializa los pines GPIO
```

Creamos una lista de listas para representar todos los posibles patrones para los números hexadecimales del 0-F en el display de 7 segmentos.

```python3
    patron_digitos = [
        [1, 1, 1, 1, 1, 1, 0],  # 0
        [0, 1, 1, 0, 0, 0, 0],  # 1
        [1, 1, 0, 1, 1, 0, 1],  # 2
        [1, 1, 1, 1, 0, 0, 1],  # 3
        [0, 1, 1, 0, 0, 1, 1],  # 4
        [1, 0, 1, 1, 0, 1, 1],  # 5
        [1, 0, 1, 1, 1, 1, 1],  # 6
        [1, 1, 1, 0, 0, 0, 0],  # 7
        [1, 1, 1, 1, 1, 1, 1],  # 8
        [1, 1, 1, 1, 0, 1, 1],  # 9
        [1, 1, 1, 0, 1, 1, 1],  # A
        [0, 0, 1, 1, 1, 1, 1],  # b
        [1, 0, 0, 1, 1, 1, 0],  # C
        [0, 1, 1, 1, 1, 0, 1],  # d
        [1, 0, 0, 1, 1, 1, 1],  # E
        [1, 0, 0, 0, 1, 1, 1]   # F
    ]
```

Para representar el valor actual en terminal definimos previamente una lista con todos los dígitos hexadecimales.

```python3
    digitos_hex = ['0', '1', '2', '3', '4', '5', '6', '7', 
                   '8', '9', 'A', 'b', 'C', 'd', 'E', 'F']
```

Ahora, antes de iniciar el bucle principal liberamos todos los pines GPIO que podrían estar siendo utilizados.

```python3
    GPIO.cleanup()
```

Inicializamos un bucle el cual recorre todos los valores posibles en los patrones definidos con anterioridad, una vez que recorre todos, repite el proceso. Durante cada recorrido, muestra en terminal el valor actual que es representado. Luego, activa los segmentos correctos en el display y espera 1 segundo antes de representar el siguiente número en el display.

```python3
    while True:
        for i in range(len(patron_digitos)):
            print(digitos_hex[i])  # Muestra el dígito en la consola
            display_number(pines_segmentos, patron_digitos[i])  # Enciende los segmentos correspondientes
            time.sleep(1)  # Espera 1 segundo antes de mostrar el siguiente número
```

Ahora, con un **if** aseguramos que el script se ejecute solo si es el archivo principal y no un módulo importado. Llamando a la función **main()** para iniciar la ejecución del programa.

```python3
if __name__ == "__main__":
    main()
```