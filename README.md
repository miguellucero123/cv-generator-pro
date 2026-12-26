# CV Generator Pro

Generador de currículums. El frontend es Vue 3 y Vite. El backend es Node.js, Express y MongoDB. Permite editar un CV, exportarlo a PDF, compartirlo y generar un código QR.

Repositorio: https://github.com/miguellucero123/cv-generator-pro

No hay una URL pública de esta aplicación verificada en esta revisión. El repositorio no tiene archivo `LICENSE`.

La guía de orientación original sigue en [`START_HERE.md`](START_HERE.md). El índice largo de documentos está en [`docs/DOCUMENTATION_INDEX.md`](docs/DOCUMENTATION_INDEX.md).

## Estructura

```
cv-generator-pro/
├── cv-generator-backend/     API Express: CRUD, autenticación y pruebas Jest
├── metgo3d-cv-generator/     Frontend Vue 3: editor, PDF e idiomas
├── scripts/                  Setup, desarrollo y build en Windows
├── docs/                     Fases, informes y guías
├── START_HERE.md             Guía de primer uso
└── README.md                 Este archivo
```

## Requisitos

- Node.js 18 o superior (`START_HERE.md`)
- npm
- Git
- MongoDB local, o una URI de MongoDB Atlas

## Inicio rápido en Windows

```powershell
.\scripts\quickstart.ps1
```

El script revisa requisitos, instala dependencias, crea los `.env` desde los ejemplos e inicia backend y frontend.

- Frontend: http://localhost:5173 (puerto por defecto de Vite; `vite.config.js` no fija otro)
- Backend: http://localhost:5000 (`PORT` en el `.env.example` del backend)

## Inicio manual

```powershell
cd cv-generator-backend
copy .env.example .env
npm install
npm run dev
```

En otra terminal:

```powershell
cd metgo3d-cv-generator
copy .env.example .env
npm install
npm run dev
```

Variables mínimas:

| Archivo | Variables |
|---|---|
| `cv-generator-backend/.env` | `MONGODB_URI`, `JWT_SECRET`, `FRONTEND_URL` |
| `metgo3d-cv-generator/.env` | `VITE_API_URL=http://localhost:5000/api` |

Los `.env.example` traen valores de marcador. Hay que reemplazar `JWT_SECRET` antes de cualquier uso que no sea local. Los `.env` reales no se suben al repositorio.

OAuth de Google y LinkedIn, Cloudinary y SMTP son opcionales y están comentados o con marcadores en el ejemplo del backend. Sin esas claves, esas integraciones no quedan operativas.

## Pruebas y build

```powershell
cd cv-generator-backend
npm test

cd ..\metgo3d-cv-generator
npm run test -- --run
npm run build
```

El frontend también tiene `npm run lint`. El backend de desarrollo usa `npm run dev` (nodemon). Producción del backend: `npm start`.

## Qué no está aquí

- Una base de usuarios real ni un despliegue de producción documentado.
- Secretos de MongoDB, JWT, OAuth, Cloudinary o correo.

## Documentación

| Tema | Archivo |
|---|---|
| Primeros pasos | [`START_HERE.md`](START_HERE.md) |
| Scripts | [`scripts/SCRIPTS_GUIDE.md`](scripts/SCRIPTS_GUIDE.md) |
| Índice | [`docs/DOCUMENTATION_INDEX.md`](docs/DOCUMENTATION_INDEX.md) |
| Docker | [`docs/DOCKER_GUIDE.md`](docs/DOCKER_GUIDE.md) |
| GitHub Actions | [`docs/GITHUB_ACTIONS_GUIDE.md`](docs/GITHUB_ACTIONS_GUIDE.md) |
