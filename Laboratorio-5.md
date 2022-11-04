# Laboratorio 5: Cinemática inversa 

Para el cuarto laboratorio, se pretende cumplir con los siguientes objetivos:

1. Determinar el modelo cinemático inverso del robot Phantom X.
2. Generar trayectorias de trabajo a partir del modelo cinemático inverso del robot.
3. Implementar el modelo cinemático inverso del robot en MATLAB o Python.
4. Operar el robot usando ROS a partir de trayectorias generadas en MATLAB o Python.


## Modelo cinemático inverso
Primero se establecen los parámetros de entrada de nuestro modelo cinemático inverso. Se establecen las coordenadas x, y, z, y el ángulo respecto al plano horizontal de la pinza. A partir de la geometría del Pincher y los parámetros obtenidos en el anterior laboratorio se plantea un modelo geométrico de cinemática inversa, el cual es implementado en Matlab con la ayuda del toolbox de matemática simbólica. Se obtuvieron las siguientes ecuaciones:

![image](https://user-images.githubusercontent.com/42346344/199380855-84185367-0201-4f54-b379-80ae673593ac.png)
![image](https://user-images.githubusercontent.com/42346344/199381140-d517e6aa-2c5d-4cc1-b301-1e4dc916a678.png)

El código utilizado para obtener las ecuaciones anteriores se encuentra en este [enlace](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%205/lab5.mlx).

Ya con el modelo planteado se construye un programa que entregue los valores de los ángulos de los actuadores a partir de una posición y un ángulo deseado, esto con la ayuda de la función _matlabFunction_, la cual construye un script de Matlab a partir de una expresión simbólica. Se puede ver dicho script en el siguiente [enlace](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%205/tf2qPincher.m).

Se transcribe la función de Matlab obtenido anteriormente a un nuevo script en Python, esto con el fin de que reutilizar los programas utilizados en laboratorios anteriores, quienes ya estaban configurados con ROS. 

## Generación de trayectorias.

### Funciones generadores de trayectorias
Primero se implementaron algunas funciones en Python que emulaban una trayectoria generada por Gcode. 
La primera función implementada fue _lineInterp_, la cual retornaba una matriz a partir de 5 argumentos: número de puntos, coordenada x inicial, coordenada y inicial, coordenada x final, coordenada y final. Los vectores columna de dicha matriz retornada representaban los puntos interpolados de la trayectoria lineal deseada entre un punto inicial y un punto final. 
La siguiente función fue _getQLine_, está función recibe los mismos parámetros que _lineInterp_(más una coordenada en z), ejecuta dicha función y aplica la función de cinemática inversa para cada uno de los puntos de la interpolación, tal que se retorna una matriz cuyos vectores columna tienen los ángulos de los actuadores. 
Las funciones _arcInterp_ y _getQarc_ tienen una implementación similar a las anteriores, de manera correspondiente, con la diferencia de que estas realizan una interpolación de arco, y por ende reciben dos parámetros adicionales: el sentido en el que se dibuja el arco (En el sentido de las manecillas del reloj o contrario) y el radio del mismo. La conveniencia de estas funciones es que las instrucciones de G-code correspondientes reciben los mismos argumentos: una posición inicial, una final, un radio si es necesario, etc. 
Todas estas funciones junto a la de cinemática inversa se encuentran en este [código](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%205/catkin_ws/src/px_robot/scripts/iKinePincher.py). 

### Generación de trayectorias
Para la generación de las trayectorias se diseñó primero un archivo DWG con las figuras que el robot deseaba realizar. Posteriormente se usó un programa que generaba un programa en G-code a partir de un archivo DWG para obtener las trayectorias necesarias para llevar a cabo los dibujos por parte del Pincher. Se puede apreciar una vista del archivo DWG diseñado en la siguiente imagen:
![image](https://user-images.githubusercontent.com/42346344/199388896-71ffd60f-a1a6-4e74-a56a-7176a62d6008.png)


A partir del script en G-code obtenido y el script de Python realizado en el laboratorio anterior se implementan las funciones que el manipulador ejecutará para recoger el marcador, hacer los dibujos y dejar el marcador. Para cada función de dibujo se utilizan las funciones del archivo _ikine.py_ mencionadas anteriormente de manera análoga a como se llaman las instrucciones en el script de G-code. Se asigna una tecla a cada función de dibujo, función de recogida o liberación de marcador, y a la función de reposo (La cual deja el marcador elevado sobre su base). Se arma el programa de tal manera que no pueda dibujar sin antes haber agarrado el marcador. Véase el código en este [enlace](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%205/catkin_ws/src/px_robot/scripts/drawBot.py)

### Operación en ROS usando Python

El funcionamiento del programa [drawbot.py](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/39a6eceeb66bc449ed5e33ef6b3b41c971a32026/Laboratorio%205/catkin_ws/src/px_robot/scripts/drawBot.py) se puede observar en el siguiente [video](https://youtu.be/DM1aI3pVSao), acelerado a 5 veces la velocidad real del proceso para poder ver el funcionamiento de forma general, o la versión inédita, en el siguiente [enlace](https://youtu.be/CYcfmOCSHRc).

Adicionalmente, se presenta un análisis del error que tuvo nuestra implementación:

![image](https://user-images.githubusercontent.com/37418973/200063159-8c194ba2-2574-4d74-b49b-fb79fdee10c6.png)

Como se puede apreciar, el dibujo planeado en Autocad no se asemeja al dibujado por el manipulador. Un análisis más juicioso viendo los puntos equidistantes nos indica un error promedio de 4,4 mm.

![image](https://user-images.githubusercontent.com/37418973/200063442-7ff43c99-bcba-403d-82b5-5118adbe03d8.png)


