# Laboratorio 1:

Los resultados de aprendizaje del laboratorio, teniendo en cuenta la [guía de laboratorio](https://drive.google.com/file/d/1QWpUlpYBDUoxqE4SV9C-kLyya-UzKv4b/view), fueron: 
1. El diseño y fabricación de una herramienta porta-marcador, cuya fabricación empleó unicamente piezas estandarizadas de tubería PVC con un mínimo trabajo de mecanizado adicional. 
2. La creación de una rutina en RobotStudio que permitiera realizar el dibujo de las iniciales del grupo, y un dibujo. 
3. La calibración de un WorkObject y un TCP (Tool Center Point) tanto en modelado como calibración manual empleando el FlexPendant en el laboratorio.

Siguiendo este orden de ideas, se presentan los avances realizados a continuación.

## 1. Diseño y fabricación de la herramienta porta-marcador
La herramienta porta-marcador, siguiendo la sugerencia del profesor, debe tener dos funciones: sujetar un marcador de manera adecuada al manipulador ABB IRB 140, y permitir un amortiguamiento para proteger la punta del marcador cuando esta haga contacto.

Inicialmente, se tuvo pensado realizar una implementación con corte laser para la herramienta porta-marcador. Sin embargo, como la cortadora laser de la universidad no estuvo disponible, se descartó este diseño inicial con corte laser. Sin embargo, se consideró después el uso de elementos comerciales como lo es la tubería en PVC. 

### Primer prototipo
Se realizó un primer prototipo empleando tubería PVC de 3/4 de pulgada, el cual fue una prueba de uso para el sistema de amortiguamiento. La sujeción al manipulador no se consideró en este primer prototipo. Este, empleó 3 piezas sencillas, además del marcador: un resorte de compresión, dos tapones de PVC, y tubería PVC de 3/4 de pulgada. El ensamble de este prototipo está disponible [aquí](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%201/Piezas/PortaMarcadorV1.zip).
![imagen](https://user-images.githubusercontent.com/37418973/188241380-1994e55b-15fa-447c-9c6d-374a2507e502.png)

![IMG_20220902_171700](https://user-images.githubusercontent.com/37418973/188243499-a2f010ac-8113-42e3-9338-007327b2b5ec.jpg)


![imagen](https://user-images.githubusercontent.com/37418973/188241415-268e41b1-b302-4403-b234-ac04aab97332.png)

![IMG_20220902_171755](https://user-images.githubusercontent.com/37418973/188243420-7fd36f35-e68f-4ce2-a180-1b6cf5547c29.jpg)

### Segundo prototipo
Posteriormente, se optó por tubería de menor tamaño, de media pulgada, para realizar una segunda versión que permitiera un mejor acople al manipulador, así como un acople que no resultara con el TCP de la herramienta directamente ortogonal al plato portaheramienta del manipulador.

![HerramientaMontada](https://user-images.githubusercontent.com/37418973/188243871-f6dbae7c-2d2a-4a35-9300-228ac9ae3be5.jpg)

Para esta versión de la herramienta se empleó un acople en T, dos tapones de tubería, una tuerca M12 que ajusta a presión dentro del tubo, y dos tubos para completar el armazón de la herramienta. Se empleó también el mismo resorte que se usó para el primer prototipo, y uno de los porta-mandriles del laboratorio de robótica. Todo el ensamble se modelo pieza a pieza en inventor, y está disponible [aquí](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%201/Piezas/PortaMarcadorV2.zip).

![imagen](https://user-images.githubusercontent.com/37418973/188244092-c8ffbb14-a810-46ad-b1a5-ddbb8a7c1be5.png)
![EnsambleV2](https://user-images.githubusercontent.com/37418973/188244213-180b4797-1c27-4775-ad22-5b7dd5da7d51.jpg)

![imagen](https://user-images.githubusercontent.com/37418973/188244123-282f95d5-3213-43b4-b2bb-04f13d6e22de.png)
![ExplosionadoV2](https://user-images.githubusercontent.com/37418973/188244220-4d52081b-03fb-4877-8f83-212e67ee1907.jpg)

### Planos y consideraciones
Los planos de ensamble se presentan en formato pdf en [la carpeta de "Piezas"](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/tree/main/Laboratorio%201/Piezas) del Laboratorio 1.

Es importante tener en cuenta para un mejor desarrollo de las herramientas, que estas deben modelarse con el sistema de coordenadas empleado por RobotStudio inicialmente, es decir, el plano XY correspondiente al suelo, y el eje Z correspondiente a la altura de un punto respecto al suelo. Adicionalmente, para poder realizar correctamente la trayectoria a seguir, fue necesario elaborar un modelo de los tableros del laboratorio, así como el camino a seguir por la herramienta. Esta pieza se muestra en la carpeta de Piezas, en este [link](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%201/Piezas/PortaMarcadorV2/Workspaces/Workspace/TableroBorrable.ipt).

![image](https://user-images.githubusercontent.com/42346344/188250839-4a521267-980a-4002-8469-576465d29e19.png)




## 2. Creación de la rutina en RobotStudio
Posteriormente se pasó a realizar montaje de la estación de trabajo en RobotStudio. Primero se importaron las librerías correspondientes al robot IRB-140 y a su respectivo controlador de referencia IRC-5. 
![image](https://user-images.githubusercontent.com/42346344/188252238-9a2f4130-6eae-4ac3-ba1f-5a800c0d5d70.png)

Luego se crea una nueva herramienta a partir del modelo digital del portamarcador construido anteriormente, se ajusta el TCP a la punta del marcador y se inserta en el robot. 
![image](https://user-images.githubusercontent.com/42346344/188252135-c1aac940-a3cf-4902-86f1-e4fbe3ff6a8b.png)

Posteriormente se crea un nuevo objeto de trabajo a partir del modelo digital creado para representar el tablero sobre el que se va a dibujar. Se sitúa este objeto en el primer cuadrante del plano XY, con uno de los bordes colindando con el eje X y manteniendo una cierta distancia al robot en la dirección de X.

![image](https://user-images.githubusercontent.com/42346344/188252324-e9603804-280e-4191-88b3-c61fd5671cac.png)

Ya con todos los elementos necesarios en la estación de trabajo se desarrolla el programa. Se usa la herramienta de trayectoria automática para rápidamente crear trayectorias siguiendo los bordes definidos por el modelo del tablero borrable. Se ajusta una velocidad de 30, y una zona de 10 para todas las instrucciones de movimiento. Adicionalmente se ajustan las configuraciones de los puntos tal que el robot haga las interpolaciones lo más sútiles posible.
![image](https://user-images.githubusercontent.com/42346344/188253667-9a8efed1-a8d4-434e-93b5-67b2a1559df6.png)
 
Se realiza una simulación para corroborar el correcto funcionamiento. Puede verse el video de la simulación ene este [link](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/blob/main/Laboratorio%201/Multimedia/RobotStudio%209-2.mp4).

El código RAPID generado en RobotStudio está disponible [aquí](https://github.com/danielCamiloP/RoboticaUN2022-2-dpenap-jodiazro/tree/main/Laboratorio%201/Programa).

## 3. Calibración de WorkObject y el TCP
Al haber realizado modelos con buena precisión de la herramienta y del tablero borrable se pueden emplear tanto el TCP creado dentro de robotstudio, como el WorkObject definido por 4 puntos. Estos valores después fueron modificados considerando el movimiento realizado en el video ["Calibración del WorkObject"](https://youtu.be/54GIHU4CSFg)


## Resultados obtenidos:
Se pueden observar videos del trabajo realizado en la práctica de laboratorio en la [playlist de Youtube](https://www.youtube.com/watch?v=54GIHU4CSFg&list=PLyixlZp4TwkFeWrzP6MWD1SOOC_9euwUV)