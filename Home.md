# Descripción General

¡Bienvenido a la documentación de la API de Checkers Clean!

Nuestra API proporciona funcionalidades para la gestión de usuarios y partidas de juegos. Aquí hay una breve descripción de sus principales características:

## Gestión de Usuarios

Nuestra API permite el registro y la autenticación de usuarios de forma segura a través de HTTPS. Tras iniciar sesión exitosamente, se otorga un token de acceso que puede ser utilizado para autorizar las solicitudes posteriores a la API.

## Gestión de Partidas

La API facilita la gestión de partidas de juegos mediante sockets, permitiendo la interacción en tiempo real entre los jugadores. Está diseñada para admitir múltiples salas de juego simultáneamente, proporcionando una experiencia de juego dinámica y escalable.

## Almacenamiento de Datos

Todos los datos relacionados con usuarios y partidas se almacenan de forma segura en una base de datos NoSQL MongoDB. Esto garantiza una persistencia confiable y eficiente de la información del juego.