### Crear Usuario - Método POST

**Endpoint:** `/api/users`

**JSON de Entrada:**

```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "password": "password123"
}
```
Este JSON representa los datos necesarios para crear un nuevo usuario.

### Iniciar Sesión de Usuario - Método POST

**Endpoint:** `/api/authenticate`

**JSON de Entrada:**

```json
{
  "email": "john.doe@example.com",
  "password": "password123"
}
```
Este JSON contiene las credenciales de un usuario para iniciar sesión.

### Obtener un Usuario - Método GET

**Endpoint:** `/api/users/:id`

**JSON de Salida:**

```json
{
  "_id": "60985d52bdc10c6cf4f7c8e1",
  "name": "John Doe",
  "email": "john.doe@example.com"
}
```
Este JSON muestra los detalles de un usuario específico.

### Obtener Todos los Usuarios - Método GET

**Endpoint:** `/api/users`

**JSON de Salida:**

```json
[
  {
    "_id": "60985d52bdc10c6cf4f7c8e1",
    "name": "John Doe",
    "email": "john.doe@example.com"
  },
  {
    "_id": "60985e93bdc10c6cf4f7c8e2",
    "name": "Jane Smith",
    "email": "jane.smith@example.com"
  }
]
```
Este JSON muestra los detalles de todos los un usuarios.
