# Juegos

Endpoints para gestionar el catálogo de videojuegos. Cada juego pertenece a un género (relación FK) y puede tener una imagen opcional.

## Listar juegos

Devuelve todos los juegos junto con el nombre de su género (mediante JOIN en la BD).

**Endpoint:** `GET /api/juegos`

**Respuesta (200):**

```json
[
  {
    "id": 2,
    "titulo": "Age of Empires IV",
    "desarrollador": "Relic Entertainment",
    "anio": 2021,
    "precio": 49.99,
    "genero_id": 3,
    "imagen": null,
    "genero_nombre": "Estrategia"
  },
  {
    "id": 3,
    "titulo": "God of War",
    "desarrollador": "Santa Monica Studio",
    "anio": 2018,
    "precio": 39.99,
    "genero_id": 1,
    "imagen": "1714303800000.jpg",
    "genero_nombre": "Acción"
  }
]
```

## Obtener juego por ID

**Endpoint:** `GET /api/juegos/:id`

**Respuesta (200):** un objeto con los mismos campos que arriba.

**Errores:**

| Código | Motivo              |
|--------|---------------------|
| 404    | Juego no encontrado |

## Crear juego

🔒 **Requiere autenticación**

**Endpoint:** `POST /api/juegos`

**Formato:** `multipart/form-data` (para soportar la subida opcional de imagen)

**Campos del formulario:**

| Campo         | Tipo    | Obligatorio | Descripción                |
|---------------|---------|-------------|----------------------------|
| titulo        | texto   | sí          | Título del juego           |
| desarrollador | texto   | sí          | Estudio desarrollador      |
| anio          | número  | sí          | Año de lanzamiento (1970-2030) |
| precio        | número  | sí          | Precio en euros (>= 0)     |
| genero_id     | número  | sí          | ID del género asociado     |
| imagen        | archivo | no          | Imagen del juego (max 2MB) |

**Respuesta exitosa (201):**

```json
{
  "id": 4,
  "titulo": "Hollow Knight",
  "desarrollador": "Team Cherry",
  "anio": 2017,
  "precio": 14.99,
  "genero_id": 1,
  "imagen": "1714303800000.png"
}
```

## Editar juego

🔒 **Requiere autenticación**

**Endpoint:** `PUT /api/juegos/:id`

Mismos campos que en crear. Si no se sube imagen nueva, se mantiene la anterior.

## Eliminar juego

🔒 **Requiere autenticación**

**Endpoint:** `DELETE /api/juegos/:id`

⚠️ **Importante:** al eliminar un juego se borran automáticamente todas sus reseñas asociadas (borrado en cascada manual para evitar que la clave foránea falle).

**Respuesta exitosa (200):**

```json
{ "mensaje": "Juego eliminado correctamente (junto con sus reseñas)" }
```

## Acceso a las imágenes

Las imágenes subidas se sirven como archivos estáticos:

GET http://localhost:3000/uploads/<nombre_archivo>


El nombre se obtiene del campo `imagen` del juego.

## Reglas de validación

| Campo         | Regla                            |
|---------------|----------------------------------|
| titulo        | obligatorio                      |
| desarrollador | obligatorio                      |
| anio          | entero entre 1970 y 2030         |
| precio        | número >= 0                      |
| genero_id     | entero >= 1                      |
| imagen        | archivo image/*, máximo 2 MB     |
