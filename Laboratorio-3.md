# Laboratorio 3: Robótica Industrial - Entradas y Salidas

Para este tercer laboratorio, se pretende cumplir con dos resultados de aprendizaje:
1. Utilizar diversas funciones de RAPID
2. Utilizar el módulo de entradas y salidas digitales dispuesto en el controlador IRC5.

Adicionalmente, se debió emplear la botonera dentro del LABSIR para el uso del módulo de entradas y salidas, accionando dos ciclos de trabajo distintos con el robot.

## Trabajo realizado:
### Identificación de la Botonera y del módulo de entradas y salidas.
La botonera del LABSIR fue examinada, y se observó que de los 3 pulsadores, 3 luces indicadoras, 3 selectores y parada de emergencia, además de otro conjunto de un interruptor de llave y un indicador azul. Solo dos pulsadores, dos luces y la parada de emergencia estaban cableadas e implementadas dentro del controlador y el Flex Pendant. Adicionalmente, se observó la ubicación del módulo dentro del controlador IRC5 y el estado de sus conexiones. Se presenta una imagen de la botonera y del módulo de entradas y salidas.

![WhatsApp Image 2022-10-07 at 8 37 04 PM](https://user-images.githubusercontent.com/37418973/194682445-1577f63e-2d9a-4f6f-8da6-16b9e9f04f85.jpeg)


![IMG_20220916_091001](https://user-images.githubusercontent.com/37418973/194679703-4b15ac40-f624-42a4-8ecf-2906292e11a0.jpg)


### Programación en RAPID
Para implementar la programación de salidas digitales, se empleó el código del Laboratorio 1, donde al modificar la función Main del programa para escribir con el brazo, se pudo reutilizar algunas subrutinas para el proceso de dibujar. Adicionalmente, se programó en RobotStudio una posición de mantenimiento, donde el brazo se posiciona para permitir un facil acceso al plato porta herramienta para el cambio de la misma. En el código se implementó un ciclo infinito en el cual se comprobaba si el botón 1 o 2 era pulsado y se ejecutaban las acciones correspondientes, ejecutar la secuencia de dibujo o situar el manipulador en la pose de mantenimiento. Los principales comandos utilizados fueron SetDO (Set Digital Out) y observar el estado de las entradas al IRC5, como lo son EntDI_1 y EntDI_2.

![image](https://user-images.githubusercontent.com/42346344/194684490-9709b00d-d574-442d-ba21-cf8cec6375ce.png)

Se pueden ver los archivos generados en el proceso en este [enlace](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/tree/main/Laboratorio%203).

### Simulación del programa en RobotStudio.
Siguiendo [este enlace](https://youtu.be/zghHFAdZu9U), se puede ver la simulación del programa corriendo en RobotStudio.

### Prueba de la implementación en laboratorio.
Finalmente, luego del proceso de programación y simulación, se cargó el programa al Flex Pendant, y se corrigió el nombre de las entradas y salidas digitales para que estas fueran las programadas en el controlador. Una vez se hizo esta corrección, se corrió el programa varias veces para verificar su funcionamiento. Esta demostración se puede ver en video siguiendo [este enlace](https://youtu.be/hQ2QirJU9MY).

