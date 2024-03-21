Para que una pagina de un listado (por ejemplo la pagina donde se listan las solicitudes de amigos), cuando se acepta o rechaza una amistad, ese cuadradito del usuario debereía desaparecer de la lista. Si no se utiliza un `context` no desaparecerá al menos que se refresque la pagina. Es decir, al menos que se vuelva a renderizar la página y en su defecto vuelva a llamar a la API para que devuelva el listado de solicitues de amigos, donde ahí ya no estará esa solicitud aceptada o rechazada anteriormente.

Para conseguir que al eliminar o añadir algo a la lista aparezca automáticamente, hay que utilizar el `context`. A continuación voy a pegar algunos ejemplos de como crearlo y utilizarlo. En este repositorio [Respositorio_Ejemplo](https://github.com/Flavio-Tolosana/MERN-Stack-Tutorial), tenéis todo el código. Dicho repositorio está sacado de este curso (si tenéis dudas mirad el vídeo donde lo explican) [Videos](https://www.youtube.com/playlist?list=PL4cUxeGkcC9iJ_KkrkBZWZRHVwnzLIoUE)

---

1. Crear el context. Se crea un alamcenamiento en local de la lista de cosas. Cuando esta lista en local sea modificada se avisará mediante el dispatch.

``` js
import { createContext, useReducer } from "react";

export const WorkoutsContext = createContext()

// Mantener localstorage sincronizado con BD
export const workoutsReducer = (state, action) => {
    switch (action.type) {
        case 'SET_WORKOUTS':
            return {
                workouts: action.payload
            }
        case 'CREATE_WORKOUT':
            return {
                workouts: [action.payload, ...state.workouts]
            }
        case 'DELETE_WORKOUT':
            return {
                workouts: state.workouts.filter((w) => w._id !== action.payload._id)
            }
        default:
            return state
    }
}

export const WorkoutsContextProvider = ({children}) => {

    const [state, dispatch] = useReducer(workoutsReducer, {
        workouts: null
    })

    return (
        <WorkoutsContext.Provider value={{...state, dispatch}}>
            {children}
        </WorkoutsContext.Provider>
    )
}

export default WorkoutsContextProvider
```

2. Crear hook para utilizar el context

```js
import { useContext } from "react";
import { WorkoutsContext } from "../context/WorkoutsContext.jsx";

export const useWorkoutContext = () => {
    const context = useContext(WorkoutsContext)

    if (!context) {
        throw Error('useWorkoutsContext must be used inside an WorkoutsContextProvider')
    }

    return context
}

export default useWorkoutContext
```

3. Envolver el router con el contextProvider

``` js
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import WorkoutsContextProvider from './context/WorkoutsContext.jsx'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <WorkoutsContextProvider>
      <App />
    </WorkoutsContextProvider>
  </React.StrictMode>
)

```

4. Utilizar el context donde tengamos el listado de las cosas. Con el hook useEffect estamos pendientes si se produce un cambio en dispatch, es decir, si cambia algun elemento de la lista que tenemos almacenada. De ser así hará una petición a la API para volver a renderizar el contenido.

``` js
import { useEffect, useState } from "react"
import { useWorkoutContext } from "../hooks/useWorkoutContext"

// components
import WorkoutDetails from '../components/WorkoutDetails'
import WorkoutForm from "../components/WorkoutForm"

const Home = () => {

const {workouts, dispatch} = useWorkoutContext()

    useEffect(() => {
        const fechtWorkouts = async () => {
            const response = await fetch('/api/workouts/')
            const json = await response.json()

            if (response.ok) {
                dispatch({
                    type: 'SET_WORKOUTS',
                    payload: json
                })
            }
        }
        fechtWorkouts()
    }, [dispatch])

    return (
        <>
        <div className="home">
            <div className="workouts">
                {workouts && workouts.map((workout) => (
                    <WorkoutDetails 
                        key={workout._id}
                        workout={workout}
                    />
                ))}
            </div>
            <WorkoutForm />
        </div>
        <img src={image} /> <br/>
        <button className='button' onClick={handleClick}>Cambiar de imagen</button>
        </>
    )
}

export default Home
```