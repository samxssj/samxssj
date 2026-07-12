<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=260&section=header&text=Samuel%20Bermudez&fontSize=58&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Junior%20Software%20Developer%20%7C%20Full%20Stack&descAlignY=55&descSize=20)

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=1000&color=A78BFA&center=true&vCenter=true&width=650&lines=Full+Stack+Developer+%7C+TypeScript+%2F+Next.js;Node.js+%2B+PostgreSQL+%2B+Supabase;Building+real+products%2C+not+demos;Open+to+Junior+%2F+Junior%2B+roles" alt="Typing SVG" /></a>

<br/>

![DAM](https://img.shields.io/badge/DAM-Desarrollo%20de%20Aplicaciones%20Multiplataforma-6D28D9?style=flat-square&labelColor=0D0221)
![Location](https://img.shields.io/badge/📍-Barcelona,%20España-4C1D95?style=flat-square&labelColor=0D0221)

<br/>

<a href="mailto:samuelbermudez2812@gmail.com"><img src="https://img.shields.io/badge/Email-4C1D95?style=for-the-badge&logo=gmail&logoColor=white&labelColor=1a1a2e" /></a>
<a href="https://www.linkedin.com/in/samuel-bermudez-rodriguez/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=inspire&logoColor=white&labelColor=1a1a2e" /></a>
<a href="https://github.com/samxssj" target="_blank"><img src="https://img.shields.io/badge/GitHub-8B5CF6?style=for-the-badge&logo=github&logoColor=white&labelColor=1a1a2e" /></a>

<br/><br/>

![Profile Views](https://komarev.com/ghpvc/?username=samxssj&style=flat-square&color=7c3aed&label=PROFILE+VIEWS)
![Followers](https://img.shields.io/github/followers/samxssj?style=flat-square&color=6D28D9&labelColor=0D0221&label=FOLLOWERS)

<br/>

[![ES](https://img.shields.io/badge/🇪🇸-Español-7C3AED?style=for-the-badge&labelColor=1a1a2e)](README.md) [![EN](https://img.shields.io/badge/🇬🇧-English-333?style=for-the-badge&labelColor=1a1a2e)](README.en.md)

</div>

---

## ⟡ About Me

Desarrollador junior full-stack, formado en Desarrollo de Aplicaciones Multiplataforma (DAM). Nacido en Colombia, afincado en Barcelona. Vengo de un año de experiencia corporativa en un departamento IT (desarrollo interno + infraestructura) y, en paralelo, he construido varios proyectos full-stack completos por mi cuenta — desde una plataforma de gestión para un negocio real hasta un e-commerce con pagos y visor 3D.

Me interesa el desarrollo full-stack con TypeScript/Next.js en el frontend y Node/PostgreSQL en el backend, con atención real a seguridad (auth, validación, rate limiting) y a que el producto funcione en producción, no solo en local.

**Current Focus:**
- 🔍 Buscando primera/segunda oportunidad como Junior / Junior+ Full Stack o Backend en España/Europa
- 📚 Profundizando en Next.js App Router (Server Actions, RSC) y Postgres con RLS (Supabase)
- 🧪 Consolidando testing (Vitest + Playwright) como práctica habitual, no como extra

---

## ⟡ Tech Stack

<div align="center">

**Languages**

![TypeScript](https://skillicons.dev/icons?i=ts) ![JavaScript](https://skillicons.dev/icons?i=js) ![Python](https://skillicons.dev/icons?i=python) ![Java](https://skillicons.dev/icons?i=java)

**Frontend**

![React](https://skillicons.dev/icons?i=react) ![Next.js](https://skillicons.dev/icons?i=nextjs) ![Vite](https://skillicons.dev/icons?i=vite) ![Tailwind](https://skillicons.dev/icons?i=tailwind) ![Three.js](https://skillicons.dev/icons?i=threejs) ![HTML5](https://skillicons.dev/icons?i=html) ![CSS3](https://skillicons.dev/icons?i=css)

**Backend & Databases**

![Node.js](https://skillicons.dev/icons?i=nodejs) ![Express](https://skillicons.dev/icons?i=express) ![Postgres](https://skillicons.dev/icons?i=postgres) ![Prisma](https://skillicons.dev/icons?i=prisma) ![Supabase](https://skillicons.dev/icons?i=supabase)

**Payments, Email & Infra**

![Stripe](https://skillicons.dev/icons?i=stripe) ![Docker](https://skillicons.dev/icons?i=docker) ![Vercel](https://skillicons.dev/icons?i=vercel) ![Git](https://skillicons.dev/icons?i=git) ![VSCode](https://skillicons.dev/icons?i=vscode) ![Linux](https://skillicons.dev/icons?i=linux)

**Testing**

![Vitest](https://skillicons.dev/icons?i=vitest) ![Playwright](https://skillicons.dev/icons?i=playwright) ![Jest](https://skillicons.dev/icons?i=jest)

</div>

---

## ⟡ Featured Projects

<details>
<summary><b>🥋 Grapplers Paradise — Web + panel de administración</b></summary>

<br/>

Ecosistema digital para una academia de Brazilian Jiu-Jitsu real (El Masnou, Barcelona, ~300 alumnos): sitio público, alta de alumnos con firma digital, y panel de administración privado (alumnos, cuotas, seguros, facturación en PDF, planes).

| | |
|---|---|
| **Stack** | Next.js 15 (App Router) · TypeScript · Tailwind v4 · Prisma · PostgreSQL 16 · Supabase Auth |
| **Arquitectura** | App unificada con route groups para separar sitio público y panel admin |
| **Seguridad** | Middleware de sesión + `requireAuth()` en cada Server Action mutante (defense-in-depth) |
| **Infra** | Docker Compose (app + Postgres), despliegue en Vercel |

</details>

<details>
<summary><b>🥗 NutriCita — Reservas para consulta de nutrición</b></summary>

<br/>

Sistema de reserva de citas: reserva pública, cuestionario pre-visita, panel de gestión, emails automáticos, recordatorios 24h y sincronización con Google Calendar.

| | |
|---|---|
| **Stack** | Next.js 16 · TypeScript · Tailwind v4 · Supabase (Postgres + Auth + RLS) · Resend · Google Calendar API |
| **Testing** | Vitest (unit) + Playwright (e2e) |
| **Email** | Doble proveedor configurable: SMTP (pruebas) / Resend (producción) |

</details>

<details>
<summary><b>🏢 PortHive — Client portal para agencias (SaaS multi-tenant)</b></summary>

<br/>

Portal white-label donde una agencia gestiona clientes, proyectos, entregables y facturas, y cada cliente accede a su propio portal con la marca de la agencia.

| | |
|---|---|
| **Stack** | Next.js 16 (RSC, Server Actions) · Supabase (Postgres + RLS) · Stripe (suscripciones + facturación) |
| **Seguridad** | CSP con nonce, rate limiting, aislamiento multi-tenant vía RLS, emails con HTML escapado |
| **Roles** | Dashboard de agencia + portal de cliente con routing basado en rol |

</details>

<details>
<summary><b>🛒 SAMX E-Commerce — Tienda de equipamiento de artes marciales</b></summary>

<br/>

Plataforma e-commerce full-stack de portfolio con arquitectura de tres servicios: pagos reales, visor 3D de producto y generación automática de modelos 3D por IA.

| | |
|---|---|
| **Stack** | Backend: Express + PostgreSQL + JWT (cookies HTTP-only) + Stripe. Frontend: React + Vite + TanStack Query + Zustand. Microservicio Python para eliminar fondo de imágenes |
| **Seguridad** | JWT dual (access 15min + refresh 7d), bcrypt, helmet, rate limiting, validación Zod en boundaries |
| **Testing** | Jest + Supertest (backend) |

</details>

<details>
<summary><b>🥋 GP Tournament Manager — Gestor de torneos BJJ en tiempo real</b></summary>

<br/>

Gestión de brackets/llaves de torneo en vivo, con sincronización cliente-servidor por WebSocket.

| | |
|---|---|
| **Stack** | Cliente: React + Vite + Socket.IO client + Zustand + dnd-kit (drag & drop de llaves). Servidor: Express + Socket.IO |
| **Comunicación** | Eventos en tiempo real vía WebSocket, no REST, para el estado en vivo del torneo |

</details>

---

## ⟡ Experience

**Técnico IT / Desarrollador Full Stack** · Grupo Marrones (ELS SACS VOLADORS, S.L.)
`Mayo 2025 — Mayo 2026`

- Desarrollo de aplicaciones internas con Java, React y SQL
- Gestión de infraestructura tecnológica, servidores y soporte helpdesk
- Implementación de contenedores y despliegues con Docker
- Mantenimiento y optimización de bases de datos PostgreSQL
- Automatización de procesos internos y documentación técnica
- Optimización de flujos repetitivos del taller: reducción del 50% del tiempo por actividad

`Java` `React` `SQL` `Docker` `PostgreSQL`

**Técnico informático en prácticas** · Grupo Marrones (ELS SACS VOLADORS, S.L.)
`Noviembre 2022 — Mayo 2023`

- Mantenimiento y reparación de hardware
- Configuración de redes y gestión de Active Directory
- Soporte técnico a usuarios y preparación de equipos

---

## ⟡ Education

<div align="center">

| Título | Centro | Periodo |
|---|---|---|
| CFGS Desarrollo de Aplicaciones Multiplataforma (DAM) | Bemen 3, Barcelona | 2023–2025 |
| CFGM Microinformática y Redes | IES Thos i Codina, Mataró | 2021–2023 |
| First Certificate in English (B2) | Red Bus English S.L. | 2022 |

</div>

---

## ⟡ GitHub Analytics

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=samxssj&show_icons=true&theme=radical&hide_border=true&bg_color=0D0221&title_color=A78BFA&icon_color=7C3AED&text_color=c9d1d9" width="49%" />
<img src="https://github-readme-streak-stats.herokuapp.com/?user=samxssj&theme=radical&hide_border=true&background=0D0221&ring=7C3AED&fire=A78BFA&currStreakLabel=A78BFA" width="49%" />

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=samxssj&layout=compact&theme=radical&hide_border=true&bg_color=0D0221&title_color=A78BFA&text_color=c9d1d9" width="49%" />

</div>

---

## ⟡ Contribution Activity

<div align="center">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=samxssj&theme=react-dark&bg_color=0D0221&color=A78BFA&line=7C3AED&point=ffffff&hide_border=true" width="100%" />

</div>

---

## ⟡ Connect

<div align="center">

<a href="mailto:samuelbermudez2812@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://www.linkedin.com/in/samuel-bermudez-rodriguez/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=inspire&logoColor=white" /></a>
<a href="https://github.com/samxssj"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>

</div>

---

<div align="center">

![Footer](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=130&section=footer)

</div>
