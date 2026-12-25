# CV Generator Pro

Generador de currículums profesionales. El frontend es Vue 3 + Vite; el backend es Node.js + Express + MongoDB. Permite editar un CV, exportarlo a PDF, compartirlo y generar códigos QR.

Guía de orientación original: [`START_HERE.md`](START_HERE.md). Índice de documentos: [`docs/DOCUMENTATION_INDEX.md`](docs/DOCUMENTATION_INDEX.md).

## Estructura

```
cv-generator-pro/
├── cv-generator-backend/     API Express (CRUD, autenticación, tests Jest)
├── metgo3d-cv-generator/     Frontend Vue 3 (editor, PDF, i18n)
├── scripts/                  Automatización local (setup, dev, build)
├── docs/                     Fases, informes, guías y salidas de tests
├── START_HERE.md             Guía rápida
└── README.md                 Este archivo
```

## Requisitos

- Node.js 18 o superior
- npm
- Git
- MongoDB local o una URI de MongoDB Atlas

## Inicio rápido (Windows)

```powershell
.\scripts\quickstart.ps1
```

El script verifica requisitos, instala dependencias, crea los `.env` de ejemplo e inicia backend y frontend.

- Frontend: http://localhost:5173
- Backend: http://localhost:5000

## Inicio manual

```powershell
# Backend
cd cv-generator-backend
copy .env.example .env
npm install
npm run dev

# Frontend (otra terminal)
cd metgo3d-cv-generator
copy .env.example .env
npm install
npm run dev
```

Variables mínimas:

- `cv-generator-backend/.env`: `MONGODB_URI`, `JWT_SECRET`, `FRONTEND_URL`
- `metgo3d-cv-generator/.env`: `VITE_API_URL=http://localhost:5000/api`

No subas archivos `.env` reales. Usa solo los `.env.example` del repositorio.

## Pruebas y build

```powershell
cd cv-generator-backend
npm test

cd ..\metgo3d-cv-generator
npm run test -- --run
npm run build
```

## Documentación

| Tema | Archivo |
|------|---------|
| Primeros pasos | [`START_HERE.md`](START_HERE.md) |
| Scripts | [`scripts/SCRIPTS_GUIDE.md`](scripts/SCRIPTS_GUIDE.md) |
| Análisis del proyecto | [`docs/PROJECT_REVIEW.md`](docs/PROJECT_REVIEW.md) |
| Resumen | [`docs/EXECUTIVE_SUMMARY.md`](docs/EXECUTIVE_SUMMARY.md) |
| Mejoras | [`docs/IMPROVEMENTS.md`](docs/IMPROVEMENTS.md) |
| GitHub Actions | [`docs/GITHUB_ACTIONS_GUIDE.md`](docs/GITHUB_ACTIONS_GUIDE.md) |
| Docker | [`docs/DOCKER_GUIDE.md`](docs/DOCKER_GUIDE.md) |

## Repositorio

https://github.com/miguellucero123/cv-generator-pro
