La documentación de Socket.io es bastante buena. Esto es un resumen de lo que se utiliza en el servidor. La información se extrajo de https://socket.io/

**Import necesario (React):**

```js
import io from "socket.io-client"
```

---
## **Partida pública**
### Solicitud
```js
typeID = ... // ID del tipo de partida pública
userID = ... // ID del usuario que solicita jugar
socket.emit("enter public board", { body: { typeId: typeID, 
                                            userId: userID }})
```

### Recibo de respuesta
```js
socket.on("starting public board", (boardId) => {
    ...
})
```

---
## **Partida de torneo**
### Solicitud
```js
tournamentID = ... // ID del torneo que se quiere jugar
round = ... // Ronda en la que se va a jugar el torneo: 8, 4, 2 ó 1
userID = ... // ID del usuario que solicita jugar
socket.emit("enter tournament board", { body: { tournamentId: tournamentID, 
                                                round: round,
                                                userId: userID }})
```

### Recibo de respuesta
```js
socket.on("starting tournament board", (boardId) => {
    ...
})
```

---
## **Partida privada**
### Solicitud de creación de partida
```js
name = ... // Nombre de la partida privada
password = ... // Contraseña de la partida
bankLevel = ... // Nombre del nivel de la banca: 'beginner', 'medium' ó 'expert'
numPlayers = ... // Un número del 2 al 4
bet = ... // Apuesta fija de la partida en cada ronda
userID = ... // ID del usuario que solicita crear la partida
socket.emit("create private board", { body: { name: name, 
                                              password: password,
                                              bankLevel: bankLevel,
                                              numPlayers: numPlayers,
                                              bet: bet,
                                              userId: userId }})
```

### Solicitud de entrada a una partida
```js
name = ... // Nombre de la partida privada
password = ... // Contraseña de la partida
userID = ... // ID del usuario que solicita entrar a una partida
socket.emit("enter private board", { body: { name: name, 
                                             password: password,
                                             userId: userId }})
```

### Recibo de respuesta
```js
socket.on("starting private board", (boardId) => {
    ...
})
```

---