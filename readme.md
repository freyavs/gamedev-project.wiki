Enlace al .exe (comprimido): 
todo

# El proyecto
Esto es una practica libre, así que podemos elegir lo que queremos hacer. He decidido hacer un juego multijugador. Al pensar lo que querría hacer, me di cuenta de que ya tengo un juego de la tercera práctica donde el jugador tiene que pasar unas pruebas lo más rápido posible. Eso se podría convertir en un juego con más jugadores para hacer una carrera.

Para este proyecto, he usado la tercera práctica que hicimos en el curso de "desarrollo de videojuegos". Así que tiene el mismo mundo y las mismas pruebas: el jugador tiene que cruzar el agua saltando sobre troncos, escalar un castillo y al fin encontrar el lingote de oro. 

Pero ahora, el jugador podrá empezar su propia sesión o elegir una sesión de alguien diferente en el menú principal. Después, los jugadores se encuentran en el lobby, donde podrán elegir el color de su personaje. El hospedador de la sesión podrá decir cuando empieza el juego con un botón que manda todos los jugadores al nivel con las pruebas, donde hacen una carrera.

----

# Proceso

## Preproducción (Dec 21)

#### Planificación
Para ver si esta idea realmente funciona, tengo que convertir el juego de la practica 3 a un juego que funcione de forma multijugador. También tengo que añadir al fin del juego una lista de los jugadores que ya han terminado las pruebas, ordenado de más rápido a más lento.

Después, puedo ir añadiendo el menú principal para las sesiones, y el lobby para elegir un color y empezar el juego. Ya que en esta práctica no hay una lista con cosas que tiene que tener el juego, podemos ver a donde llegamos y si queda tiempo para añadir más, o para dejar unas cosas.

#### Estética
Nos quedamos con la estética del juego de la practica 3, con el bosque y la nieve. Ahora, porque vamos añadiendo algunos menús (menú principal y lobby), ahí también queremos que la estética se coincide con el juego mismo.  

Porque no sé que difícil será todo esto, me enfocaré en funcionamiento primero. Al sobrar tiempo, intentaré de ir mejorando la estética de los menús.

#### Prototipos
Para esto, había pensado empezar desde un proyecto de Unreal Engine, el [Multiplayer Shootout](https://docs.unrealengine.com/4.27/en-US/Resources/Showcases/BlueprintMultiplayer/). Pero, el proyecto está hecho en la versión 4.24. Por eso fui a buscar tutoriales sobre como hacer un juego multijugador en UE 4.26.

Después de buscar mucho, he encontrado alguien que explica lo que necesito. Tiene [una seria sobre como desarrollar un juego multijugador](https://www.youtube.com/watch?v=GcZQ2o6LpDI&ab_channel=RyanLaley), enseñando cosas como "replicate", la comunicación entre cliente y servidor, "RepNotify",... El mismo creador tiene [una serie sobre como hacer los menús de sesiones](https://www.youtube.com/watch?v=tcVEP2fqYmA).

Por eso, directamente he empezado desde la practica 3, quitándole los menús que ya estaban, para que solo hay el juego limpio para empezar desde cero. Fui intentando las cosas que él enseñaba en sus videos, a veces cosas que no realmente son necesarios para el proyecto, para intentar de entender la lógica de juegos multijugador.  

## Producción

#### Los menús (Oct 29)


#### El HUD - paso 1 (Nov 3)


#### Un entorno natural - landscape (Nov 4)


#### Un entorno natural - foliage (Nov 5)

#### Mejorar la practica 1 (Nov 10 y Nov 16)



#### El menú inicial (Nov 12)

#### Background y más foliage (Nov 13)


#### HUD elemento permanente (Nov 13)

## Postproducción

----

# Diseño del juego
## Jugabilidad

### Mecánica
**Salud**
- El jugador se muere con un solo golpe o toque de un objeto enemigo.
- Saltando en el agua matará al jugador.
- El jugador se muere si no llega suficiente rápido desde el inicio hasta el fin del laberinto.
- El jugador puede pasar un "checkpoint" para cambiar su ubicación de reaparición.

**Movimientos**
- El jugador puede soltar y maniobrarse para evitar objetos.
- El jugador puede soltar más alto si toma una pócima roja.
- El jugador puede correr más rápido si toma una pócima amarilla.

**Menús**
- Al entrar al juego, el jugador se encuentra en el menú inicial.
- Presionando "esc", el jugador se encuentra en un menú inicial de pausa.
- Ambos menús iniciales tienen las opciones de salir, o irse a un menú de configuración.
- El menú de configuración tiene 3 opciones: cambiar la resolución, la calidad de sombras y la calidad de estructuras.
- Al acabar el juego el jugador ve un menú final, con opciones de jugar otra vez o salir.

### Dinámica
- El jugador necesita evitar o los objetos enemigos para que no se muera.
- El jugador necesita hacer sus movimientos (saltos, …) cuidadosamente para pasarlas pruebas y obstáculos del nivel.
- El jugador tiene que tomar la pócima roja para pasar la prueba de saltos (escalar la muralla hasta llegar adentro).
- El jugador necesita la pócima amarilla para llegar al fin del laberinto suficiente rápido.
- El jugador debería llegar al lingote de oro para acabar con el juego.
- El jugador puede intentar de llegar lo más rápido posible, tiene un temporizador para ver su tiempo.

### Estética
- Ahora es muy importante que el juego se ve muy real, usando landscape, foliage y backgrounds, para que el jugador se siente en un mundo que va más allá.
- Puse neblina y nieve en el entorno para qué se ve un poco más misterioso.
- El temporizador en el HUD debería darle un poco de estrés y sentimiento de prisa al jugador.

## Contenido

### Los enemigos
Los enemigos del jugador son objetos. Hay dos tipos:
- Objetos móviles: Hay rocas en forma de bolas que se caen por la muralla, y después ruedan hacia el agua. El jugador no puede tocarlas o se muere y va al último checkpoint. También hay los cubos de piedras que se mueven de un lado al otro, que pueden matar al jugador y mandarle al último checkpoint.
- Objetos estáticos: Son objetos que no se mueven, pero también pueden matar al jugador, como el agua o las cuerdas adentro del castillo.

Además, hay una prueba especial que matara al jugador si no llega en un tiempo predeterminado. Aquí, el tiempo es el enemigo.

### Los powerups
- Las pócimas rojas: incrementan por unos segundos la altura de saltos del jugador
- Las pócimas amarillas: incrementan por 30 segundos la velocidad del jugador

### Los niveles
Hay un nivel, con varias pruebas, que se puede encontrar aquí: https://github.com/DEV21-G07/practica3/wiki/Las-pruebas
