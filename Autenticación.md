# Autenticación

La API utiliza autenticación HTTP Basic. Solo las operaciones de lectura (GET) son públicas; las de escritura (POST, PUT, DELETE) requieren un token de autenticación.

## Login

Inicia sesión y devuelve un token que el cliente debe guardar.

**Endpoint:** `POST /api/auth/login`

**Cuerpo (JSON):**

```json
{
  "username": "admin",
  "password": "admin123"
}
```

**Respuesta exitosa (200):**

```json
{
  "mensaje": "Login correcto",
  "token": "YWRtaW46YWRtaW4xMjM=",
  "username": "admin"
}
```

**Respuestas de error:**

| Código | Motivo                              |
|--------|-------------------------------------|
| 400    | Falta usuario o contraseña          |
| 401    | Usuario o contraseña incorrectos    |

## Uso del token

Una vez obtenido el token, hay que enviarlo en la cabecera `Authorization` de cada petición protegida:

Authorization: Basic YWRtaW46YWRtaW4xMjM=

El token es simplemente `usuario:contraseña` codificado en **base64**. Si el token es inválido o falta, la API responde con `401 Unauthorized`.

## Usuario por defecto

| Usuario | Contraseña |
|---------|------------|
| admin   | admin123   |
