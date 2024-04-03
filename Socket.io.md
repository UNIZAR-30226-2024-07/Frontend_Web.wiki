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
# Funcionamiento Chat
## Envío de mensaje
```jsx
const sendMessage = async (event) => {
    socket.emit("new private message", { body: { boardId: boardId,
                                                 userId: user._id,
                                                 message: newMessage }})
    setNewMessage("")
}
```

## Recibo de mensajes
```jsx
useEffect(() => {
    socket.on("new message", (args) => {
        const message = args.message
        const name = args.name
        const userId = args.userId
    
        setMessages(prevMessages => [
            ...prevMessages,
            { message, name, userId }
        ])
    })
}, [])
```

```jsx
<div>
   {/* Renderizar cada mensaje */}
   {messages.map((message, index) => (
      <div className="message" key={index}>
         <p className="emitter">{message.userId === user._id ? 'Yo' : message.name }</p>
         <p className="content">{message.message}</p>
      </div>
   ))}
</div>
                
<form>
   <input
      type="text"
      value={newMessage}
      onChange={(e) => setNewMessage(e.target.value)}
   />
   <button onClick={(e) => sendMessage(e)}> Enviar </button>
</form>
```

---
# Ejemplo

```jsx
// Imports
import axios from "../api/axios"
import { useEffect, useState } from "react"
import constants from '../constants'
import io from "socket.io-client"
import { useAuth } from "../Context/AuthContext"
import "../css/PruebaMatch.css"

// Variable que se usará para la gestión de la conexión
let socket

const PruebaMatch = () => {
    const [page, setPage] = useState(0)
    const { user } = useAuth()

    ////////////////////////////////////////////////////////////////////////////
    // Page = 0
    ////////////////////////////////////////////////////////////////////////////
    const [namePriv, setNamePriv] = useState("") // Nombre de la mesa privada
    const [passwdPriv, setPasswdPriv] = useState("") // Contraseña de la mesa privada
    const [bankLevel, setBankLevel] = useState("") // Nombre del nivel de la banca de la partida privada
    const [numPlayers, setNumPlayers] = useState("") // Número de jugadores de la partida privada
    const [bet, setBet] = useState("") // Apuesta fija de la partida privada

    const [partidasPublicas, setPartidasPublicas] = useState([]) // Lista de partidas públicas
    const [torneos, setTorneos] = useState([]) // Lista de torneos existentes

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

    const getTorneos = async () => {
        try {
            const response = await axios.get('/tournament/getAll')
            if (response.status !== 200) {
                return console.error(response.data)
            }

            setTorneos(response.data.tournaments)
        } catch (e) {
            console.error("Error al pedir las torneos. " + e.message)
        }
    }

    useEffect(() => {
        getPartidasPublicas()
        getTorneos()
    }, [])

    ////////////////////////////////////////////////////////////////////////////
    // Page = 1
    ////////////////////////////////////////////////////////////////////////////
    const partidaPublica = (partida) => {
        setPage(1)
        socket.emit("enter public board", { body: { typeId: partida._id, userId: user._id }})
    }


    const crearPriv = async (event) => {
        setPage(1)
        event.preventDefault(); // Evitar que el formulario se envíe
        socket.emit("create private board", { body: { name: namePriv,
                                                      password: passwdPriv,
                                                      bankLevel: bankLevel,
                                                      numPlayers: numPlayers,
                                                      bet: bet,
                                                      userId: user._id}})
    }

    const joinPrivada = async (event) => {
        setPage(1)
        event.preventDefault(); // Evitar que el formulario se envíe
        socket.emit("enter private board", { body: { name: namePriv, 
                                                     password: passwdPriv,
                                                     userId: user._id}})
    }

    const jugarTorneo = async (torneo) => {
        setPage(1)
        try {
            const response = await axios.put('/tournament/enterTournament/' + torneo._id)
            if (response.status !== 200) {
                return console.error(response.data)
            }

            console.log(response)

            socket.emit("enter tournament board", { body: { tournamentId: torneo._id,
                                                            userId: user._id }})

        } catch (e) {
            console.error(e.message)
        }
    }


    ////////////////////////////////////////////////////////////////////////////
    // Page = 2
    ////////////////////////////////////////////////////////////////////////////
    const [boardId, setBoardId] = useState("")

    const [newMessage, setNewMessage] = useState("")
    const [messages, setMessages] = useState([])

    const sendMessage = async (event) => {
        event.preventDefault()
        console.log("ID Board: " + boardId)
        console.log("Mensaje: " + newMessage)
        console.log("ID User: " + user._id)    
        socket.emit("new private message", { body: { boardId: boardId,
                                                     userId: user._id,
                                                     message: newMessage }})
        console.log(messages)
        setNewMessage("")
    }

    useEffect(() => {
        socket = io(constants.dirApi)

        socket.on("starting public board", (boardId) => {
            console.log("Que empieza la partida")
            setPage(2)
            setBoardId(boardId)
        })

        socket.on("starting private board", (boardId) => {
            console.log("Partida Privada a punto de comenzar")
            setPage(2)
            setBoardId(boardId)
        })

        socket.on("starting tournament board", (boardId) => {
            console.log("Partida de torneo a punto de comenzar")
            setPage(2)
            setBoardId(boardId)
        })

        socket.on("new message", (args) => {
            console.log("Llega mensaje")
            const message = args.message
            const name = args.name
            const userId = args.userId
            console.log(name)
            // Se añade al messages el mensaje message junto con su emisor
            // 'userId' si no es el mismo usuario
            setMessages(prevMessages => [
                ...prevMessages,
                { message, name, userId }
            ])
        })

    }, []) // Se ejecuta solo una vez cuando el componente se monta


    return (
        <>
        {page === 0 ? (
            <div>
                <div>
                    <p> Lista de partidas públicas </p>
                    {partidasPublicas.map(partida => (
                        <button key={partida._id} onClick={() => partidaPublica(partida)}>
                            {partida.name}
                        </button>
                    ))}
                </div>

                <div>
                    <p> Lista de torneos </p>
                    {torneos.map(torneo => (
                        <button key={torneo._id} onClick={() => jugarTorneo(torneo)}>
                            {torneo.name}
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
        ) : page === 1 ? (
            <div>
                <h1 className="cargando"> Cargando... </h1>
            </div>
        ) : (
            <div>
                <div>
                    {/* Renderizar cada mensaje */}
                    {messages.map((message, index) => (
                        <div className="message" key={index}>
                            <p className="emitter">{message.userId === user._id ? 'Yo' : message.name }</p>
                            <p className="content">{message.message}</p>
                        </div>
                    ))}
                </div>
                
                <form>
                    <input
                        type="text"
                        value={newMessage}
                        onChange={(e) => setNewMessage(e.target.value)}
                    />
                    <button onClick={(e) => sendMessage(e)}> Enviar </button>
                </form>

            </div>
        )}
        </>
    )
}

export default PruebaMatch
```
