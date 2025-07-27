# Introducción técnica

Esta API de gestión de juegos de mesa está construida con una arquitectura desacoplada (frontend y backend separados) y se ejecuta mediante contenedores Docker.

La guía técnica completa — incluyendo pasos de instalación, configuración de entorno, ejecución con Docker, pruebas y monitorización — se encuentra detallada en el [README del repositorio](https://github.com/ceemeese/boardgames#readme).

---

## ⚙️ Tecnologías destacadas

- **Backend:** Node.js + Express
- **Frontend:** JavaScript, Parcel, Axios y Bootstrap
- **Base de datos:** MariaDB (contenedorizada)
- **Almacenamiento de imágenes:** AWS S3
- **Monitorización:** Prometheus + Grafana
- **Contenerización:** Docker + Docker Compose
- **CI/CD:** GitHub Actions

---

## 📁 Organización del proyecto

```plaintext
backend/
├── db/.                    # contiene el SQL para el arranque de la DB
├── docker-compose.dev      # Lanzamiento de la DB en local y guardado de datos en volumen
├── dockerfile              # para creación de imagen y subida a Dockerhub
├── makefile                # script para lanzamiento de test en local
├── config-local            # Configuración de la db en local
├── config-prod             # Configuración de la db en producción
└── src/
    ├── config/             # Configuraciones metrics y del arranque en desarrollo/producción
    ├── controller/         # Controladores que gestionan las peticiones y respuestas
    ├── middleware/         # Multer
    ├── route/              # Definición de rutas y endpoints de la API
    ├── service/            # Lógica de negocio y funcionalidades reutilizables
    ├── test/               # Unitarios e integración
    ├── utils/              # Configuración cliente S3 AWS
    ├── validators/         # Validaciones con express-validator
    ├── app.js
    └── db.js               # Conexión a la DB
     
    

