<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=260&section=header&text=Samuel%20Bermudez&fontSize=58&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Junior%20Software%20Developer%20%7C%20Full%20Stack&descAlignY=55&descSize=20)

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=1000&color=A78BFA&center=true&vCenter=true&width=650&lines=Full+Stack+Developer+%7C+TypeScript+%2F+Next.js;Node.js+%2B+PostgreSQL+%2B+Supabase;Building+real+products%2C+not+demos;Open+to+Junior+%2F+Junior%2B+roles" alt="Typing SVG" /></a>

<br/>

![DAM](https://img.shields.io/badge/DAM-Multiplatform%20App%20Development-6D28D9?style=flat-square&labelColor=0D0221)
![Location](https://img.shields.io/badge/📍-Barcelona,%20Spain-4C1D95?style=flat-square&labelColor=0D0221)

<br/>

<a href="mailto:samuelbermudez2812@gmail.com"><img src="https://img.shields.io/badge/Email-4C1D95?style=for-the-badge&logo=gmail&logoColor=white&labelColor=1a1a2e" /></a>
<a href="https://www.linkedin.com/in/samuel-bermudez-rodriguez/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=inspire&logoColor=white&labelColor=1a1a2e" /></a>
<a href="https://github.com/samxssj" target="_blank"><img src="https://img.shields.io/badge/GitHub-8B5CF6?style=for-the-badge&logo=github&logoColor=white&labelColor=1a1a2e" /></a>

<br/><br/>

![Profile Views](https://komarev.com/ghpvc/?username=samxssj&style=flat-square&color=7c3aed&label=PROFILE+VIEWS)
![Followers](https://img.shields.io/github/followers/samxssj?style=flat-square&color=6D28D9&labelColor=0D0221&label=FOLLOWERS)

<br/>

[![ES](https://img.shields.io/badge/🇪🇸-Español-333?style=for-the-badge&labelColor=1a1a2e)](README.md) [![EN](https://img.shields.io/badge/🇬🇧-English-7C3AED?style=for-the-badge&labelColor=1a1a2e)](README.en.md)

</div>

---

## ⟡ About Me

Junior full-stack developer, trained in Multiplatform Application Development (DAM). Born in Colombia, based in Barcelona. I spent a year in a corporate IT department (internal development + infrastructure) and, in parallel, built several complete full-stack projects on my own — from a management platform for a real business to an e-commerce with payments and a 3D viewer.

I'm focused on full-stack development with TypeScript/Next.js on the frontend and Node/PostgreSQL on the backend, with real attention to security (auth, validation, rate limiting) and making sure the product actually works in production, not just locally.

**Current Focus:**
- 🔍 Looking for my next Junior / Junior+ Full Stack or Backend role in Spain/Europe
- 📚 Deepening Next.js App Router (Server Actions, RSC) and Postgres with RLS (Supabase)
- 🧪 Making testing (Vitest + Playwright) a habit, not an extra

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
<summary><b>🥋 Grapplers Paradise — Website + admin panel</b></summary>

<br/>

Digital ecosystem for a real Brazilian Jiu-Jitsu academy (El Masnou, Barcelona, ~300 students): public site, student sign-up with digital signature, and a private admin panel (students, fees, insurance, PDF invoicing, plans).

| | |
|---|---|
| **Stack** | Next.js 15 (App Router) · TypeScript · Tailwind v4 · Prisma · PostgreSQL 16 · Supabase Auth |
| **Architecture** | Single app using route groups to separate public site and admin panel |
| **Security** | Session middleware + `requireAuth()` on every mutating Server Action (defense-in-depth) |
| **Infra** | Docker Compose (app + Postgres), deployed on Vercel |

</details>

<details>
<summary><b>🥗 NutriCita — Booking system for nutrition consultations</b></summary>

<br/>

Appointment booking system: public booking, pre-visit questionnaire, management panel, automated emails, 24h reminders, and Google Calendar sync.

| | |
|---|---|
| **Stack** | Next.js 16 · TypeScript · Tailwind v4 · Supabase (Postgres + Auth + RLS) · Resend · Google Calendar API |
| **Testing** | Vitest (unit) + Playwright (e2e) |
| **Email** | Configurable dual provider: SMTP (testing) / Resend (production) |

</details>

<details>
<summary><b>🏢 PortHive — Client portal for agencies (multi-tenant SaaS)</b></summary>

<br/>

White-label portal where an agency manages clients, projects, deliverables, and invoices, and each client gets their own portal branded with the agency's identity.

| | |
|---|---|
| **Stack** | Next.js 16 (RSC, Server Actions) · Supabase (Postgres + RLS) · Stripe (subscriptions + billing) |
| **Security** | Nonce-based CSP, rate limiting, multi-tenant isolation via RLS, HTML-escaped emails |
| **Roles** | Agency dashboard + client portal with role-based routing |

</details>

<details>
<summary><b>🛒 SAMX E-Commerce — Combat sports equipment store</b></summary>

<br/>

Full-stack e-commerce portfolio platform with a three-service architecture: real payments, 3D product viewer, and automatic AI-generated 3D models.

| | |
|---|---|
| **Stack** | Backend: Express + PostgreSQL + JWT (HTTP-only cookies) + Stripe. Frontend: React + Vite + TanStack Query + Zustand. Python microservice for background removal |
| **Security** | Dual JWT (15min access + 7d refresh), bcrypt, helmet, rate limiting, Zod validation at boundaries |
| **Testing** | Jest + Supertest (backend) |

</details>

<details>
<summary><b>🥋 GP Tournament Manager — Real-time BJJ tournament manager</b></summary>

<br/>

Live tournament bracket management with real-time client-server sync over WebSocket.

| | |
|---|---|
| **Stack** | Client: React + Vite + Socket.IO client + Zustand + dnd-kit (bracket drag & drop). Server: Express + Socket.IO |
| **Communication** | Real-time events over WebSocket, not REST, for live tournament state |

</details>

---

## ⟡ Experience

**IT Technician / Full Stack Developer** · Grupo Marrones (ELS SACS VOLADORS, S.L.)
`May 2025 — May 2026`

- Internal application development with Java, React and SQL
- Technology infrastructure, server management and helpdesk support
- Container implementation and deployments with Docker
- PostgreSQL database maintenance and optimization
- Internal process automation and technical documentation
- Streamlined repetitive workshop workflows, cutting time per activity by 50%

`Java` `React` `SQL` `Docker` `PostgreSQL`

**IT Trainee** · Grupo Marrones (ELS SACS VOLADORS, S.L.)
`November 2022 — May 2023`

- Hardware maintenance and repair
- Network configuration and Active Directory management
- User technical support and equipment setup

---

## ⟡ Education

<div align="center">

| Degree | Institution | Period |
|---|---|---|
| CFGS Multiplatform Application Development (DAM) | Bemen 3, Barcelona | 2023–2025 |
| CFGM Microcomputing and Networks | IES Thos i Codina, Mataró | 2021–2023 |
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
