# Laboratorio 4: Cinemática Directa

Para el cuarto laboratorio, se pretende cumplir con los siguientes objetivos:
1. Mostrar la parametrización del manipulador Phantom X.
2. Mover el manipulador entre dos posiciones empleando un script de python y los topicos y servicios necesarios.
3. Emplear el toolbox de Peter Corke para presentar el manipulador en diversas posiciones.
4. Mover el manipulador a cinco posiciones deseadas dentro del script, y presentar su configuración empleando el comando SerialLink.

## Trabajo realizado:
### Parametrización del manipulador.

### Movimiento entre dos posiciones.
Para emplear el movimiento entre dos posiciones se usaron los drivers del repositorio [px_robot](https://github.com/fegonzalez7/px_robot), clonandolos a la carpeta src del workspace de catkin.

Se deben lanzar los controladores de px_robot

`roslaunch px_robot px_controllers.launch`

 y correr el script [twoPoseMovement.py]() ubicado en la carpeta scripts de px_robot desde VsCode o el IDE de preferencia. 