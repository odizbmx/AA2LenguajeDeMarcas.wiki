# Reseñas

Endpoints para gestionar las reseñas de los juegos. Cada reseña pertenece a un juego (relación FK).

## Listar todas las reseñas

Devuelve todas las reseñas con el título del juego al que pertenecen, ordenadas por fecha (más recientes primero).

**Endpoint:** `GET /api/resenas`

**Respuesta (200):**

```json
[
  {
    "id": 3,
    "juego_id": 3,
    "autor": "Carlos",
    "puntuacion": 10,
    "comentario": "El mejor juego de acción que he jugado",
    "fecha": "2024-03-10",
    "juego_titulo": "God of War"
  },
  {
    "id": 2,
    "juego_id": 1,
    "autor": "María",
    "puntuacion": 9,
    "comentario": "Increíble historia y mundo abierto",
    "fecha": "2024-02-03",
    "juego_titulo": "The Witcher 3"
  }
]
```

## Listar reseñas de un juego

Devuelve todas las reseñas asociadas a un juego concreto.

**Endpoint:** `GET /api/resenas/juego/:juegoId`

**Respuesta (200):**

```json
[
  {
    "id": 1,
    "juego_id": 1,
    "autor": "Juan",
    "puntuacion": 10,
    "comentario": "Obra maestra absoluta",
    "fecha": "2024-01-15"
  }
]
```

## Obtener reseña por ID

**Endpoint:** `GET /api/resenas/:id`

**Respuesta (200):** un objeto con los mismos campos que arriba, incluyendo `juego_titulo`.

**Errores:**

| Código | Motivo                |
|--------|-----------------------|
| 404    | Reseña no encontrada  |

## Crear reseña

🔒 **Requiere autenticación**

**Endpoint:** `POST /api/resenas`

**Cuerpo (JSON):**

```json
{
  "juego_id": 1,
  "autor": "Pedro",
  "puntuacion": 9,
  "comentario": "Muy buena historia y gráficos"
}
```

> La fecha se genera automáticamente en el servidor (formato `YYYY-MM-DD`), no hay que enviarla.

**Respuesta exitosa (201):**

```json
{
  "id": 4,
  "juego_id": 1,
  "autor": "Pedro",
  "puntuacion": 9,
  "comentario": "Muy buena historia y gráficos",
  "fecha": "2024-04-28"
}
```

**Errores:**

| Código | Motivo                                       |
|--------|----------------------------------------------|
| 400    | Validación fallida o el juego no existe      |
| 401    | No autenticado                               |

## Editar reseña

🔒 **Requiere autenticación**

**Endpoint:** `PUT /api/resenas/:id`

**Cuerpo (JSON):** mismo que en POST. La fecha original se mantiene, no se actualiza.

## Eliminar reseña

🔒 **Requiere autenticación**

**Endpoint:** `DELETE /api/resenas/:id`

**Respuesta exitosa (200):**

```json
{ "mensaje": "Reseña eliminada correctamente" }
```

## Reglas de validación

| Campo       | Regla                          |
|-------------|--------------------------------|
| juego_id    | entero >= 1, debe existir      |
| autor       | obligatorio                    |
| puntuacion  | entero entre 1 y 10            |
| comentario  | opcional                       |