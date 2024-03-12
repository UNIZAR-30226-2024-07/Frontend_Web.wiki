> [Fuente](https://github.com/ErickKS/vite-react-router)

El problema de los routers en el proyecto se soluciona poniendo *'/Frontend_Web'*

Para solucionar esto se ha creado un fichero en `src/constants.jsx`

``` js
// Constante de la raiz del proyecto
const root = '/Frontend_Web/';

export default root;
```

Esto es porque la raíz en el proyecto no será `/` sino `'/Frontend_Web'`. Entonces habrá que poner la raíz con la constante declarada. Para ello habrá que hacer un import de constants.jsx.

``` js
// Hay que poner la ruta al fichero `src/constants.jsx`
import root from '../constants'
```
 Aquí un ejemplo:

``` js
import {Route, BrowserRouter, Routes} from "react-router-dom"
import Registro from '../Pages/Registro'
import Home from '../Pages/Home'
import root from '../constants'
import InicioSesion from "../Pages/InicioSesion"

const RouterPrincipal = () => {
    return (
        <BrowserRouter>
            <Routes>
                <Route path={root} element={<Home/>} ></Route>
                <Route path={root + 'registro'} element={<Registro/>}></Route>
                <Route path={root + 'inicioSesion'} element={<InicioSesion/>}></Route>
            </Routes>
        </BrowserRouter>
    )
}

export default RouterPrincipal
```
