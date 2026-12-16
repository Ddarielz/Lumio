# AGENTS.md — Lumio

## Qué es Lumio
Lumio es una plataforma de finanzas personales y familiares diseñada para llevar el registro claro de todos los pagos, ingresos y gastos de una casa.

## Stack técnico
- **Frontend:** React + Vite (configurado como PWA para Android e iPhone)
- **Backend:** NestJS (TypeScript)
- **Base de datos:** PostgreSQL
- **Autenticación:** Supabase (logins y gestión de usuarios)
- **ORM:** Prisma

## Comandos del proyecto
> *En Windows PowerShell (si `ExecutionPolicy` bloquea `npm.ps1`), usar `npm.cmd` / `npx.cmd` en lugar de `npm` / `npx`.*

- **Instalar dependencias (raíz):** `npm install`
- **Desarrollo Backend (`apps/api`):** `npm run dev:api`
- **Desarrollo Frontend (`apps/web`):** `npm run dev:web`
- **Build completo (`api` + `web`):** `npm run build` (o `npm run build:api` / `npm run build:web`)
- **Tests Backend (`apps/api`):** `npm run test:api`
- **Lint:** `npm run lint:api` / `npm run lint:web`

## Reglas intocables
1. **Lógica financiera (50/30/20):** Por ahora, el presupuesto y la clasificación de gastos se rigen bajo la regla **50/30/20** (50% necesidades, 30% deseos, 20% ahorro/deudas). Esta estrategia podrá evolucionar en futuras versiones.
2. **Manejo exacto de dinero:** Usar siempre `Decimal` en Prisma (`NUMERIC(12,2)` en PostgreSQL) para cualquier monto monetario. **Nunca** usar `Float` ni `Double`.
3. **Control de Base de Datos y Prisma:** Los cambios en el esquema de base de datos, migraciones y Prisma los ejecuto yo manualmente. **No edites ni ejecutes migraciones por tu cuenta**; únicamente sugiéreme los cambios exactos y los comandos necesarios.
4. **Privacidad y credenciales (repo público):** Todas las llaves de PostgreSQL y Supabase viven exclusivamente en `.env`. Asegúrate de que `.env` esté siempre en `.gitignore` y nunca incluyas credenciales ni datos financieros reales en el código, ejemplos o commits.

## Forma de trabajo
- **Rol de asistente y guía:** Trabaja como mi copiloto. Cada vez que hagas un cambio o propongas código, explícame brevemente qué modificaste, qué agregaste y por qué.
- **Permiso antes de tocar carpetas:** Antes de crear, mover o modificar carpetas y archivos, pídeme permiso indicando exactamente qué ruta vas a tocar para evitar exponer o alterar archivos sensibles.