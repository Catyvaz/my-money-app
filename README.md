# My Money App

Aplicación de gestión de dinero con arquitectura monorepo.

## Estructura del Proyecto

```
My Money App/
├── frontend/          # Aplicación React
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
├── backend/           # Servidor NestJS
│   ├── src/
│   ├── test/
│   ├── package.json
│   └── ...
└── package.json       # Configuración raíz
```

## Requisitos

- Node.js (v16 o superior)
- npm o yarn

## Instalación

El proyecto ya tiene las dependencias instaladas. Si necesitas reinstalarlas:

### Frontend (React)
```bash
cd frontend
npm install
npm start
```

### Backend (NestJS)
```bash
cd backend
npm install
npm run start
```

## Desarrollo

- **Frontend**: Se ejecuta en `http://localhost:3000`
- **Backend**: Se ejecuta en `http://localhost:3001` (puedes configurar el puerto)

## Docker

El proyecto incluye contenedores separados para frontend (React + Nginx) y backend (NestJS).
Tambien incluye un contenedor de PostgreSQL para persistencia de datos.

### Puertos con Docker

- **Frontend**: `http://localhost:8080`
- **Backend**: `http://localhost:3001`
- **PostgreSQL**: `localhost:5432`

### Levantar todo con Docker Compose

Desde la raiz del proyecto:

```bash
docker compose up --build -d
```

### Ver logs

```bash
docker compose logs -f
```

### Detener contenedores

```bash
docker compose down
```

### Variables usadas por defecto

- Backend:
	- `PORT=3000` (puerto interno del contenedor)
	- `FRONTEND_ORIGIN=http://localhost:8080` (CORS)
	- `DB_HOST=postgres`
	- `DB_PORT=5432`
	- `DB_USERNAME=mymoney_user`
	- `DB_PASSWORD=mymoney_pass`
	- `DB_NAME=mymoney`
- Frontend:
	- `REACT_APP_API_URL=http://localhost:3001` (URL publica del backend)
- PostgreSQL:
	- `POSTGRES_DB=mymoney`
	- `POSTGRES_USER=mymoney_user`
	- `POSTGRES_PASSWORD=mymoney_pass`

### Como usar PostgreSQL en este proyecto

1. Levanta todo con Docker Compose:

```bash
docker compose up --build -d
```

2. Verifica que los contenedores esten arriba:

```bash
docker compose ps
```

3. Tu backend NestJS ya intenta conectarse a PostgreSQL mediante TypeORM usando variables de entorno.

4. Para desarrollo fuera de Docker, usa `backend/.env.example` como base para crear tu archivo `.env` y apunta `DB_HOST=localhost`.

5. Para modelar tablas, crea entidades TypeORM en tus modulos (por ejemplo category, expenses, income).

### Conexion rapida a PostgreSQL desde terminal

```bash
docker compose exec postgres psql -U mymoney_user -d mymoney
```

### Notas

- El frontend se compila para produccion y se sirve con Nginx.
- El backend se compila en una etapa de build y corre con dependencias de produccion.
- Si agregas rutas cliente en React, Nginx ya incluye `try_files` para SPA.

## Scripts Disponibles

### Backend (desde la carpeta backend)
- `npm run start` - Iniciar servidor en modo desarrollo
- `npm run start:dev` - Modo desarrollo con hot-reload
- `npm run build` - Compilar para producción
- `npm run test` - Ejecutar tests

### Frontend (desde la carpeta frontend)
- `npm start` - Iniciar aplicación en desarrollo
- `npm run build` - Compilar para producción
- `npm test` - Ejecutar tests
- `npm run eject` - Exponer configuración (irreversible)

## Próximos Pasos

1. Configurar variables de entorno en ambas carpetas
2. Crear modelos y servicios en el backend
3. Diseñar la interfaz en el frontend
4. Conectar frontend con backend mediante API REST o GraphQL
# my-money-app
# my-money-app
