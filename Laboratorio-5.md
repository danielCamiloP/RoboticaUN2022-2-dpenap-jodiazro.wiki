# Laboratorio 5: Cinemática inversa 

Para el cuarto laboratorio, se pretende cumplir con los siguientes objetivos:

1. Determinar el modelo cinemático inverso del robot Phantom X.
2. Generar trayectorias de trabajo a partir del modelo cinemático inverso del robot.
3. Implementar el modelo cinemático inverso del robot en MATLAB o Python.
4. Operar el robot usando ROS a partir de trayectorias generadas en MATLAB o Python.

## Trabajo realizado
### Modelo cinemático inverso
Primero se establecen los parámetros de entrada de nuestro modelo cinemático inverso. Se establecen las coordenadas x, y, z, y el ángulo respecto al plano horizontal de la pinza. A partir de la geometría del Pincher y los parámetros obtenidos en el anterior laboratorio se plantea un modelo geométrico de cinemática inversa, el cual es implementado en Matlab con la ayuda del toolbox de matemática simbólica. Se obtuvieron las siguientes ecuaciones:

![image](https://user-images.githubusercontent.com/42346344/199380855-84185367-0201-4f54-b379-80ae673593ac.png)
![image](https://user-images.githubusercontent.com/42346344/199381140-d517e6aa-2c5d-4cc1-b301-1e4dc916a678.png)

El código utilizado para obtener las ecuaciones anteriores se encuentra en este [enlace](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%205/lab5.mlx).

Ya con el modelo planteado se construye un programa que entregue los valores de los ángulos de los actuadores a partir de una posición y un ángulo deseado, esto con la ayuda de la función _matlabFunction_, la cual construye un script de Matlab a partir de una expresión simbólica. Se puede ver dicho script en el siguiente [enlace](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%205/tf2qPincher.m).

Se transcribe la función de matlab obtenido anteriormente a un nuevo script en Python, esto con el fin de que reutilizar los programas utilizados en laboratorios anteriores, quienes ya estaban configurados con ROS. 

## Generación de trayectorias.

