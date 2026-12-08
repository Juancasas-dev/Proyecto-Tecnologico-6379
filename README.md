# Proyecto Tecnológico 
# Integrantes
- Bamberger Buleje, Lady Margareth Elvira
- Ayala Ynfante,Yrene
- Pomatay Jacume, Cinthia Adela 
- Casas Herrera, Juan Manuel


## Descripción
Aplicación fullstack desarrollada con:
- Backend: Node.js + TypeScript
- Frontend: React + Tailwind
- Base de datos: MongoDB

## Cómo ejecutarlo

Necesitas Node.js 20 o superior y una base MongoDB (local o un cluster gratuito de MongoDB Atlas).

**1. Backend**

```bash
cd backend
npm install
```

Crea el archivo `.env` dentro de la carpeta `backend/` con este contenido:

```env
MONGO_URI=mongodb://localhost:27017/sivweb
JWT_SECRET=un-texto-largo-y-secreto
EMAIL_USER=tu-correo@gmail.com
EMAIL_PASS=contraseña-de-aplicacion
```

`EMAIL_USER` y `EMAIL_PASS` solo sirven para recuperar contraseña por correo; sin ellos lo demás funciona.

```bash
npm run seed:productos   # opcional: categorías y productos de ejemplo
npm run dev              # http://localhost:3000
```

**2. Crear el primer usuario**

La base empieza vacía. Con el backend corriendo, envía una petición `POST` a `http://localhost:3000/api/auth/register` (con Postman, curl o la herramienta que prefieras) con este JSON:

```json
{
  "nombre": "Dueño Demo",
  "username": "dueno",
  "email": "dueno@demo.com",
  "password": "Demo12345",
  "rol": "dueño"
}
```

**3. Frontend**

```bash
cd frontend
npm install
npm run dev              # http://localhost:5173
```

Inicia sesión con `dueno` / `Demo12345`.
