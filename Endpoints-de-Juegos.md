<h2>Descripción General</h2>
<p>La entidad <strong>Boardgames</strong> gestiona información sobre juegos de mesa, incluyendo sus características básicas y una imagen asociada almacenada en AWS S3. La API proporciona operaciones CRUD completas con validación de datos y manejo de archivos multimedia.</p>
<h2>Estructura de Datos</h2>
<h3>Modelo Boardgame</h3>

Campo | Tipo | Descripción
-- | -- | --
id | Integer | Identificador único del juego (autoincremental)
name | String | Nombre del juego de mesa
description | String | Descripción del juego
minPlayers | Integer | Número mínimo de jugadores
maxPlayers | Integer | Número máximo de jugadores
category | String | Categoría del juego
nameImage | String | Nombre del archivo de imagen en S3
imageUrl | String | URL firmada de la imagen (solo en respuestas)


<h2>Endpoints</h2>
<h3>1. Obtener todos los juegos de mesa</h3>
<p><strong>GET</strong> <code>/boardgames</code></p>
<p>Obtiene la lista completa de juegos de mesa con sus URLs de imagen firmadas.</p>
<h4>Respuesta exitosa (200)</h4>
<pre><code class="language-json">[
  {
    "id": 1,
    "name": "Catan",
    "description": "Juego de estrategia y construcción",
    "minPlayers": 3,
    "maxPlayers": 4,
    "category": "Estrategia",
    "nameImage": "a1b2c3d4e5f6...",
    "imageUrl": "https://s3.amazonaws.com/bucket/a1b2c3d4e5f6...?signature=..."
  }
]
</code></pre>
<h3>2. Obtener un juego de mesa específico</h3>
<p><strong>GET</strong> <code>/boardgames/:id</code></p>
<p>Obtiene los detalles de un juego de mesa específico por su ID.</p>
<h4>Parámetros</h4>
<ul>
<li><code>id</code> (path): ID del juego de mesa</li>
</ul>
<h4>Validaciones</h4>
<ul>
<li>El ID debe ser un número entero válido</li>
</ul>
<h4>Respuestas</h4>
<p><strong>Éxito (200)</strong></p>
<pre><code class="language-json">{
  "id": 1,
  "name": "Catan",
  "description": "Juego de estrategia y construcción",
  "minPlayers": 3,
  "maxPlayers": 4,
  "category": "Estrategia",
  "nameImage": "a1b2c3d4e5f6...",
  "imageUrl": "https://s3.amazonaws.com/bucket/a1b2c3d4e5f6...?signature=..."
}
</code></pre>
<p><strong>No encontrado (404)</strong></p>
<pre><code class="language-json">{
  "status": "No encontrado",
  "message": "Boardgame no encontrado"
}
</code></pre>
<p><strong>Error del servidor (500)</strong></p>
<pre><code class="language-json">{
  "message": "Error interno del servidor"
}
</code></pre>
<h3>3. Crear un nuevo juego de mesa</h3>
<p><strong>POST</strong> <code>/boardgames</code></p>
<p>Crea un nuevo juego de mesa con imagen.</p>
<h4>Content-Type</h4>
<p><code>multipart/form-data</code></p>
<h4>Campos del formulario</h4>
<ul>
<li><code>name</code> (string, requerido): Nombre del juego</li>
<li><code>description</code> (string, requerido): Descripción del juego</li>
<li><code>minPlayers</code> (integer, requerido): Número mínimo de jugadores</li>
<li><code>maxPlayers</code> (integer, requerido): Número máximo de jugadores</li>
<li><code>category</code> (string, requerido): Categoría del juego</li>
<li><code>image</code> (file, requerido): Archivo de imagen del juego</li>
</ul>
<h4>Validaciones</h4>
<ul>
<li>Todos los campos son obligatorios</li>
<li>La imagen es obligatoria</li>
<li>Los campos numéricos deben ser enteros válidos</li>
</ul>
<h4>Procesamiento de imagen</h4>
<ul>
<li>Redimensionada a 710x1024 píxeles</li>
<li>Mantiene proporciones usando <code>fit: "contain"</code></li>
<li>Almacenada en AWS S3 con nombre aleatorio</li>
</ul>
<h4>Respuestas</h4>
<p><strong>Éxito (201)</strong></p>
<pre><code class="language-json">{
  "id": 1,
  "name": "Catan",
  "description": "Juego de estrategia y construcción",
  "minPlayers": 3,
  "maxPlayers": 4,
  "category": "Estrategia",
  "nameImage": "a1b2c3d4e5f6..."
}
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
<p><strong>Imagen faltante (400)</strong></p>
<pre><code class="language-json">{
  "status": "Error",
  "message": "Falta la imagen del juego"
}
</code></pre>
<h3>4. Actualizar un juego de mesa</h3>
<p><strong>PUT</strong> <code>/boardgames/:id</code></p>
<p>Actualiza un juego de mesa existente. La imagen es opcional.</p>
<h4>Parámetros</h4>
<ul>
<li><code>id</code> (path): ID del juego de mesa</li>
</ul>
<h4>Content-Type</h4>
<p><code>multipart/form-data</code></p>
<h4>Campos del formulario</h4>
<ul>
<li><code>name</code> (string, requerido): Nombre del juego</li>
<li><code>description</code> (string, requerido): Descripción del juego</li>
<li><code>minPlayers</code> (integer, requerido): Número mínimo de jugadores</li>
<li><code>maxPlayers</code> (integer, requerido): Número máximo de jugadores</li>
<li><code>category</code> (string, requerido): Categoría del juego</li>
<li><code>image</code> (file, opcional): Nueva imagen del juego</li>
</ul>
<h4>Validaciones</h4>
<ul>
<li>El ID debe ser un número entero válido</li>
<li>Todos los campos de texto son obligatorios</li>
<li>Si se proporciona imagen, reemplaza la anterior</li>
</ul>
<h4>Comportamiento con imágenes</h4>
<ul>
<li>Si se incluye una nueva imagen:
<ul>
<li>Se elimina la imagen anterior de S3</li>
<li>Se procesa y sube la nueva imagen</li>
<li>Se actualiza el campo <code>nameImage</code></li>
</ul>
</li>
<li>Si no se incluye imagen:
<ul>
<li>Se mantiene la imagen actual</li>
</ul>
</li>
</ul>
<h4>Respuestas</h4>
<p><strong>Éxito (204)</strong></p>
<pre><code class="language-json">{}
</code></pre>
<p><strong>No encontrado (404)</strong></p>
<pre><code class="language-json">{
  "status": "No encontrado",
  "message": "Boardgame no encontrado"
}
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
<h3>5. Eliminar un juego de mesa</h3>
<p><strong>DELETE</strong> <code>/boardgames/:id</code></p>
<p>Elimina un juego de mesa y su imagen asociada.</p>
<h4>Parámetros</h4>
<ul>
<li><code>id</code> (path): ID del juego de mesa</li>
</ul>
<h4>Validaciones</h4>
<ul>
<li>El ID debe ser un número entero válido</li>
</ul>
<h4>Comportamiento</h4>
<ul>
<li>Elimina la imagen de AWS S3</li>
<li>Elimina el registro de la base de datos</li>
<li>Si hay error eliminando la imagen de S3, continúa con la eliminación del registro</li>
</ul>
<h4>Respuestas</h4>
<p><strong>Éxito (204)</strong></p>
<pre><code class="language-json">{}
</code></pre>
<p><strong>No encontrado (404)</strong></p>
<pre><code class="language-json">{
  "status": "No encontrado",
  "message": "Boardgame no encontrado"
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
<h2>Características Técnicas</h2>
<h3>Almacenamiento de Imágenes</h3>
<ul>
<li><strong>Proveedor</strong>: AWS S3</li>
<li><strong>Procesamiento</strong>: Sharp.js para redimensionamiento</li>
<li><strong>Formato</strong>: Mantiene formato original del archivo subido</li>
<li><strong>Dimensiones</strong>: 710x1024 píxeles con ajuste proporcional</li>
<li><strong>Nombrado</strong>: Nombres aleatorios generados con crypto (32 bytes hex)</li>
</ul>
<h3>URLs Firmadas</h3>
<ul>
<li><strong>Duración</strong>: 1 hora (3600 segundos)</li>
<li><strong>Generación</strong>: Se crean dinámicamente para cada consulta</li>
<li><strong>Seguridad</strong>: URLs temporales que expiran automáticamente</li>
</ul>
<h3>Validaciones</h3>
<ul>
<li>Utiliza <code>express-validator</code> para validación de entrada</li>
<li>Validaciones específicas para IDs numéricos</li>
<li>Validación de campos obligatorios en creación y actualización</li>
</ul>
<h3>Manejo de Errores</h3>
<ul>
<li><strong>400</strong>: Errores de validación o datos faltantes</li>
<li><strong>404</strong>: Recurso no encontrado</li>
<li><strong>500</strong>: Errores internos del servidor</li>
<li>Logs detallados para debugging</li>
</ul>
<h2>Dependencias</h2>
<ul>
<li><strong>express</strong>: Framework web</li>
<li><strong>express-validator</strong>: Validación de datos</li>
<li><strong>@aws-sdk/client-s3</strong>: Cliente AWS S3</li>
<li><strong>@aws-sdk/s3-request-presigner</strong>: Generación de URLs firmadas</li>
<li><strong>sharp</strong>: Procesamiento de imágenes</li>
<li><strong>crypto</strong>: Generación de nombres aleatorios</li>
<li><strong>knex</strong>: Query builder para base de datos</li>
</ul>
<h2>Consideraciones de Seguridad</h2>
<ul>
<li>URLs de imagen con expiración automática</li>
<li>Validación estricta de tipos de datos</li>
<li>Manejo seguro de archivos subidos</li>
<li>Eliminación automática de imágenes huérfanas al actualizar/eliminar</li>
</ul></body></html>