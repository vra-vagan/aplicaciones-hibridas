# CazaTalentos

Portal de empleo full stack con MERN. Los usuarios se registran, inician sesión, consultan vacantes y empresas y se postulan a las vacantes. Los administradores gestionan vacantes, empresas, postulaciones y usuarios.

- `backend/`: API REST con Node.js, Express, MongoDB y JWT.
- `frontend/`: aplicación con React.

## Deploy

- Sitio (frontend en Vercel): https://aplicaciones-hibridas-tawny.vercel.app/
- API (backend en Render): https://cazatalentos-api-9jr4.onrender.com/api/vacantes
- Base de datos: MongoDB Atlas

El backend en Render usa el plan gratuito: si estuvo inactivo, la primera petición puede tardar alrededor de un minuto.

### Variables de entorno

Backend (`backend/.env`, ver `backend/.env.example`):

| Variable | Descripción |
|---|---|
| `MONGODB_URI` | Cadena de conexión a MongoDB (Atlas en producción) |
| `JWT_SECRET` | Clave para firmar los tokens |
| `JWT_EXPIRES_IN` | Duración del token, por ejemplo `2h` |
| `CORS_ORIGIN` | Orígenes permitidos separados por coma (URL del frontend) |
| `PORT` | Puerto del servidor (Render lo define solo) |

Frontend (`frontend/.env`, ver `frontend/.env.example`):

| Variable | Descripción |
|---|---|
| `VITE_API_URL` | URL base del backend, sin `/` al final |

Para cargar los datos de prueba: `npm run seed` dentro de `backend/`.

## Alumnos

- Arakelian Vagan
- White Leonard
