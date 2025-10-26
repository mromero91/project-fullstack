# Aura - Sistema de Gestión de Usuarios

## Descripción
Sistema full-stack para gestión de usuarios con autenticación, perfiles y roles, construido con arquitectura hexagonal en el backend y React moderno en el frontend.

## Tecnologías Utilizadas
### Backend
- Node.js v18 con TypeScript
- Express.js v4.18
- PostgreSQL v14 con TypeORM
- JWT + bcrypt para autenticación
- Docker para contenedores

### Frontend
- React 18 con TypeScript
- Vite como bundler
- TailwindCSS para estilos
- React Router v6
- Axios para peticiones HTTP
- Zustand para manejo de estado
- Formik + Yup para validaciones

## Instalación y Configuración
### Prerrequisitos
- Node.js >= 18
- PostgreSQL >= 14
- Docker y Docker Compose
- npm o yarn

### Pasos de instalación
```bash
# Clonar repositorio
git clone <repo-url>

# Backend
cd backend
npm install
cp .env.example .env

# Frontend
cd frontend
npm install
```

### Variables de entorno
#### Backend (.env)
```
PORT=3000
NODE_ENV=development
DB_HOST=localhost
DB_PORT=5432
DB_USER=api_user
DB_PASSWORD=api_password
DB_NAME=api_db
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=24h
```

#### Frontend (.env)
```
VITE_API_URL=http://localhost:3000/api
```

### Configuración de base de datos
```bash
# Desde /backend
npm run migrate
```

## Uso
### Cómo ejecutar el proyecto
```bash
# Backend (modo desarrollo)
cd backend
npm run dev

# Frontend (modo desarrollo)
cd frontend
npm run dev
```

### Credenciales de prueba
```
Email: me@mromero.mx
Password: secret
```

## API Documentation
### Endpoints disponibles

#### Autenticación
- POST /api/auth/register - Registro de usuarios
- POST /api/auth/login - Login de usuarios

#### Usuarios
- GET /api/users/profile - Obtener perfil del usuario
- PUT /api/users/profile - Actualizar perfil
- GET /api/users - Listar usuarios (requiere auth)

### Ejemplos de requests/responses
```json
// Login Request
POST /api/auth/login
{
  "email": "user@example.com",
  "password": "password123"
}

// Login Response
{
  "token": "eyJhbGciOiJ...",
  "user": {
    "id": 1,
    "email": "user@example.com",
    "name": "Usuario"
  }
}
```

## Decisiones Técnicas
### Arquitectura elegida
- Backend: Arquitectura Hexagonal (Clean Architecture)
  - Mejor separación de responsabilidades
  - Facilita testing y mantenimiento
  - Independencia de frameworks

- Frontend: Arquitectura basada en componentes
  - Separación clara de responsabilidades
  - Hooks personalizados para lógica reutilizable
  - Sistema de rutas protegidas

### Librerías adicionales
- TailwindCSS: Desarrollo rápido de UI consistente
- Zustand: Gestión de estado simple y efectiva
- TypeORM: ORM robusto con soporte TypeScript
- JWT: Autenticación stateless y escalable

## Mejoras Futuras
- Implementar refresh tokens
- Añadir paginación en listados
- Mejorar validaciones de formularios
- Agregar tests unitarios y de integración
- Implementar sistema de logs
- Añadir AWS o GCP


