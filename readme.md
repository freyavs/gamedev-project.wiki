
#### Menú Lobby (Jan 10)
Para entrar en el lobby, en OnlineGameInstance tenemos unas funciones hostSession y joinSession. El hostSession tiene que abrir el nivel de Lobby, y el joinSession automáticamente se une al servidor.

##### Diseño del nivel
Aquí he seguido el diseño del tutorial, a la derecha hay una venta donde entran los jugadores y vemos los personajes. A la izquierda hay el menú widget, donde los jugadores podrán ver la lista de jugadores. Es importante ponder la visibilidad del canvas en "visible" y no en "not hit-testable" para que el jugador no puede entrar en la ventana a la derecha.

Tuve que añadir un LobbyController y un LobbyCharacter para que no entra la lógica del juego en el nivel del Lobby. En el nivel ponemos 5 PlayerSpawns y una cámara fija desde donde los jugadores pueden ver el Lobby.

##### Botón para empezar el juego
Aquí necesitamos ejecutar un comando que hace un "servertravel" al nivel con el castillo.

##### Lista de jugadores
En el lobby también queremos mostrar la lista de jugadores que ha entrado. Para eso necesitamos guardar una lista de estructuras (PlayerInfo) que guardan alguna información sobre el jugador, como el color que ha elegido y su nombre.

Cuando entra un jugador, hay una función "onPostLogin" que lo detecta. Ahí tenemos que ir añadiendo el jugador a la lista de los jugadores conectados, y hacer una lista de PlayerInfo de los mismos jugadores conectados. Aquí también tenemos que usar comunicación adecuada entre los clientes y el servidor.

##### Elegir color
Ya que no hay un widget para elegir un color, puse 3 controles deslizantes para cada los canales RGB. Aquí también era un poco difícil hacer que estos eventos se comuniquen bien, porque al principio solamente cambiar el color del jugador servidor se mostraba en la lista. La solución era llamar a una función de "run on Server" desde el widget y no desde el controlador. Así que al cambiar el color, desde el widget llamamos a una función que actualiza el nuevo color en el servidor también.

Al salir del lobby y entrar el juego el personaje tiene que tener ese color. Eso lo hacemos por guardar el color en el GameState (ya que este se queda por todos los niveles). Al principio solamente el jugador local podía ver su cambio de color - lo que hacemos poniéndole un material al jugador su malla y el material tiene un parámetro de vector que indica el color. Lo que teniamos que hacer es desde el controlador, llamar a una función del ThirdPersonCharacter con la opcion

#### Jugador no puede entrar una sesión ya empezada (Jan 14)

#### Mejorar los widgets (Jan 14)
- main en lobby
- loading screens
- end menu

## Postproducción

### Cámara del lobby
La cámara en el lobby funcionaba para el servidor o el host, pero cuando entraba un cliente después de más o menos un segundo la cámara estaba yendo al cuerpo del jugador. Para hacer que no se mueva la cámara al entrar en el lobby, tuve que desactivar la opción "auto manage active camera" en el controlador.

- camera in lobby sprong altijd binnen het lichaam, moest een instelling uitzetten
- kleur van spelers die geen kleur hebben gekozen is zwart in de server
- error msg testen maar dat gaat niet
- restart button
- quit button
- eind menu eind tijd en tijd in lijst komen niet overeen
- eind menu is d emuis niet zichtbaar dus dit moet beter kunnen
- wss wordt je ook nog teruggestuurd door gele potion, eind menu moet gewoon muis enz gefixt worden
