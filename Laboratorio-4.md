# Laboratorio 4: Cinemática Directa

Para el cuarto laboratorio, se pretende cumplir con los siguientes objetivos:
1. Mostrar la parametrización del manipulador Phantom X.
2. Mover el manipulador entre dos posiciones empleando un script de python y los topicos y servicios necesarios.
3. Emplear el toolbox de Peter Corke para presentar el manipulador en diversas posiciones.
4. Mover el manipulador a cinco posiciones deseadas dentro del script, y presentar su configuración empleando el comando SerialLink.

## Trabajo realizado:
### Parametrización del manipulador.
Se utiliza un calibrador para medir las distancias entre articulaciones. Luego se arma un diagrama indicando las dimensiones del manipulador y los marcos de referencias de cada eslabón con el fin de obtener los parámetros DH. Este diagrama muestra la postura que tendría el robot si todos los valores de los ángulos de referencia de cada servomotor fueran 0, que es el caso de todos los eslabones apuntando hacia arriba, como se muestra en la siguiente imagen. 

![image](https://user-images.githubusercontent.com/42346344/196818585-0f37704c-1b57-4748-be52-a57e7f8459be.png)

Como observación, a través de la interfaz de Dynamixel se introdujeron manualmente los ángulos iguales a 0 en todas las articulaciones con el fin de verificar la postura del manipulador físico al recibir dichas entradas. 

Se arma una tabla de parámetros DH:

![image](https://user-images.githubusercontent.com/42346344/196818530-c4562fe7-744c-452a-8a4a-8a3767490331.png)

Con la ayuda del toolbox de Peter Corke para Matlab se arma el modelo cinemático del robot, cuyo código puede encontrarse [aquí](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%204/Lab4.mlx). De dicho código se obtiene el siguiente modelo cinemático:

![image](https://user-images.githubusercontent.com/42346344/196823161-1d03165f-58cb-4560-a0a9-6657b40cb9d0.png)

A manera de mostrar el manipulador dentro del toolbox, se presenta al mismo en la posición de Home definida por nosotros [0 0 -90 0 0].

![PosHome](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%204/PosHome.jpg)


### Movimiento entre dos posiciones.
Para emplear el movimiento entre dos posiciones se usaron los drivers del repositorio [px_robot](https://github.com/fegonzalez7/px_robot), clonandolos a la carpeta src del workspace de catkin.

Se deben lanzar los controladores de px_robot

`roslaunch px_robot px_controllers.launch`

 y correr el script [twoPoseMovement.py](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/2bcd1f2b9ee8b135f32ef9207688d5fb70475f71/Laboratorio%204/catkin_ws/src/px_robot/scripts/twoPoseMovement.py), ubicado en la carpeta scripts de px_robot desde VsCode o el IDE de preferencia. 

Una vez se ejecuta el script, se envía la tecla h para ir a la posición de home (0 0 -90 0 0), o f para ir a la posición de servicio (-45 45 45 45 0). 



Más adelante se modificó este publisher para poder emplear las cinco posiciones requeridas por la guia, teniendo en cuenta que estas posiciones están dadas en radianes. 

El funcionamiento de este script se presenta en el video [Movimiento en 2 posiciones](https://youtu.be/0nueENGsvWY).

### Movimiento a las cinco posiciones requeridas.
Para el movimiento a las cinco posiciones deseadas, se empleó el script de python para movimiento entre dos posiciones completando las 5 posiciones requeridas en las teclas q,w,e,r y t, respectivamente para las posiciones 1, 2, 3, 4 y 5. Se ejecuta el script de Python correspondiente y se registra en video el movimiento del robot en las 7 posturas establecidas. 

Usando el modelo cinemático obtenido en el primer punto de la guía,  se realiza la simulación de las posturas solicitadas en la guía de laboratorio utilizando el método Plot de la clase SerialLink del toolbox de Peter Corke:

Para la posición 1 [0 0 0 0 0] se obtiene:

![Pos1](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%204/Pos1.jpg)
![image](https://user-images.githubusercontent.com/42346344/196851733-e2955850-02a8-4f4c-8c17-1ddfa1206b39.png)

Para la posición 2 [-20 20 -20 20 0] se obtiene:

![Pos2](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%204/Pos2.jpg)
![image](https://user-images.githubusercontent.com/42346344/196852178-41666f72-5a6b-4d6a-bc26-54288898d263.png)

Para la posición 3 [30 -30 30 -30 0] se obtiene:

![Pos3](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%204/Pos3.jpg)
![image](https://user-images.githubusercontent.com/42346344/196852231-7d562f08-4678-4382-b3b6-99984176ec3c.png)

Para la posición 4 [-90 15 -55 17 0] se obtiene:

![Pos4](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%204/Pos4.jpg)
![image](https://user-images.githubusercontent.com/42346344/196852321-0d099ee1-8e1c-4631-8017-7c08f45a0ba4.png)

Para la posición 5 [-90 15 -55 17 0] se obtiene:

![Pos5](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%204/Pos5.jpg)
![image](https://user-images.githubusercontent.com/42346344/196852414-8ebe11e1-ee3c-4c56-99c8-976d7ccef269.png)

Para la posición de home acordada [0 0 -90 0 0] se obtiene:

![PosHome](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%204/PosHome.jpg)
![imagen](https://user-images.githubusercontent.com/37418973/196853502-d028b9f0-c038-4185-baaa-fed786251828.png)


Para la posición de servicio acordada [-45 45 45 45 0] se obtiene:

![PosServ](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%204/PosServ.jpg)
![imagen](https://user-images.githubusercontent.com/37418973/196853490-336f5d25-79be-4ba1-a0a4-3ff70cdd2385.png)


Se puede ver el video del robot moviéndose en este [link](https://www.youtube.com/watch?v=o4PufEC_p-I&feature=youtu.be).