# Autenticación

La API utiliza **JWT Bearer Token**. Incluye el token en la cabecera de cada petición autenticada:

```
Authorization: Bearer {token}
```

El token se obtiene mediante el endpoint de login y tiene una duración limitada. Usa el endpoint de refresh para renovarlo sin que el usuario vuelva a hacer login.

## Modelo

### LoginResponse
| Campo | Tipo | Descripción |
|-------|------|-------------|
| `token` | `string` | JWT de acceso |
| `refreshToken` | `guid` | Token para renovar la sesión |

---

## Endpoints

### 1. Login
**POST** `/api/auths/login`

Autentica al usuario y devuelve un JWT y un refresh token. El campo `username` acepta tanto nombre de usuario como email.

**Acceso:** Público

**Body:**
```json
{
  "username": "string",
  "password": "string"
}
```

**Respuesta 200:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

**Errores:**
| Código | Error | Descripción |
|--------|-------|-------------|
| 400 | `InvalidCredentials` | Usuario o contraseña incorrectos |
| 400 | `IdentityUser.EmailNotConfirmed` | La cuenta no ha sido confirmada por email |

---

### 2. Refresh Token
**POST** `/api/auths/refresh`

Renueva el JWT usando el refresh token. Devuelve un nuevo par token/refreshToken.

**Acceso:** Público

**Body:**
```json
{
  "refreshToken": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

**Respuesta 200:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d"
}
```

**Errores:**
| Código | Error | Descripción |
|--------|-------|-------------|
| 400 | `IdentityUser.InvalidToken` | El refresh token no pertenece a ningún usuario |
| 400 | `IdentityUser.SessionExpired` | La sesión ha expirado |

---

### 3. Recuperar contraseña
**POST** `/api/auths/forgot-password`

Envía un email con el enlace para restablecer la contraseña. Por seguridad, siempre devuelve `204` independientemente de si el email existe o no.

**Acceso:** Público

**Body:**
```json
{
  "email": "usuario@ejemplo.com"
}
```

**Respuesta:** `204 No Content`

---

### 4. Restablecer contraseña
**POST** `/api/auths/reset-password`

Establece una nueva contraseña usando el token recibido por email.

**Acceso:** Público

**Body:**
```json
{
  "email": "usuario@ejemplo.com",
  "token": "string",
  "newPassword": "string"
}
```

**Respuesta:** `204 No Content`

**Errores:**
| Código | Error | Descripción |
|--------|-------|-------------|
| 404 | `IdentityUser.NotFoundByEmail` | No existe usuario con ese email |
| 400 | `User.InvalidToken` | El enlace ha expirado o no es válido |

---

### 5. Cambiar contraseña
**POST** `/api/auths/change-password`

Cambia la contraseña del usuario autenticado.

**Acceso:** Autenticado

**Body:**
```json
{
  "oldPassword": "string",
  "newPassword": "string"
}
```

**Respuesta:** `204 No Content`

**Errores:**
| Código | Error | Descripción |
|--------|-------|-------------|
| 400 | `InvalidCredentials` | Contraseña actual incorrecta |

---

### 6. Confirmar email
**GET** `/api/auths/confirm-email?token={token}&email={email}`

Confirma la cuenta del usuario mediante el enlace recibido por email al registrarse.

**Acceso:** Público

**Query params:**
| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `token` | `string` | Token de confirmación |
| `email` | `string` | Email del usuario |

**Respuesta:** `204 No Content`

---

### 7. Reenviar confirmación
**POST** `/api/auths/resend-confirmation`

Reenvía el email de confirmación de cuenta. Por seguridad, siempre devuelve `204` independientemente de si el email existe o ya está confirmado.

**Acceso:** Público

**Body:**
```json
{
  "email": "usuario@ejemplo.com"
}
```

**Respuesta:** `204 No Content`