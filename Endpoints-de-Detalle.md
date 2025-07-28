<html><head></head><body>
<h2>Descripción General</h2>
<p>La entidad <strong>GameUsers</strong> gestiona las relaciones entre partidas y usuarios, representando qué usuarios participan en cada partida específica. Esta es una tabla intermedia que implementa la relación muchos-a-muchos entre <code>games</code> y <code>users</code>, permitiendo que múltiples usuarios puedan participar en múltiples partidas.</p>
<h2>Estructura de Datos</h2>
<h3>Modelo GameUser (Tabla Intermedia)</h3>

Campo | Tipo | Descripción
-- | -- | --
gameId | Integer | ID de la partida (FK a games)
userId | Integer | ID del usuario (FK a users)


<h2>Endpoints</h2>
<h3>1. Obtener usuarios de una partida</h3>
<p><strong>GET</strong> <code>/games-details/:gameId/users</code></p>
<p>Obtiene la lista de usuarios que participan en una partida específica.</p>
<h4>Parámetros</h4>
<ul>
<li><code>gameId</code> (path): ID de la partida</li>
</ul>
<h4>Validaciones</h4>
<ul>
<li>El gameId debe ser un número entero válido</li>
</ul>
<h4>Respuesta exitosa (200)</h4>
<pre><code class="language-json">[
  {
    "id": 1,
    "name": "Juan"
  },
  {
    "id": 2,
    "name": "María"
  },
  {
    "id": 3,
    "name": "Carlos"
  }
]
</code></pre>
<h4>Respuestas de error</h4>
<p><strong>Error de validación (400)</strong></p>
<pre><code class="language-json">{
  "status": "Error",
  "message": [
    {
      "field": "gameId",
      "message": "GameId must be a valid integer"
    }
  ]
}
</code></pre>
<p><strong>Error del servidor (500)</strong></p>
<pre><code class="language-json">{
  "message": "Error interno del servidor"
}
</code></pre>
<h3>2. Agregar usuario a una partida</h3>
<p><strong>POST</strong> <code>/games-details/:gameId/users</code></p>
<p>Agrega un usuario existente a una partida específica.</p>
<h4>Parámetros</h4>
<ul>
<li><code>gameId</code> (path): ID de la partida</li>
</ul>
<h4>Content-Type</h4>
<p><code>application/json</code></p>
<h4>Cuerpo de la petición</h4>
<pre><code class="language-json">{
  "userId": 1
}
</code></pre>
<h4>Validaciones</h4>
<ul>
<li>El gameId debe ser un número entero válido</li>
<li>El userId es obligatorio y debe ser un número entero válido</li>
<li>El usuario debe existir en la base de datos</li>
<li>La partida debe existir en la base de datos</li>
</ul>
<h4>Respuesta exitosa (201)</h4>
<pre><code class="language-json">{
  "id": 1
}
</code></pre>
<h4>Respuestas de error</h4>
<p><strong>Error de validación (400)</strong></p>
<pre><code class="language-json">{
  "status": "Error",
  "message": [
    {
      "field": "userId",
      "message": "UserId is required"
    },
    {
      "field": "gameId",
      "message": "GameId must be a valid integer"
    }
  ]
}
</code></pre>
<p><strong>Error del servidor (500)</strong></p>
<pre><code class="language-json">{
  "message": "Error interno del servidor"
}
</code></pre>
<h3>3. Eliminar todos los usuarios de una partida</h3>
<p><strong>DELETE</strong> <code>/games-details/:gameId/users</code></p>
<p>Elimina todos los usuarios participantes de una partida específica.</p>
<h4>Parámetros</h4>
<ul>
<li><code>gameId</code> (path): ID de la partida</li>
</ul>
<h4>Validaciones</h4>
<ul>
<li>El gameId debe ser un número entero válido</li>
</ul>
<h4>Comportamiento</h4>
<ul>
<li>Elimina todas las relaciones usuario-partida para el gameId especificado</li>
<li>No elimina a los usuarios ni la partida, solo las relaciones</li>
<li>Útil para "vaciar" una partida de todos sus participantes</li>
</ul>
<h4>Respuesta exitosa (204)</h4>
<pre><code class="language-json">{}
</code></pre>
<h4>Respuestas de error</h4>
<p><strong>Error de validación (400)</strong></p>
<pre><code class="language-json">{
  "status": "Error",
  "message": [
    {
      "field": "gameId",
      "message": "GameId must be a valid integer"
    }
  ]
}
</code></pre>
<p><strong>No encontrado (404)</strong></p>
<pre><code class="language-json">{
  "status": "No encontrado",
  "message": "Relación partida-usuario no encontrada"
}
</code></pre>
<p><strong>Error del servidor (500)</strong></p>
<pre><code class="language-json">{
  "message": "Error interno del servidor"
}
</code></pre>
<h2>Características Técnicas</h2>
<h3>Relaciones de Base de Datos</h3>
<h4>Tabla Principal: <code>gamesUsers</code></h4>
<ul>
<li><strong>Clave Compuesta</strong>: <code>(gameId, userId)</code> - Previene duplicados</li>
<li><code>gameId</code>: Clave foránea hacia <code>games.id</code></li>
<li><code>userId</code>: Clave foránea hacia <code>users.id</code></li>
</ul>
<h4>Relaciones</h4>
<ul>
<li><strong>Muchos a Muchos</strong>: Entre <code>games</code> y <code>users</code></li>
<li><strong>Integridad Referencial</strong>: Depende de la existencia de games y users</li>
</ul>
<h3>Consultas Específicas</h3>
<h4>Obtener usuarios de una partida</h4>
<pre><code class="language-sql">SELECT users.id, users.name
FROM gamesUsers
JOIN users ON gamesUsers.userId = users.id
WHERE gamesUsers.gameId = ?
</code></pre>

<h3>Validaciones de Entrada</h3>
<ul>
<li>Utiliza <code>express-validator</code> para validación de datos</li>
<li>Validación específica de IDs numéricos para gameId y userId</li>
<li>Validación de campos obligatorios</li>
<li>Validación de integridad referencial (implícita)</li>
</ul>
<h3>Operaciones de Base de Datos</h3>
<ul>
<li><strong>Consultas</strong>: Utilizan Knex.js como query builder</li>
<li><strong>Joins</strong>: Necesarios para obtener información de usuarios</li>
<li><strong>Eliminación en cascada</strong>: Manejada por la aplicación</li>
<li><strong>Prevención de duplicados</strong>: A través de clave compuesta recomendada</li>
</ul>
<h3>Manejo de Errores</h3>
<ul>
<li><strong>400</strong>: Errores de validación de IDs</li>
<li><strong>404</strong>: Relación no encontrada (solo en DELETE)</li>
<li><strong>500</strong>: Errores internos del servidor</li>
<li><strong>Integridad referencial</strong>: Manejada por la base de datos</li>
</ul>
</body></html>