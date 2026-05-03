# Códigos de estado HTTP

La API sigue las convenciones REST estándar para los códigos de respuesta. Esta página resume cuándo se devuelve cada uno y qué significa.

## Códigos de éxito

| Código | Nombre   | Cuándo se devuelve                                    |
|--------|----------|-------------------------------------------------------|
| 200    | OK       | Petición correcta (GET, PUT, DELETE)                  |
| 201    | Created  | Recurso creado correctamente (POST)                   |

## Códigos de error del cliente

| Código | Nombre        | Cuándo se devuelve                                              |
|--------|---------------|-----------------------------------------------------------------|
| 400    | Bad Request   | Datos inválidos, validación fallida o restricción incumplida    |
| 401    | Unauthorized  | Falta el token de autenticación o es incorrecto                 |
| 404    | Not Found     | El recurso solicitado no existe                                 |

## Códigos de error del servidor

| Código | Nombre                | Cuándo se devuelve                  |
|--------|-----------------------|-------------------------------------|
| 500    | Internal Server Error | Error inesperado en el servidor     |

## Formato de los errores

Todas las respuestas de error vienen en formato JSON con la siguiente estructura:

```json
{
  "error": "Descripción del problema"
}
```

En el caso de errores de validación de `express-validator`, la respuesta incluye un array con todos los errores encontrados:

```json
{
  "errores": [
    {
      "msg": "El título es obligatorio",
      "path": "titulo",
      "location": "body"
    },
    {
      "msg": "El año debe estar entre 1970 y 2030",
      "path": "anio",
      "location": "body"
    }
  ]
}
```

## Ejemplos de uso

### 200 OK

`GET /api/juegos` → devuelve la lista de juegos.

### 201 Created

`POST /api/generos` con datos válidos → género creado.

### 400 Bad Request

`POST /api/juegos` sin el campo `titulo` → validación fallida.

`DELETE /api/generos/1` cuando el género tiene juegos asociados.

### 401 Unauthorized

`POST /api/juegos` sin la cabecera `Authorization`.

### 404 Not Found

`GET /api/juegos/9999` cuando ese juego no existe.