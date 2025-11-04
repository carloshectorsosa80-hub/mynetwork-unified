[README.md](https://github.com/user-attachments/files/23331990/README.md)
# MyNetwork - Proyecto Unificado (Next.js + Express + Prisma)

Estructura mínima lista para arrancar localmente. Este es un scaffold de ejemplo — requiere instalación de dependencias.

Estructura principal:
```
mynetwork/
├─ app/                 → Next.js (frontend)
├─ api/                 → Express + Prisma (backend)
├─ prisma/              → schema.prisma (para la DB)
├─ docker-compose.yml   → Postgres + Adminer
├─ package.json         → scripts para dev (frontend + api)
├─ .env.example
└─ README.md
```

## Quickstart (local)
1. Clonar/extraer el proyecto y entrar en la carpeta `mynetwork_unified`.
2. Copiar `.env.example` a `.env` y ajustar variables si es necesario.
3. Levantar la DB con Docker (opcional):
   ```bash
   docker-compose up -d
   ```
4. Instalar dependencias para API y Frontend:
   ```bash
   cd api && npm install
   cd ../app && npm install
   ```
5. Inicializar la DB y migraciones (en `api`):
   ```bash
   npx prisma generate
   npx prisma migrate dev --name init
   ```
6. Levantar localmente (en dos terminales o usar `concurrently`):
   ```bash
   # Terminal 1 (API)
   cd api && npm run dev
   # Terminal 2 (Frontend)
   cd ../app && npm run dev
   ```

## Notas
- NextAuth está configurado con Credentials y Google placeholder (configura CLIENT_ID/SECRET en el .env).
- Los archivos son plantillas mínimas pensadas para desarrollo local y pruebas. Revisar seguridad antes de producción.
