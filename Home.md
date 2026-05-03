# 🎮 Biblioteca de Videojuegos — Wiki

Bienvenido a la documentación de la API REST de la **Biblioteca de Videojuegos**.

Esta wiki contiene la especificación completa de los endpoints disponibles, ejemplos de uso y formato de respuesta.

## Índice

- [Autenticación](Autenticación)
- [Géneros](Géneros)
- [Juegos](Juegos)
- [Reseñas](Reseñas)
- [Códigos de estado](Códigos-de-estado)

## URL base

Todos los endpoints están bajo:

http://localhost:3000/api

## Formato de las peticiones

- Las peticiones que envían datos JSON usan la cabecera `Content-Type: application/json`.
- La subida de imágenes (en juegos) usa `multipart/form-data`.
- Las rutas protegidas requieren la cabecera `Authorization: Basic <token>`, donde el token es el resultado de `base64(usuario:contraseña)`.
