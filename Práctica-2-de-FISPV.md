# Resumen
En esta práctica, se implementan las ecuaciones vistas en la clase, las cuales denotan el comportamiento de un proyectil tras ser lanzado de un punto.

# Introducción

La composición de un movimiento uniforme y otro uniformemente acelerado resulta en un movimiento cuya trayectoria es una parábola.
En este caso, nuestro MRU horizontal mantiene de manera constante su velocidad Vx, mientras que el componente de MRUA es vertical, con una velocidad Voy hacia arriba.
Este movimiento está estudiado desde la antigüedad. Se recoge en los libros más antiguos de balística para aumentar la precisión en el tiro de un proyectil. El nombre de este ultimo se da a todo cuerpo que una vez lanzado se mueve solo bajo la aceleración de la gravedad.

# Desarrollo

Para el desarrollo de la práctica, se trabajan sobre el planteamiento de la siguiente figura.
![](https://i.imgur.com/WnHe8pn.png)

De esta figura, se busca lo siguiente:
1. Encontrar las ecuaciones de la posición p(t), velocidad v(t) y aceleración a(t) instantáneas.
2. Encuentra la caída vertical de la posta _d_
3. En la plataforma de diseño de videojuegos de tu elección, simular un videojuego en 2D en
donde la tarea sea disparar un rifle de postas en una feria en la cual el usuario indique la
distancia a la que se encuentra el objetivo y pueda escoger una velocidad inicial.

En esta práctica se profundizará en el punto 3, puesto que este muestra implícitamente los resultados de los otros 2 puntos.

# Programa

Para el cumplimiento del tercer punto de la práctica, se hicieron modificaciones al script de Godot el cual se usó para el esboce del proyecto, en el cual se trazaba la trayectoria parabólica de un cañón. Las ecuaciones para las direcciones se cambiaron por las obtenidas en el primer punto visto en el desarrollo. Después, se cambió la posición del cañón a una estándar, cerca del centro del entorno. Después, se incluyeron las `labels` que mostrarían el valor de `n,d,x` y `y`, resultando en la siguiente emulación.
![](https://i.imgur.com/Jb4SfsH.png)

Para finalizar, se agregaron las medidas para la velocidad, así como la velocidad en términos de y que se solicitaba para el tercer punto, resultando en el siguiente programa.

![](https://i.imgur.com/0YhjQ9o.png)

En esta emulación, el usuario puede presionar las teclas `KEY_RIGHT` y `KEY_LEFT` para cambiar los valores de `t`, el cual refleja la trayectoria del proyectil, alterando los valores del label `X` y `Y`, este último significando _d_ requerida en el segundo punto.

# Conclusión

La trayectoria del proyectil es de suma importancia a la hora de hacer videojuegos, debido a que estos son uno de los elementos más comunes que se pueden encontrar en un videojuego, y su comportamiento casi nunca tiende a cambiar. Basta con ver el juego de _Pong_, que maneja su propia trayectoria de proyectil. Otro ejemplo clave es _Space Invaders_, del cual se está basando el proyecto de FISPV. Para concluir con los ejemplos, se menciona uno de los más contundentes: _Angry Birds_, este juego que ha alcanzado la fama mundial es tan simple desde el aspecto de las físicas, puesto que su núcleo en términos de jugabilidad es el lanzamiento parabólico de proyectiles. Por lo que practicar estos ayuda a que sea de más facilidad implementarlos en futuros proyectos.

[LINK PARA ACCEDER AL VÍDEO CON LA DEMOSTRACIÓN DEL PROGRAMA](https://www.youtube.com/watch?v=PHXX2nIoCIg)