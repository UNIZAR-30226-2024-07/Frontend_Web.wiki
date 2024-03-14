> [Fuente](https://github.com/ErickKS/vite-react-router)

El problema de los routers en el proyecto se soluciona poniendo *'/Frontend_Web'*

Para solucionar esto se ha creado un fichero en `src/constants.jsx`

``` js
// Constantes 
const constants = {
    // Raiz del proyecto
    root: '/Frontend_Web/',

    // Api
    dirApi: 'https://backend-uf65.onrender.com'
}

export default constants;
```

Esto es porque la raíz en el proyecto no será `/` sino `'/Frontend_Web'`. Entonces habrá que poner la raíz con la constante declarada. Para ello habrá que hacer un import de constants.jsx.

``` js
// Hay que poner la ruta al fichero `src/constants.jsx`
import constants from '../constants'
```
 Aquí un ejemplo:

``` js
import {Route, BrowserRouter, Routes} from "react-router-dom"
import Registro from '../Pages/Registro'
import Home from '../Pages/Home'
import constants from '../constants'
import InicioSesion from "../Pages/InicioSesion"

import EjemploSubidaFoto from "../Pages/EjemploSubidaFoto"


const RouterPrincipal = () => {
    return (
        <BrowserRouter>
            <Routes>
                <Route path={constants.root} element={<Home/>} ></Route>
                <Route path={constants.root + 'registro'} element={<Registro/>}></Route>
                <Route path={constants.root + 'inicioSesion'} element={<InicioSesion/>}></Route>

                <Route path={constants.root + 'ejemploSubidaFoto'} element={<EjemploSubidaFoto/>}></Route>

            </Routes>
        </BrowserRouter>
    )
}

export default RouterPrincipal
```
