<div align="center">

# Samuel Bermudez

**Junior Software Developer** — Barcelona, España

[![Email](https://img.shields.io/badge/Email-samuelbermudez2812%40gmail.com-333?style=flat-square&logo=gmail&logoColor=white)](mailto:samuelbermudez2812@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-samxssj-333?style=flat-square&logo=github&logoColor=white)](https://github.com/samxssj)

</div>

---

## About Me

Desarrollador junior full-stack, formado en Desarrollo de Aplicaciones Multiplataforma (DAM). Nacido en Colombia, afincado en Barcelona. Vengo de un año de experiencia corporativa en un departamento IT (desarrollo interno + infraestructura) y, en paralelo, he construido varios proyectos full-stack completos por mi cuenta — desde una plataforma de gestión para un negocio real hasta un e-commerce con pagos y visor 3D.

Me interesa el desarrollo full-stack con TypeScript/Next.js en el frontend y Node/PostgreSQL en el backend, con atención real a seguridad (auth, validación, rate limiting) y a que el producto funcione en producción, no solo en local.

## Current Focus

- Buscando primera/segunda oportunidad como Junior / Junior+ Full Stack o Backend en España/Europa.
- Profundizando en Next.js App Router (Server Actions, RSC) y Postgres con RLS (Supabase).
- Consolidando testing (Vitest + Playwright) como práctica habitual, no como extra.

## Technologies

**Languages**
`TypeScript` `JavaScript` `Python` `SQL`

**Frontend**
`React` `Next.js` `Vite` `Tailwind CSS` `Three.js / React Three Fiber` `Framer Motion` `Zustand` `TanStack Query` `React Hook Form`

**Backend**
`Node.js` `Express` `Prisma` `PostgreSQL` `Supabase (Auth + RLS)` `Socket.IO` `JWT` `Zod`

**Payments / Email / Infra**
`Stripe` `Resend` `Nodemailer` `Google Calendar API` `Docker` `Docker Compose` `Traefik` `Vercel`

**Testing**
`Vitest` `Playwright` `Jest` `Supertest`

---

## Featured Projects

<details>
<summary><b>Grapplers Paradise — Web + panel de administración</b></summary>

<br/>

Ecosistema digital para una academia de Brazilian Jiu-Jitsu real (El Masnou, Barcelona): sitio público, alta de alumnos con firma digital, y panel de administración privado (alumnos, cuotas, seguros, facturación en PDF, planes).

| | |
|---|---|
| **Stack** | Next.js 15 (App Router) · TypeScript · Tailwind v4 · Prisma · PostgreSQL 16 · Supabase Auth |
| **Arquitectura** | App unificada con route groups para separar sitio público y panel admin |
| **Seguridad** | Middleware de sesión + `requireAuth()` en cada Server Action mutante (defense-in-depth) |
| **Infra** | Docker Compose (app + Postgres), despliegue en Vercel |

</details>

<details>
<summary><b>NutriCita — Reservas para consulta de nutrición</b></summary>

<br/>

Sistema de reserva de citas: reserva pública, cuestionario pre-visita, panel de gestión, emails automáticos, recordatorios 24h y sincronización con Google Calendar.

| | |
|---|---|
| **Stack** | Next.js 16 · TypeScript · Tailwind v4 · Supabase (Postgres + Auth + RLS) · Resend · Google Calendar API |
| **Testing** | Vitest (unit) + Playwright (e2e) |
| **Email** | Doble proveedor configurable: SMTP (pruebas) / Resend (producción) |

</details>

<details>
<summary><b>PortHive — Client portal para agencias (SaaS multi-tenant)</b></summary>

<br/>

Portal white-label donde una agencia gestiona clientes, proyectos, entregables y facturas, y cada cliente accede a su propio portal con la marca de la agencia.

| | |
|---|---|
| **Stack** | Next.js 16 (RSC, Server Actions) · Supabase (Postgres + RLS) · Stripe (suscripciones + facturación) |
| **Seguridad** | CSP con nonce, rate limiting, aislamiento multi-tenant vía RLS, emails con HTML escapado |
| **Roles** | Dashboard de agencia + portal de cliente con routing basado en rol |

</details>

<details>
<summary><b>SAMX E-Commerce — Tienda de equipamiento de artes marciales</b></summary>

<br/>

Plataforma e-commerce full-stack de portfolio con arquitectura de tres servicios: pagos reales, visor 3D de producto y generación automática de modelos 3D por IA.

| | |
|---|---|
| **Stack** | Backend: Express + PostgreSQL + JWT (cookies HTTP-only) + Stripe. Frontend: React + Vite + TanStack Query + Zustand. Microservicio Python para eliminar fondo de imágenes |
| **Seguridad** | JWT dual (access 15min + refresh 7d), bcrypt, helmet, rate limiting, validación Zod en boundaries |
| **Testing** | Jest + Supertest (backend) |

</details>

<details>
<summary><b>GP Tournament Manager — Gestor de torneos BJJ en tiempo real</b></summary>

<br/>

Gestión de brackets/llaves de torneo en vivo, con sincronización cliente-servidor por WebSocket.

| | |
|---|---|
| **Stack** | Cliente: React + Vite + Socket.IO client + Zustand + dnd-kit (drag & drop de llaves). Servidor: Express + Socket.IO |
| **Comunicación** | Eventos en tiempo real vía WebSocket, no REST, para el estado en vivo del torneo |

</details>

---

## Experience

**Técnico IT / Desarrollador Full Stack** — Grupo Marrones (ELS SACS VOLADORS, S.L.)
*Mayo 2025 — Mayo 2026*

- Desarrollo de aplicaciones internas con Java, React y SQL.
- Gestión de infraestructura tecnológica, servidores y soporte helpdesk.
- Implementación de contenedores y despliegues con Docker.
- Mantenimiento y optimización de bases de datos PostgreSQL.
- Automatización de procesos internos y documentación técnica.

**Técnico informático en prácticas** — Grupo Marrones (ELS SACS VOLADORS, S.L.)
*Noviembre 2022 — Mayo 2023*

- Mantenimiento y reparación de hardware.
- Configuración de redes y gestión de Active Directory.
- Soporte técnico a usuarios y preparación de equipos.

## Education

- **CFGS Desarrollo de Aplicaciones Multiplataforma (DAM)** — Bemen 3, Barcelona (2023–2025)
- **CFGM Microinformática y Redes** — IES Thos i Codina, Mataró (2021–2023)
- **First Certificate in English (B2)** — Red Bus English S.L. (2022)

## Contact

[![Email](https://img.shields.io/badge/-samuelbermudez2812%40gmail.com-333?style=for-the-badge&logo=gmail&logoColor=white)](mailto:samuelbermudez2812@gmail.com)
[![GitHub](https://img.shields.io/badge/-samxssj-333?style=for-the-badge&logo=github&logoColor=white)](https://github.com/samxssj)

