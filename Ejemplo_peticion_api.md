- Para realizar cualquier petición se utilizará `axios`. Así que para ello habrá que importarlo desde api/axios

``` js
try {
     // Importarlo (hay que poner la ruta relativa)
     import axios from '../api/axios'
} catch (error) {
     console.error('Error:', error);
}
```

## Ejemplo POST

```js
try {
     const response = await axios.post('/user/login', {
        nick: "Usuario1",
        password: "Usuario1"
     })
     if (response.status !== 200) {
        console.log("Fallo al obtener un avatar: ", response.data);
        throw new Error('Error al obtener un avatar');
     }
     console.log('Avatar:', response.data);     // IMprime toda la información (incluido message y status)
     // Hacer lo que sea con la información
     // En este caso la información se encontraría en response.data.avatar
} catch (error) {
     console.error('Error:', error);
}
```

## Ejemplo GET

```js
try {
     const response = await axios.get(`/avatar/avatarById/${avatarId}`)
     if (response.status !== 200) {
        console.log("Fallo al obtener un avatar: ", response.data);
        throw new Error('Error al obtener un avatar');
     }
     console.log('Avatar:', response.data);     // IMprime toda la información (incluido message y status)
     // Hacer lo que sea con la información
     // En este caso la información se encontraría en response.data.avatar
} catch (error) {
     console.error('Error:', error);
}
```

```js
try {
     const response = await axios.get('/avatar/getAllAvatars')
     if (response.status !== 200) {
        console.log("Fallo al obtener Avatares: ", response.data);
        throw new Error('Error al obtener avatares');
     }
     console.log('Avatares:', response.data.avatar);
} catch (error) {
     console.error('Error:', error);
}
```

## Ejemplo DELETE

```js
try {
     const response = await axios.delete(`/avatar/eliminate/${avatarId}`)
     if (response.status !== 200) {
        console.log("Fallo al eliminar un avatar: ", response.data);
        throw new Error('Error al eliminar un avatar');
     }
     console.log('Respuesta:', response.data);
} catch (error) {
     console.error('Error:', error);
}
```