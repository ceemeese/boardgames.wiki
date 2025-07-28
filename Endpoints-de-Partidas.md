## Descripción General

La entidad **Games** gestiona las partidas del sistema, representando instancias específicas de juegos de mesa que pueden ser jugadas por usuarios. Cada partida está asociada a un boardgame específico y puede tener múltiples jugadores asignados a través de la tabla intermedia `gamesUsers`.

## Estructura de Datos

### Modelo Game

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | Integer | Identificador único de la partida (autoincremental) |
| `name` | String | Nombre personalizado de la partida |
| `boardgameId` | Integer | ID del juego de mesa asociado (FK a boardgames) |

### Modelo Game con Información Extendida

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | Integer | Identificador único de la partida |
| `name` | String | Nombre personalizado de la partida |
| `boardgameId` | Integer | ID del juego de mesa asociado |
| `boardgameName` | String | Nombre del juego de mesa |
| `numPlayers` | Integer | Número de jugadores registrados en la partida |

### Modelo Game Player

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | Integer | ID del usuario |
| `alias` | String | Alias del usuario participante |

## Endpoints

### 1. Obtener jugadores de una partida

**GET** `/game-info/:id/players`

Obtiene la lista de jugadores registrados en una partida específica.

#### Parámetros
- `id` (path): ID de la partida

#### Validaciones
- El ID debe ser un número entero válido

#### Respuesta exitosa (200)
```json
[
  {
    "id": 1,
    "alias": "juanp"
  },
  {
    "id": 2,
    "alias": "mariag"
  }
]
```

#### Respuestas de error

**Error de validación (400)**
```json
{
  "status": "Error",
  "message": [
    {
      "field": "id",
      "message": "Invalid ID"
    }
  ]
}
```

**No encontrada (404)**
```json
{
  "status": "No encontrada",
  "message": "Partida no encontrada"
}
```

**Error del servidor (500)**
```json
{
  "message": "Error interno del servidor"
}
```

### 2. Obtener todas las partidas con información completa

**GET** `/game-info`

Obtiene la lista completa de partidas con información del juego de mesa asociado y número de jugadores.

#### Respuesta exitosa (200)
```json
[
  {
    "id": 1,
    "name": "Partida de Catan - Noche de Viernes",
    "boardgameId": 1,
    "boardgameName": "Catan",
    "numPlayers": 3
  },
  {
    "id": 2,
    "name": "Torneo de Ajedrez",
    "boardgameId": 2,
    "boardgameName": "Ajedrez",
    "numPlayers": 2
  }
]
```

#### Respuestas de error

**Error de validación (400)**
```json
{
  "status": "Error",
  "message": [
    {
      "field": "id",
      "message": "Invalid ID"
    }
  ]
}
```

**Error del servidor (500)**
```json
{
  "message": "Error interno del servidor"
}
```

### 3. Obtener una partida específica con información completa

**GET** `/game-info/:id`

Obtiene los detalles completos de una partida específica incluyendo información del boardgame y número de jugadores.

#### Parámetros
- `id` (path): ID de la partida

#### Validaciones
- El ID debe ser un número entero válido

#### Respuesta exitosa (200)
```json
{
  "id": 1,
  "name": "Partida de Catan - Noche de Viernes",
  "boardgameId": 1,
  "boardgameName": "Catan",
  "numPlayers": 3
}
```

#### Respuestas de error

**Error de validación (400)**
```json
{
  "status": "Error",
  "message": [
    {
      "field": "id",
      "message": "Invalid ID"
    }
  ]
}
```

**No encontrada (404)**
```json
{
  "status": "No encontrada",
  "message": "Partida no encontrada"
}
```

**Error del servidor (500)**
```json
{
  "message": "Error interno del servidor"
}
```

### 4. Obtener información básica de una partida

**GET** `/games/:id`

Obtiene únicamente la información básica de una partida sin joins adicionales.

#### Parámetros
- `id` (path): ID de la partida

#### Validaciones
- El ID debe ser un número entero válido

#### Respuesta exitosa (200)
```json
{
  "id": 1,
  "name": "Partida de Catan - Noche de Viernes",
  "boardgameId": 1
}
```

#### Respuestas de error

**Error de validación (400)**
```json
{
  "status": "Error",
  "message": [
    {
      "field": "id",
      "message": "Invalid ID"
    }
  ]
}
```

**No encontrado (404)**
```json
{
  "status": "No encontrado",
  "message": "Boardgame no encontrado"
}
```

**Error del servidor (500)**
```json
{
  "message": "Error interno del servidor"
}
```

### 5. Crear una nueva partida

**POST** `/games`

Crea una nueva partida asociada a un juego de mesa específico.

#### Content-Type
`application/json`

#### Cuerpo de la petición
```json
{
  "name": "Partida de Catan - Noche de Viernes",
  "boardgameId": 1
}
```

#### Validaciones
- Todos los campos son obligatorios
- `boardgameId` debe ser un ID válido de un boardgame existente
- `name` debe ser una cadena no vacía

#### Respuesta exitosa (201)
```json
{
  "id": 1
}
```

#### Respuestas de error

**Error de validación (400)**
```json
{
  "status": "Error",
  "message": [
    {
      "field": "name",
      "message": "Name is required"
    },
    {
      "field": "boardgameId",
      "message": "BoardgameId must be a valid integer"
    }
  ]
}
```

**Error del servidor (500)**
```json
{
  "message": "Error interno del servidor"
}
```

### 6. Actualizar una partida

**PUT** `/games/:id`

Actualiza la información de una partida existente.

#### Parámetros
- `id` (path): ID de la partida

#### Content-Type
`application/json`

#### Cuerpo de la petición
```json
{
  "name": "Partida de Catan - Sábado por la Tarde",
  "boardgameId": 1
}
```

#### Validaciones
- El ID debe ser un número entero válido
- Todos los campos del cuerpo son obligatorios
- `boardgameId` debe ser un ID válido

#### Respuesta exitosa (204)
```json
{}
```

#### Respuestas de error

**Error de validación (400)**
```json
{
  "status": "Error",
  "message": [
    {
      "field": "name",
      "message": "Name is required"
    }
  ]
}
```

**Error del servidor (500)**
```json
{
  "message": "Error interno del servidor"
}
```

### 7. Eliminar una partida

**DELETE** `/games/:id`

Elimina una partida del sistema, incluyendo todas las relaciones con usuarios.

#### Parámetros
- `id` (path): ID de la partida

#### Validaciones
- El ID debe ser un número entero válido

#### Comportamiento
- Elimina automáticamente todas las relaciones usuario-partida en `gamesUsers`
- Elimina el registro de la partida
- Operación en cascada para mantener integridad referencial

#### Respuesta exitosa (204)
```json
{}
```

#### Respuestas de error

**Error de validación (400)**
```json
{
  "status": "Error",
  "message": [
    {
      "field": "id",
      "message": "Invalid ID"
    }
  ]
}
```

**No encontrado (404)**
```json
{
  "status": "No encontrado",
  "message": "Game no encontrado"
}
```

**Error del servidor (500)**
```json
{
  "message": "Error interno del servidor"
}
```

## Características Técnicas

### Relaciones de Base de Datos

#### Tabla Principal: `games`
- `id`: Clave primaria
- `name`: Nombre de la partida
- `boardgameId`: Clave foránea hacia `boardgames`

#### Tabla de Relación: `gamesUsers`
- Relaciona partidas con usuarios participantes
- `gameId`: FK hacia `games`
- `userId`: FK hacia `users`

### Consultas Complejas

#### Join con Boardgames
```sql
SELECT games.*, boardgames.name as boardgameName, COUNT(gamesUsers.userId) as numPlayers
FROM games
JOIN boardgames ON games.boardgameId = boardgames.id
LEFT JOIN gamesUsers ON games.id = gamesUsers.gameId
GROUP BY games.id, boardgames.name
```

#### Join con Usuarios
```sql
SELECT users.id, users.alias
FROM gamesUsers
JOIN users ON gamesUsers.userId = users.id
WHERE gamesUsers.gameId = ?
```

### Operaciones en Cascada
- Al eliminar una partida, se eliminan automáticamente todas las relaciones en `gamesUsers`
- Mantiene integridad referencial del sistema

### Validaciones
- Utiliza `express-validator` para validación de entrada
- Validación específica de IDs numéricos
- Validación de campos obligatorios
- Validación de integridad referencial con boardgames

## Diferencias entre Endpoints

### `/game-info` vs `/games`

| Aspecto | `/game-info` | `/games` |
|---------|--------------|----------|
| **Propósito** | Información completa para visualización | Operaciones CRUD básicas |
| **Datos** | Incluye nombre del boardgame y conteo de jugadores | Solo datos básicos de la partida |
| **Performance** | Más lenta (múltiples joins) | Más rápida (consulta simple) |
| **Uso** | Dashboard, listados informativos | Gestión administrativa |



## Dependencias

- **express**: Framework web
- **express-validator**: Validación de datos de entrada
- **knex**: Query builder para operaciones complejas de base de datos
