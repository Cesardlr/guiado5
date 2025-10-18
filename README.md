# Sistema de Gestión de Libros - Microservicio Flask

Este proyecto implementa un sistema de gestión de libros con autenticación JWT, Redis para manejo de sesiones, y una interfaz web moderna.

## Estructura del Proyecto

```
/microservices/
  /micro02/                 # Backend Flask (con Redis para sesiones)
    main.py                 # Aplicación principal Flask
    requirements.txt        # Dependencias Python
    .env.example           # Variables de entorno de ejemplo
    db.py                  # Helper conexión MariaDB
    auth.py                # Módulo de autenticación JWT + Redis
    books.py               # API de libros (todas protegidas)
    xml_utils.py           # Utilidades para serialización XML
/webapp/                   # Cliente web estático
  index.html               # Interfaz principal
  style.css                # Estilos CSS
  script.js                # Lógica JavaScript
README.md                  # Este archivo
```

## Características

- **Autenticación JWT** con tokens de acceso y refresh
- **Redis** para manejo de sesiones (allowlist/denylist)
- **MariaDB** para almacenamiento de datos
- **API REST** con respuestas en formato XML
- **Interfaz web moderna** con funcionalidades CRUD
- **CORS** configurado para desarrollo local
- **Auto-refresh** de tokens en el cliente

## Requisitos Previos

- Python 3.8+
- MariaDB/MySQL
- Redis Server
- Navegador web moderno

## Instalación y Configuración

### 1. Configurar Base de Datos

Crear la base de datos y tabla de usuarios:

```sql
CREATE DATABASE Libros;
USE Libros;

CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE libros (
    id INT AUTO_INCREMENT PRIMARY KEY,
    isbn VARCHAR(20) UNIQUE NOT NULL,
    titulo VARCHAR(255) NOT NULL,
    autor VARCHAR(255) NOT NULL,
    formato ENUM('Físico', 'Digital', 'Audiolibro') NOT NULL,
    precio DECIMAL(10,2) NOT NULL,
    descripcion TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 2. Configurar Variables de Entorno

```bash
cd microservices/micro02
cp .env.example .env
```

Editar `.env` con tus configuraciones:

```env
# Flask
FLASK_ENV=development
JWT_SECRET=tu_clave_secreta_muy_larga_y_segura
JWT_ACCESS_MIN=15
JWT_REFRESH_DAYS=30

# MariaDB
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASS=tu_password_mariadb
DB_NAME=Libros
DB_CHARSET=utf8mb4

# Redis
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_DB=0

# CORS
CORS_ORIGINS=http://127.0.0.1:8080,http://localhost:8080
```

### 3. Instalar Dependencias del Backend

```bash
cd microservices/micro02
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### 4. Ejecutar el Backend

```bash
# Windows PowerShell
$env:FLASK_APP="main.py"
flask run -p 5000 --host=0.0.0.0

# macOS/Linux
export FLASK_APP=main.py
flask run -p 5000 --host=0.0.0.0
```

### 5. Ejecutar el Frontend

```bash
cd webapp
python -m http.server 8080
```

Abrir en el navegador: http://localhost:8080

## API Endpoints

### Autenticación

- `POST /auth/register` - Registrar nuevo usuario
- `POST /auth/login` - Iniciar sesión
- `POST /auth/refresh` - Renovar token de acceso
- `POST /auth/logout` - Cerrar sesión

### Libros (Todos protegidos con JWT)

- `GET /api/books` - Obtener todos los libros
- `GET /api/books/ISBN?isbn=...` - Buscar por ISBN
- `GET /api/books/format/?format=...` - Buscar por formato
- `GET /api/books/autor/?name=...` - Buscar por autor
- `POST /api/books/create` - Crear nuevo libro
- `PUT /api/books/update` - Actualizar libro
- `DELETE /api/books/delete?isbn=...` - Eliminar libro

## Funcionalidades del Cliente Web

- **Registro y Login** de usuarios
- **Gestión completa de libros** (CRUD)
- **Búsquedas avanzadas** por ISBN, autor y formato
- **Auto-refresh** de tokens JWT
- **Logs en tiempo real** del sistema
- **Interfaz responsive** y moderna

## Seguridad

- **JWT con Redis**: Tokens almacenados en allowlist con TTL
- **Revocación de tokens**: Sistema de denylist para logout
- **Validación estricta**: Solo tokens en allowlist son válidos
- **CORS configurado**: Solo orígenes permitidos
- **Contraseñas hasheadas**: Usando SHA-256

## Solución de Problemas

### Error 401 con token válido

- Verificar que Redis esté ejecutándose
- Comprobar que el token esté en allowlist: `allow:access:<jti>`

### Error de conexión a base de datos

- Verificar credenciales en `.env`
- Usar `127.0.0.1` en lugar de `localhost`
- Confirmar que MariaDB esté ejecutándose

### Error CORS

- Verificar configuración en `main.py`
- Asegurar que el frontend esté en puerto 8080

### Redis no responde

- Verificar que `redis-server` esté ejecutándose en puerto 6379
- Comprobar configuración de Redis en `.env`

## Flujo de Pruebas

1. **Registrar usuario**: POST `/auth/register`
2. **Iniciar sesión**: POST `/auth/login` → recibe tokens
3. **Acceder a libros**: GET `/api/books` con Authorization header
4. **Renovar token**: POST `/auth/refresh` cuando sea necesario
5. **Cerrar sesión**: POST `/auth/logout` → revoca tokens

## Tecnologías Utilizadas

- **Backend**: Flask, Flask-JWT-Extended, PyMySQL, Redis
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Base de datos**: MariaDB/MySQL
- **Cache/Sesión**: Redis
- **Autenticación**: JWT con SHA-256
- **Formato de datos**: XML para respuestas de API
