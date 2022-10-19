# Laboratorio 4: Cinemática Directa

Para el cuarto laboratorio, se pretende cumplir con los siguientes objetivos:
1. Mostrar la parametrización del manipulador Phantom X.
2. Mover el manipulador entre dos posiciones empleando un script de python y los topicos y servicios necesarios.
3. Emplear el toolbox de Peter Corke para presentar el manipulador en diversas posiciones.
4. Mover el manipulador a cinco posiciones deseadas dentro del script, y presentar su configuración empleando el comando SerialLink.

## Trabajo realizado:
### Parametrización del manipulador.
Se utiliza un calibrador para medir las distancias entre articulaciones. Luego se arma un diagrama indicando las dimensiones del manipulador y los marcos de referencias de cada eslabón con el fin de obtener los parámetros DH:
![image](https://user-images.githubusercontent.com/42346344/196817558-463f9294-d767-4aeb-8590-419ab667d523.png)
Se arma una tabla de parámetros DH:
![image](https://user-images.githubusercontent.com/42346344/196818107-199fbef6-d08e-48bb-9a4b-5e4242244bfc.png)



### Movimiento entre dos posiciones.
Para emplear el movimiento entre dos posiciones se usaron los drivers del repositorio [px_robot](https://github.com/fegonzalez7/px_robot), clonandolos a la carpeta src del workspace de catkin.

Se deben lanzar los controladores de px_robot

`roslaunch px_robot px_controllers.launch`

 y correr el script [twoPoseMovement.py](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/2bcd1f2b9ee8b135f32ef9207688d5fb70475f71/Laboratorio%204/catkin_ws/src/px_robot/scripts/twoPoseMovement.py), ubicado en la carpeta scripts de px_robot desde VsCode o el IDE de preferencia. 

Una vez se ejecuta el script, se envia la tecla h para ir a la posición de home (0 0 -90 0 0), o f para ir a la posición de servicio (-45 45 45 45 0). 

Más adelante se modificó este publisher para poder emplear las cinco posiciones requeridas por la guia, teniendo en cuenta que estas posiciones están dadas en radianes. 

El funcionamiento de este script se presenta en el video [Movimiento en 2 posiciones](https://youtu.be/0nueENGsvWY).

### Movimiento a las cinco posiciones requeridas.
Para el movimiento a las cinco posiciones deseadas, se empleó el script de python para movimiento entre dos posiciones completando las 5 posiciones requeridas en las teclas q,w,e,r y t, respectivamente para las posiciones 1, 2, 3, 4 y 5.

Posicion 1: 0 0 0 0 0 

Posicion 2: -20 20 -20 20 0

Posicion 3: 30 -30 30 -30 0

Posicion 4: -90 15 -55 17 0

Pisicion 5: -90 45 -55 45 10