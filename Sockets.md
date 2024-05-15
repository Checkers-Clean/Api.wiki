Este módulo proporciona funcionalidades para la gestión de conexiones de sockets en una aplicación de juegos en tiempo real. Se integra con la biblioteca `jsonwebtoken` para autenticar y autorizar a los usuarios, y se comunica con un modelo de base de datos que incluye juegos y usuarios.

#### Eventos de Socket

- **connection**: Maneja la conexión de clientes al servidor.

- **disconnect**: Maneja la desconexión de clientes del servidor.

- **token**: Recibe un token de autenticación del cliente.

- **crear-sala**: Crea una nueva sala de juego.

- **unirse-a-sala**: Permite a un usuario unirse a una sala existente.

- **salir-de-sala**: Permite a un usuario salir de una sala.

- **prueba**: Un evento de prueba para verificar la conexión del cliente.

- **move**: Recibe un movimiento de un jugador en un juego.

- **fin-de-partida**: Informa cuando un juego ha terminado.

#### Funciones Exportadas

```javascript
module.exports = function(io) {...}
```

Esta función es la entrada principal al módulo y se espera que se pase un objeto io de Socket.IO como argumento.

#### Funciones Auxiliares

```javascript
function getUserIdFromToken(token, secretKey) {...}

function addSocketIdToToken(token, socketId) {...}

function addIdGameToToken(token, gameId) {...}
```

Estas funciones auxiliares se utilizan para realizar operaciones como extraer el ID de usuario de un token JWT o agregar información adicional al token.

## Notas Importantes
* Se requiere la instalación y configuración de la biblioteca jsonwebtoken.
* Asegúrate de ajustar las funciones según la estructura de tu aplicación y modelo de datos.



