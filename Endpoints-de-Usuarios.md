<html><head></head><body>
<h2>Descripción General</h2>
<p>La entidad <strong>Users</strong> gestiona la información de los usuarios del sistema. Proporciona operaciones CRUD completas con validación de datos y verificación de unicidad para campos críticos como email y alias.</p>
<h2>Estructura de Datos</h2>
<h3>Modelo User</h3>

Campo | Tipo | Descripción
-- | -- | --
id | Integer | Identificador único del usuario (autoincremental)
name | String | Nombre del usuario
surname | String | Apellido del usuario
email | String | Correo electrónico (único)
alias | String | Nombre de usuario/alias (único)
password | String | Contraseña del usuario


<h2>Endpoints</h2>
<h3>1. Obtener todos los usuarios</h3>
<p><strong>GET</strong> <code>/users</code></p>
<p>Obtiene la lista completa de usuarios registrados en el sistema.</p>
<h4>Respuesta exitosa (200)</h4>
<pre><code class="language-json">[
  {
    "id": 1,
    "name": "Juan",
    "surname": "Pérez",
    "email": "juan.perez@email.com",
    "alias": "juanp",
    "password": "password123"
  },
  {
    "id": 2,
    "name": "María",
    "surname": "García",
    "email": "maria.garcia@email.com",
    "alias": "mariag",
    "password": "password456"
  }
]
</code></pre>
<h4>Respuestas de error</h4>
<p><strong>Error del servidor (500)</strong></p>
<pre><code class="language-json">{
  "message": "Error interno del servidor"
}
</code></pre>
<h3>2. Obtener un usuario específico</h3>
<p><strong>GET</strong> <code>/users/:id</code></p>
<p>Obtiene los detalles de un usuario específico por su ID.</p>
<h4>Parámetros</h4>
<ul>
<li><code>id</code> (path): ID del usuario</li>
</ul>
<h4>Validaciones</h4>
<ul>
<li>El ID debe ser un número entero válido</li>
</ul>
<h4>Respuestas</h4>
<p><strong>Éxito (200)</strong></p>
<pre><code class="language-json">{
  "id": 1,
  "name": "Juan",
  "surname": "Pérez",
  "email": "juan.perez@email.com",
  "alias": "juanp",
  "password": "password123"
}
</code></pre>
<p><strong>No encontrado (404)</strong></p>
<pre><code class="language-json">{
  "status": "No encontrado",
  "message": "Usuario no encontrado"
}
</code></pre>
<p><strong>Error del servidor (500)</strong></p>
<pre><code class="language-json">{
  "message": "Error interno del servidor"
}
</code></pre>
<h3>3. Crear un nuevo usuario</h3>
<p><strong>POST</strong> <code>/users</code></p>
<p>Crea un nuevo usuario en el sistema.</p>
<h4>Content-Type</h4>
<p><code>application/json</code></p>
<h4>Cuerpo de la petición</h4>
<pre><code class="language-json">{
  "name": "Juan",
  "surname": "Pérez",
  "email": "juan.perez@email.com",
  "alias": "juanp",
  "password": "password123"
}
</code></pre>
<h4>Validaciones</h4>
<ul>
<li>Todos los campos son obligatorios</li>
<li>El email debe tener formato válido</li>
<li>El email debe ser único en el sistema</li>
<li>El alias debe ser único en el sistema</li>
<li>Validaciones específicas según las reglas del <code>userValidation</code></li>
</ul>
<h4>Respuestas</h4>
<p><strong>Éxito (201)</strong></p>
<pre><code class="language-json">{
  "id": 1,
  "name": "Juan",
  "surname": "Pérez",
  "email": "juan.perez@email.com",
  "alias": "juanp",
  "password": "password123"
}
</code></pre>
<p><strong>Error de validación (400)</strong></p>
<pre><code class="language-json">{
  "status": "Error",
  "message": [
    {
      "field": "email",
      "message": "Email already exists"
    },
    {
      "field": "alias",
      "message": "Alias already exists"
    }
  ]
}
</code></pre>
<p><strong>Error del servidor (500)</strong></p>
<pre><code class="language-json">{
  "message": "Error interno del servidor"
}
</code></pre>
<h3>4. Actualizar un usuario</h3>
<p><strong>PUT</strong> <code>/users/:id</code></p>
<p>Actualiza completamente la información de un usuario existente.</p>
<h4>Parámetros</h4>
<ul>
<li><code>id</code> (path): ID del usuario</li>
</ul>
<h4>Content-Type</h4>
<p><code>application/json</code></p>
<h4>Cuerpo de la petición</h4>
<pre><code class="language-json">{
  "name": "Juan Carlos",
  "surname": "Pérez López",
  "email": "juan.carlos@email.com",
  "alias": "juancarlos",
  "password": "newpassword123"
}
</code></pre>
<h4>Validaciones</h4>
<ul>
<li>El ID debe ser un número entero válido</li>
<li>Todos los campos son obligatorios</li>
<li>El email debe tener formato válido</li>
<li>Validaciones según las reglas del <code>userValidation</code></li>
</ul>
<h4>Respuestas</h4>
<p><strong>Éxito (204)</strong></p>
<pre><code class="language-json">{}
</code></pre>
<p><strong>Error de validación (400)</strong></p>
<pre><code class="language-json">{
  "status": "Error",
  "message": [
    {
      "field": "name",
      "message": "Name is required"
    }
  ]
}
</code></pre>
<p><strong>Error del servidor (500)</strong></p>
<pre><code class="language-json">{
  "message": "Error interno del servidor"
}
</code></pre>
<h3>5. Eliminar un usuario</h3>
<p><strong>DELETE</strong> <code>/users/:id</code></p>
<p>Elimina un usuario del sistema.</p>
<h4>Parámetros</h4>
<ul>
<li><code>id</code> (path): ID del usuario</li>
</ul>
<h4>Validaciones</h4>
<ul>
<li>El ID debe ser un número entero válido</li>
</ul>
<h4>Respuestas</h4>
<p><strong>Éxito (204)</strong></p>
<pre><code class="language-json">{}
</code></pre>
<p><strong>No encontrado (404)</strong></p>
<pre><code class="language-json">{
  "status": "No encontrado",
  "message": "Usuario no encontrado"
}
</code></pre>
<p><strong>Error de validación (400)</strong></p>
<pre><code class="language-json">{
  "status": "Error",
  "message": [
    {
      "field": "id",
      "message": "Invalid ID"
    }
  ]
}
</code></pre>
<p><strong>Error del servidor (500)</strong></p>
<pre><code class="language-json">{
  "message": "Error interno del servidor"
}
</code></pre>
<h2>Funciones de Servicio Adicionales</h2>
<h3>Búsqueda por Alias</h3>
<pre><code class="language-javascript">findUserByAlias(alias)
</code></pre>
<p>Busca un usuario específico por su alias único.</p>
<h3>Búsqueda por Email</h3>
<pre><code class="language-javascript">findUserByEmail(email)
</code></pre>
<p>Busca un usuario específico por su dirección de email.</p>
<h2>Características Técnicas</h2>
<h3>Validaciones de Unicidad</h3>
<ul>
<li><strong>Email</strong>: Debe ser único en toda la base de datos</li>
<li><strong>Alias</strong>: Debe ser único en toda la base de datos</li>
<li><strong>Verificación</strong>: Se realiza mediante <code>checkUniqueUserFields</code> antes de la creación</li>
</ul>
<h3>Validaciones de Entrada</h3>
<ul>
<li>Utiliza <code>express-validator</code> para validación de datos</li>
<li>Validación específica de formato para emails</li>
<li>Validación de campos obligatorios</li>
<li>Validación de tipos de datos para IDs numéricos</li>
</ul>
<h3>Operaciones de Base de Datos</h3>
<ul>
<li><strong>Consultas</strong>: Utilizan Knex.js como query builder</li>
<li><strong>Transacciones</strong>: Operaciones atómicas para mantener integridad</li>
<li><strong>Índices</strong>: Recomendado crear índices únicos en <code>email</code> y <code>alias</code></li>
</ul>
<h3>Manejo de Errores</h3>
<ul>
<li><strong>400</strong>: Errores de validación o datos duplicados</li>
<li><strong>404</strong>: Usuario no encontrado</li>
<li><strong>500</strong>: Errores internos del servidor</li>
<li>Logs de errores para debugging (visible en <code>postUser</code>)</li>
</ul>


<h3>Relaciones de Base de Datos</h3>

#### Tabla Principal: `users`
- `id`: Clave primaria
- `name`: Nombre del usuario
- `surname`: Apellido del usuario
- `email`: Correo (único)
- `alias`: Apodo (único)
- `password`: Contraseña usuario
`

#### Tabla de Relación: `gamesUsers`
- Relaciona partidas con usuarios participantes
- `gameId`: FK hacia `games.id`
- `userId`: FK hacia `users.id`

<h2>Consideraciones de Seguridad</h2>
<h3>⚠️ Aspectos de Seguridad a Mejorar</h3>
<ul>
<li><strong>Contraseñas en texto plano</strong>: Actualmente las contraseñas se almacenan y devuelven sin cifrar</li>
<li><strong>Exposición de contraseñas</strong>: Las respuestas incluyen la contraseña en texto plano</li>
<li><strong>Falta de hash</strong>: No se implementa hashing para contraseñas (bcrypt recomendado)</li>
</ul>
<h3>Recomendaciones de Seguridad</h3>
<ol>
<li><strong>Implementar hashing de contraseñas</strong> usando bcrypt o similar</li>
<li><strong>Excluir contraseñas</strong> de las respuestas JSON</li>
<li><strong>Validar complejidad</strong> de contraseñas</li>
</ol>
<h3>Campos Únicos</h3>
<ul>
<li>Validación automática de unicidad para <code>email</code> y <code>alias</code></li>
<li>Prevención de duplicados a nivel de aplicación</li>
<li>Mensajes de error específicos para conflictos de unicidad</li>
</ul>
<h2>Dependencias</h2>
<ul>
<li><strong>express</strong>: Framework web</li>
<li><strong>express-validator</strong>: Validación de datos de entrada</li>
<li><strong>knex</strong>: Query builder para operaciones de base de datos</li>
</ul>
</body></html>