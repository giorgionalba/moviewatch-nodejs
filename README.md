# Backend Course Project

Este es un proyecto de backend desarrollado con Node.js y Express, diseñado para gestionar una aplicación de películas y listas de seguimiento (watchlist). Utiliza PostgreSQL como base de datos y Prisma como ORM.

## 🚀 Tecnologías Utilizadas

- **Node.js**: Entorno de ejecución para JavaScript.
- **Express**: Framework web para Node.js.
- **PostgreSQL (Neon)**: Base de datos relacional serverless en la nube.
- **Prisma**: ORM de próxima generación para Node.js y TypeScript (versión 7 con adaptador `pg`).
- **Zod**: Librería para validación de esquemas y datos.
- **JWT (JSON Web Tokens)**: Para autenticación segura.
- **Bcryptjs**: Para el hasheo de contraseñas.

## ⚡ Integración Neon y Prisma

Este proyecto utiliza **Neon** (PostgreSQL Serverless) junto con **Prisma 7**. Para optimizar la conexión en entornos serverless, se implementa el **Driver Adapter** de Prisma (`@prisma/adapter-pg`) junto con el driver nativo `pg`.

Esto permite:

1.  **Conexiones Eficientes**: Manejo optimizado del pool de conexiones, crucial para bases de datos serverless.
2.  **Menor Latencia**: Comunicación más rápida entre la aplicación y la base de datos.
3.  **Compatibilidad**: Uso de características modernas de PostgreSQL soportadas por Neon.

La configuración se encuentra en `src/config/db.js`, donde se inicializa el `PrismaClient` utilizando el adaptador.

## 📋 Prerrequisitos

Asegúrate de tener instalado lo siguiente en tu sistema:

- [Node.js](https://nodejs.org/) (v18 o superior recomendado)
- [PostgreSQL](https://www.postgresql.org/)

## 🛠️ Instalación y Configuración

1.  **Clonar el repositorio** (si aplica) o navegar a la carpeta del proyecto.

2.  **Instalar dependencias**:

    ```bash
    npm install
    ```

3.  **Configurar variables de entorno**:
    Crea un archivo `.env` en la raíz del proyecto basándote en el siguiente ejemplo:

    ```env
    # Ejemplo de URL de conexión para Neon
    DATABASE_URL="postgresql://usuario:password@ep-cool-project-123456.us-east-2.aws.neon.tech/neondb?sslmode=require"

    JWT_SECRET="tu_secreto_super_seguro"
    JWT_EXPIRES_IN="7d"
    NODE_ENV="development"
    ```

    _Nota: Si usas Neon, asegúrate de obtener la cadena de conexión desde tu dashboard de Neon. Prisma 7 con el adaptador `pg` maneja eficientemente las conexiones serverless._

4.  **Configurar la base de datos con Prisma**:
    Ejecuta las migraciones para crear las tablas en tu base de datos local:

    ```bash
    npx prisma migrate dev
    ```

5.  **Sembrar la base de datos (Opcional)**:
    Si deseas cargar datos iniciales de películas:
    ```bash
    npm run seed:movies
    ```

## ▶️ Ejecución

Para iniciar el servidor en modo desarrollo (con `nodemon` para recarga automática):

```bash
npm run dev
```

El servidor se iniciará en `http://localhost:5001`.

## 📡 Endpoints Principales

### Autenticación (`/auth`)

- `POST /auth/register`: Registrar un nuevo usuario.
- `POST /auth/login`: Iniciar sesión y obtener token JWT.
- `POST /auth/logout`: Cerrar sesión.

### Películas (`/movies`)

- `GET /movies`: Obtener lista de películas.
- `GET /movies/:id`: Obtener detalles de una película.
- `POST /movies`: Crear una nueva película.
- `PUT /movies/:id`: Actualizar una película.
- `DELETE /movies/:id`: Eliminar una película.

### Watchlist (`/watchlist`)

**Nota:** Estas rutas están protegidas y requieren un token Bearer en el header `Authorization`.

- `POST /watchlist`: Agregar una película a tu lista de seguimiento.
  - Body: `{ "movieId": "uuid", "status": "PLANNED", "rating": 8, "notes": "..." }`
- `PUT /watchlist/:id`: Actualizar un ítem de la lista.
- `DELETE /watchlist/:id`: Eliminar un ítem de la lista.

## 🧪 Testing

Puedes probar los endpoints utilizando **Postman** o **cURL**. Recuerda configurar el header `Authorization: Bearer <token>` para las rutas protegidas.
