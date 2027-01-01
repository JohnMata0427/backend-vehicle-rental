# 🚗 Sistema de Gestión de Renta de Vehículos (API RESTful)

API RESTful desarrollada con Node.js, Express y MongoDB para administrar la autenticación de usuarios y la gestión completa de clientes, vehículos y reservas de alquiler.

![Backend](https://img.shields.io/badge/Backend-10b981?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-ESM-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.21-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_8.12-47A248?style=flat-square&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

---

## ✨ Características principales

- **Autenticación con JWT y contraseñas cifradas**: Registro, inicio de sesión y perfil autenticado mediante `jsonwebtoken` (tokens con expiración de 7 días) y `bcryptjs`.
- **Middleware de protección global**: Todas las rutas de negocio (clientes, vehículos y reservas) validan el token Bearer mediante `authMiddleware`.
- **CRUD completo de clientes, vehículos y reservas**: Endpoints versionados bajo `/api/v1` organizados por dominio.
- **Validación de solicitudes**: Reglas de validación por entidad (`usuario`, `cliente`, `vehiculo`, `reserva`) implementadas con `express-validator`.
- **Persistencia en MongoDB con Mongoose**: Esquemas y modelos estructurados con soporte ESM (`"type": "module"`) y recarga nativa en desarrollo (`node --watch`).

## 🛠️ Stack tecnológico

| Tecnología | Uso / Versión |
| --- | --- |
| **Node.js** | Runtime JavaScript con ES Modules (`"type": "module"`) |
| **Express** | Framework HTTP y enrutamiento REST (`^4.21.2`) |
| **Mongoose** | ODM para MongoDB (`^8.12.1`) |
| **JSON Web Token** | Generación y verificación de tokens (`^9.0.2`) |
| **bcryptjs** | Cifrado seguro de contraseñas (`^3.0.2`) |
| **express-validator** | Validación de parámetros y cuerpos HTTP (`^7.2.1`) |
| **CORS & dotenv** | Control de acceso cruzado y variables de entorno (`^2.8.5` / `^16.4.7`) |

## 🏗️ Arquitectura y estructura

```text
backend-vehicle-rental/
├── src/
│   ├── controllers/               # Lógica de controladores (auth, cliente, vehiculo, reserva)
│   ├── helpers/
│   │   └── jwt.helper.js          # Generación de tokens JWT
│   ├── middlewares/
│   │   └── auth.middleware.js     # Verificación de Bearer Token y carga de usuario
│   ├── models/                    # Esquemas Mongoose (usuario, cliente, vehiculo, reserva)
│   ├── routes/                    # Enrutadores Express por recurso
│   ├── validators/                # Validadores de entrada con express-validator
│   ├── database.js                # Conexión a MongoDB mediante Mongoose
│   ├── server.js                  # Configuración de Express, CORS, rutas y manejo 404
│   └── index.js                   # Punto de entrada y arranque del servidor HTTP
├── .prettierrc                    # Configuración de formato de código
└── package.json                   # Scripts y dependencias
```

## 🔌 Endpoints principales

### Estado del servidor

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/` | Verifica que el servidor se encuentre en funcionamiento. |

### Autenticación (`/api/v1/auth`)

| Método | Ruta | Descripción |
| --- | --- | --- |
| `POST` | `/api/v1/auth/register` | Registra un nuevo usuario validando sus datos *(público)*. |
| `POST` | `/api/v1/auth/login` | Inicia sesión y devuelve el token JWT *(público)*. |
| `GET` | `/api/v1/auth/profile` | Obtiene el perfil del usuario autenticado *(requiere Bearer JWT)*. |

### Clientes (`/api/v1`) — *requiere Bearer JWT*

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/api/v1/clientes` | Obtiene todos los clientes registrados. |
| `POST` | `/api/v1/clientes` | Crea un nuevo cliente. |
| `GET` | `/api/v1/cliente/:id` | Obtiene un cliente por su ID. |
| `PUT` | `/api/v1/cliente/:id` | Actualiza un cliente existente. |
| `DELETE` | `/api/v1/cliente/:id` | Elimina un cliente por su ID. |

### Vehículos (`/api/v1`) — *requiere Bearer JWT*

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/api/v1/vehiculos` | Obtiene todos los vehículos registrados. |
| `POST` | `/api/v1/vehiculos` | Registra un nuevo vehículo. |
| `GET` | `/api/v1/vehiculo/:id` | Obtiene un vehículo por su ID. |
| `PUT` | `/api/v1/vehiculo/:id` | Actualiza los datos de un vehículo existente. |
| `DELETE` | `/api/v1/vehiculo/:id` | Elimina un vehículo por su ID. |

### Reservas (`/api/v1`) — *requiere Bearer JWT*

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/api/v1/reservas` | Obtiene todas las reservas registradas. |
| `POST` | `/api/v1/reservas` | Crea una nueva reserva. |
| `GET` | `/api/v1/reserva/:id` | Obtiene una reserva por su ID. |
| `PUT` | `/api/v1/reserva/:id` | Actualiza una reserva existente. |
| `DELETE` | `/api/v1/reserva/:id` | Elimina una reserva por su ID. |

## 🔐 Variables de entorno

Crea un archivo `.env` en la raíz del proyecto con las siguientes variables:

| Variable | Descripción | Ejemplo |
| --- | --- | --- |
| `MONGODB_URI_PRODUCTION` | Cadena de conexión a la base de datos MongoDB | `mongodb+srv://<usuario>:<clave>@<cluster>.mongodb.net/renta_vehiculos` |
| `JWT_SECRET` | Clave secreta para firmar y verificar los tokens JWT | `tu_clave_secreta_jwt` |
| `PORT` | Puerto HTTP del servidor *(opcional, por defecto `3000`)* | `3000` |

## 🚀 Instalación y ejecución local

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/JohnMata0427/backend-vehicle-rental.git
   cd backend-vehicle-rental
   ```

2. **Instalar dependencias:**
   ```bash
   npm install
   ```

3. **Configurar variables de entorno:**
   Crea el archivo `.env` en la raíz con `MONGODB_URI_PRODUCTION`, `JWT_SECRET` y opcionalmente `PORT`.

4. **Ejecutar el servidor:**
   ```bash
   # Modo desarrollo (recarga automática con node --watch)
   npm run dev

   # Modo producción
   npm start
   ```

## 🔗 Proyectos relacionados

- [frontend-vehicle-rental](https://github.com/JohnMata0427/frontend-vehicle-rental) — Panel administrativo web en React 19, TypeScript, Vite y Tailwind CSS que consume esta API.

---

## 👤 Autor

- **John Mata** — [@JohnMata0427](https://github.com/JohnMata0427)

## 📄 Licencia

Este proyecto está bajo la licencia **MIT** (declarada en `package.json`).
