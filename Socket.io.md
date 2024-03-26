La documentación de Socket.io es bastante buena. Esto es un resumen de lo que se utiliza en el servidor. La información se extrajo de https://socket.io/

**Import necesario (React):**

```js
import io from "socket.io-client"
```

---
# Esquema de envío y recibo de eventos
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
# Ejemplo

```jsx
import axios from "../api/axios"
import { useEffect, useState } from "react"
import io from "socket.io-client"
import { useAuth } from "../Context/AuthContext"

const endPoint = "http://localhost:8080"
let socket

const PruebaMatch = () => {
    const [namePriv, setNamePriv] = useState("")
    const [passwdPriv, setPasswdPriv] = useState("")
    const [bankLevel, setBankLevel] = useState("")
    const [numPlayers, setNumPlayers] = useState("")
    const [bet, setBet] = useState("")

    const [tituloVisible, setTituloVisible] = useState(false)
    const [partidasPublicas, setPartidasPublicas] = useState([])
    const { user } = useAuth()

    const partidaPublica = (partida) => {
        socket.emit("enter public board", { body: { typeId: partida._id,
                                                    userId: user._id }})
    }

    const getPartidasPublicas = async () => {
        try {
            const response = await axios.get('/publicBoardType/getAll')
            if (response.status !== 200) {
                return console.error(response.data)
            }
    
            setPartidasPublicas(response.data.publicBoardTypes)
        } catch (e) {
            console.error("Error al pedir las partidas. " + e.message)
        }
    }

    const crearPriv = async (event) => {
        event.preventDefault(); // Evitar que el formulario se envíe
        socket.emit("create private board", { body: { name: namePriv,
                                                      password: passwdPriv,
                                                      bankLevel: bankLevel,
                                                      numPlayers: numPlayers,
                                                      bet: bet,
                                                      userId: user._id}})
    }

    const joinPrivada = async (event) => {
        event.preventDefault(); // Evitar que el formulario se envíe
        socket.emit("enter private board", { body: { name: namePriv, 
                                                     password: passwdPriv,
                                                     userId: user._id}})
    }

    useEffect(() => {
        getPartidasPublicas()
    })

    useEffect(() => {
        socket = io(endPoint)

        socket.on("SC", () => {
            console.log("SC recibido")
            setTituloVisible(!tituloVisible)
        })

        socket.on("starting public board", (boardId) => {
            console.log("Que empieza la partida")
            setTituloVisible(!tituloVisible)
            console.log(boardId)
        })

        socket.on("starting private board", (boardId) => {
            console.log("Partida Privada a punto de comenzar")
            setTituloVisible(!tituloVisible)
            console.log(boardId)
        })
    }, []) // Se ejecuta solo una vez cuando el componente se monta

    return (
        <div>
            <div>
                { tituloVisible ? (
                    <p style={{color: 'black'}}> BlackJack </p>
                ) : (
                    <p>  </p>
                ) 
                }
            </div>

            <button type="submit" className="matchPublic" onClick={partidaPublica}>
                Solicitar partida pública
            </button>

            <div>
                {partidasPublicas.map(partida => (
                    <button key={partida._id} onClick={() => partidaPublica(partida)}>
                        {partida.name}
                    </button>
                ))}
            </div>

            <form>
                <p> Nombre de la partida privada </p>
                <input
                    type="text"
                    value={namePriv}
                    onChange={(e) => setNamePriv(e.target.value)}
                />
                <p> Contraseña de la partida privada </p>
                <input
                    type="text"
                    value={passwdPriv}
                    onChange={(e) => setPasswdPriv(e.target.value)}
                />
                <p> Nivel de la banca </p>
                <input
                    type="text"
                    value={bankLevel}
                    onChange={(e) => setBankLevel(e.target.value)}
                />
                <p> Número de jugadores </p>
                <input
                    type="text"
                    value={numPlayers}
                    onChange={(e) => setNumPlayers(e.target.value)}
                />
                <p> Apuesta fija </p>
                <input
                    type="text"
                    value={bet}
                    onChange={(e) => setBet(e.target.value)}
                />
                
                <button onClick={(e) => crearPriv(e)}>Crear Partida</button>
                <button onClick={(e) => joinPrivada(e)}>Entrar Partida</button>
            </form>
        </div>
    )
}

export default PruebaMatch
```
