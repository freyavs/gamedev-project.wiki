



#### Actualizar las pócimas para multijugador

#### Menu principal

##### Widgets

##### Host and join session on LAN

#### Menu Lobby
##### Start match button
##### Player list
##### Elegir color

#### Kickk player when joining sessoin in progress

#### Clean up widgets
-main en lobby
- loading screens
- end menu

## Postproducción

- camera in lobby sprong altijd binnen het lichaam, moest een instelling uitzetten
- kleur van spelers die geen kleur hebben gekozen is zwart in de server
- error msg testen maar dat gaat niet
- restart button
- quit button
- eind menu eind tijd en tijd in lijst komen niet overeen
- eind menu is d emuis niet zichtbaar dus dit moet beter kunnen
- wss wordt je ook nog teruggestuurd door gele potion, eind menu moet gewoon muis enz gefixt worden
----

# Diseño del juego
## Jugabilidad

### Mecánicas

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
- Objetos móviles: Hay rocas en forma de bolas que se caen por la muralla, y después ruedan hacia el agua. El jugador no puede tocarlas o se muere y va al último punto de control. También hay los cubos de piedras que se mueven de un lado al otro, que pueden matar al jugador y mandarle al último punto de control.
- Objetos estáticos: Son objetos que no se mueven, pero también pueden matar al jugador, como el agua o las cuerdas adentro del castillo.

Además, hay una prueba especial que matara al jugador si no llega en un tiempo predeterminado. Aquí, el tiempo es el enemigo.

### Los powerups
- Las pócimas rojas: incrementan por unos segundos la altura de saltos del jugador
- Las pócimas amarillas: incrementan por unos segundos la velocidad del jugador

### Los niveles
Hay un nivel, con varias pruebas, que se puede encontrar aquí: https://github.com/freyavs/DEV21-VanSpeybroeck/wiki/Las-pruebas
