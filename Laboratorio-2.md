# Laboratorio 2:

Los resultados de aprendizaje del laboratorio, teniendo en cuenta la [guía de laboratorio](https://micampus.unal.edu.co/pluginfile.php/2415327/mod_resource/content/1/Laboratorio_2___Rob_tica_de_Desarrollo__Intro_a_ROS%20%281%29.pdf), fueron: 

1. Una breve introducción a ROS con la herramienta de simulación de la Tortuga dada.
2. La implementación de un script en Matlab que permita la suscripción al tópico de pose de simulación de tortuga, así como el envío de nuevos valores de pose: posición en el plano XY y su orientación y sea en un marco absoluto o relativo y posterior desconexión del nodo asociado.
3. El diseño de un script en Python que permita el control de la tortuga en simulación a través de las teclas W, A, S, D, R y espacio del teclado y su implementación en un nuevo paquete modificado para ROS usando catkin.

Pasos de la guía:

## Familiarizarse con los comandos de mayor uso de la consola de Linux
Incluir los principales comandos basándose en el repo del compa (https://github.com/fegonzalez7/rob_unal_clase2)

Se siguió también el tutorial de instalación de ROS de Jose Fajardo, Sebastian Realpe y Hans Toquica, donde se evidencia un correcto funcionamiento de ROS, con el ejemplo de desplazar el nodo de turtlesim usando las flechas del teclado:

Se presentan primero los nodos y topics en el workspace de ROS:
![image](https://user-images.githubusercontent.com/42346344/190546221-809ac6d7-049b-4f36-b2ee-f51ee6ab7cc8.png)

Se corre el comando _rosrunt urtlesim turtle_teleop_key_ para poder mover la tortuga con las flechas:
![image](https://user-images.githubusercontent.com/42346344/190546311-a7bbf640-0be2-4af1-8d0d-02b26e6ac81c.png)

Se pueden visualizar los nodos y topics actualmente en Ros usando el comando _rqt_graph_
![image](https://user-images.githubusercontent.com/42346344/190546392-e84f5afd-b3d4-4bb4-b32e-a1b9d037a39c.png)

Se puede estar suscrito a la pose de al tortuga tomando el topic /turtle1/pose con el comando
_rostopic echo /turtle1/pose_
![image](https://user-images.githubusercontent.com/42346344/190547798-7add35df-ea9c-42a8-8644-b9369d2c2bb3.png)

Se usa luego en una terminal diferente el comando rosrun turtlesim turtle_teleop_key con el fin de controlar la tortuga con las flechas de teclado y comprobar un correcto funcionamiento:
![image](https://user-images.githubusercontent.com/42346344/190546656-6943eb46-ae33-4cb8-a07c-60d334f6bb38.png)

Si se revisa la información del mensaje con _rosmsg info turtlesim/Pose_ se ve que consta de cinco parámetros, coordenadas X y Y de posición, orientación por ángulo \theta, velocidad lineal y velocidad angular.
![image](https://user-images.githubusercontent.com/42346344/190548172-e5db2cd4-b4f2-4a5b-9d7a-a2d04c88e673.png)

Para mover la tortuga con parámetros dados, se publica con cmd_vel, por ejemplo, para mover la tortuga en un arco de círculo

![image](https://user-images.githubusercontent.com/42346344/190548474-550a1a16-491c-4418-9f53-1fae7f7c40a5.png)

## Conexión de ROS con Matlab
Lanzar dos terminales, en la primera inicializar  roscore, en la segunda correr turtlesim
![image](https://user-images.githubusercontent.com/42346344/190548628-db3af4aa-1cad-4b74-81bf-6f9c358ed1f0.png)
Ahora, siguiendo con el desarrollo de la guía, se realizará la conexión de ROS con Matlab. Se lanza una instancia de Matlab para Linux, con el toolbox de robótica instalado, creando un script con el código indicado por la guía. 

![image](https://user-images.githubusercontent.com/42346344/190549021-975d7f48-667b-4fd2-b93f-c33391312e98.png)

Al correr el código se observa que la tortuga se movió una unidad en X. 
Ahora, para implementar el script que generar el suscriptor, se tuvo en cuenta la información dada por el comando _msg info_ en el tópico Pose, y  _msgType_ del tipo _turtleSim/Pose_. 

![image](https://user-images.githubusercontent.com/42346344/190549474-804b4d7a-c814-4c4e-8142-ac4c2b069e67.png)

Si se crea una variable poseMsg se puede obtener el último mensaje del tópico con _subPose.LatestMessage_. 
![image](https://user-images.githubusercontent.com/42346344/190549733-ebad711d-0c4f-4598-b663-e85758fb4f4a.png)

Se puede comprobar que la implementación de _cmd_vel_ en el script de prueba dado funciona correctamente
![image](https://user-images.githubusercontent.com/42346344/190550397-f2d8293d-8953-4bbe-80df-14b20d1213da.png)

Se realiza el código para ejecutar la suscripción al tópico de pose.
 
![image](https://user-images.githubusercontent.com/42346344/190550701-e532cd61-40f0-4531-96af-3ca96f327c0e.png)

Luego se implementa un código que permite alterar la pose del robot respecto a un marco de referencia fijo o absoluto
![image](https://user-images.githubusercontent.com/42346344/190550955-a82daa58-f544-46a7-80cd-b7f6f723b65d.png)

Posteriormente se implementa en otra sección un código que permite alterar la pose del robot respecto al marco de referencia relativo. Se le ordena de esta manera a la tortuga dibujar un cuadrado
![image](https://user-images.githubusercontent.com/42346344/190551106-fe492cb3-6d31-4bf1-b72a-2954165082dc.png)

Finalmente se implementa y ejecuta un script que finalice la conexión con el nodo
![image](https://user-images.githubusercontent.com/42346344/190551312-3a3ec649-d3b2-4b44-b34f-a1d60ffeb7df.png)

## Utilizando ROS con Python

Para empezar, se escribe el código en Python que va a permitir realizar el control de la tortuga basándose en el script _KeyControl_. Se importan todas la librerías necesarias, que incluyen el control de eventos de teclado, las conexiones a ROS, entre otras.
![image](https://user-images.githubusercontent.com/42346344/191153647-e645f413-8a06-4e07-b45b-40dc14f3bf8e.png)

Se define una función _pubVel_ para crear un Publisher que modifique el comportamiento de la tortuga a través de _cmd_vel_
![image](https://user-images.githubusercontent.com/42346344/191153623-62867ff9-8058-4fee-9df2-787a7e512b2a.png)

Se diseña una función tpRel para que la posición de la tortuga sea modificada desde un marco relativo y usando el tópico _teleport_relative_ 
![image](https://user-images.githubusercontent.com/42346344/191154256-50a925af-7182-4100-9b85-b984d745a316.png)

Se diseña una función tpAbs para que la posición de la tortuga sea modificada desde un marco absoluto y usando el tópico _teleport_absolute_ 
![image](https://user-images.githubusercontent.com/42346344/191154256-50a925af-7182-4100-9b85-b984d745a316.png)

Se define otra función para manejar el evento de que una tecla cualquiera sea presionada. Aquí se implementan las acciones que deben realizar las teclas W, A, S, D, R y espacio según los requerimientos de la guía (Moverse, girar, resetear la pose)
![image](https://user-images.githubusercontent.com/42346344/191153932-0e3cb01b-6960-4202-8f19-9e1741a0debd.png)

Se implementa una función para manejar el evento de que la tecla _Esc_ sea soltada y así salir del programa.
![image](https://user-images.githubusercontent.com/42346344/191154734-8230c7c7-bf1f-4ecf-830d-a369e44a4c60.png)

Se añade una pequeña sección donde se habilita el uso de interrupciones por parte de ROS
![image](https://user-images.githubusercontent.com/42346344/191154958-d5bdd8fc-0969-496c-b045-cc46ab0a0fcb.png)

Luego se terminar la escritura del código, se lleva a cabo el proceso descrito en la guía correspondiente al empaquetado del script para su posterior uso en la simulación usando _catkin_. Ya con todo el proceso realizado, se abren las tres terminales de Linux, se inicia en la primera terminal el nodo maestro y en la segunda se inicia la simulación, como se ha hecho en puntos anteriores. Ya en la tercera terminal se ejecutan los comandos descritos en la guía y como tal el código de Python, que permite el control del robot con las teclas.
![image](https://user-images.githubusercontent.com/42346344/191158923-0f283006-6413-4886-b5bd-efe1f14c648a.png)

Se puede ver el correcto funcionamiento del programa en el video guardado en este [link](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%202/FuncionamientoDeLaTortuga.webm).

