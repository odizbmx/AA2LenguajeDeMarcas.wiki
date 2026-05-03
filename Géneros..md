# Géneros

Endpoints para gestionar los géneros de videojuegos. Las operaciones de lectura son públicas, las de escritura requieren autenticación.

## Listar géneros

Devuelve todos los géneros ordenados alfabéticamente por nombre.

**Endpoint:** `GET /api/generos`

**Respuesta (200):**

```json
[
  {
    "id": 1,
    "nombre": "Acción",
    "descripcion": "Juegos de acción rápida y combate"
  },
  {
    "id": 3,
    "nombre": "Estrategia",
    "descripcion": "Juegos de planificación y gestión"
  },
  {
    "id": 2,
    "nombre": "RPG",
    "descripcion": "Juegos de rol con historia profunda"
  }
]
```

## Obtener género por ID

**Endpoint:** `GET /api/generos/:id`

**Respuesta (200):**

```json
{
  "id": 1,
  "nombre": "Acción",
  "descripcion": "Juegos de acción rápida y combate"
}
```

**Errores:**

| Código | Motivo               |
|--------|----------------------|
| 404    | Género no encontrado |

## Crear género

🔒 **Requiere autenticación**

**Endpoint:** `POST /api/generos`

**Cuerpo (JSON):**

```json
{
  "nombre": "Aventura",
  "descripcion": "Juegos de aventura y exploración"
}
```

**Respuesta exitosa (201):**

```json
{
  "id": 4,
  "nombre": "Aventura",
  "descripcion": "Juegos de aventura y exploración"
}
```

**Errores:**

| Código | Motivo                                  |
|--------|-----------------------------------------|
| 400    | Validación fallida o nombre duplicado   |
| 401    | No autenticado                          |

## Editar género

🔒 **Requiere autenticación**

**Endpoint:** `PUT /api/generos/:id`

**Cuerpo (JSON):** mismo que en POST.

**Respuesta exitosa (200):** el género actualizado.

**Errores:**

| Código | Motivo               |
|--------|----------------------|
| 400    | Validación fallida   |
| 401    | No autenticado       |
| 404    | Género no encontrado |

## Eliminar género

🔒 **Requiere autenticación**

**Endpoint:** `DELETE /api/generos/:id`

**Respuesta exitosa (200):**

```json
{ "mensaje": "Género eliminado correctamente" }
```

**Errores:**

| Código | Motivo                                          |
|--------|-------------------------------------------------|
| 400    | El género tiene juegos asociados (no se puede eliminar) |
| 401    | No autenticado                                  |
| 404    | Género no encontrado                            |

## Reglas de validación

| Campo        | Regla                |
|--------------|----------------------|
| nombre       | obligatorio, único   |
| descripcion  | opcional             |