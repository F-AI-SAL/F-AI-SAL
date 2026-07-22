<h1 align="center">Hi, I'm Md Faisal Al Islam 👋</h1>

<p align="center">
  <b>Full-Stack Developer · SaaS Builder · Product-minded Engineer</b><br>
  Building production e-commerce & B2B platforms with Next.js and Django.
</p>

<p align="center">
  <a href="mailto:islammdfaisalal@gmail.com"><img src="https://img.shields.io/badge/Email-islammdfaisalal%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://faisal-portfolio-pink.vercel.app"><img src="https://img.shields.io/badge/Portfolio-Explore_in_3D-1F6D52?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/md-faisal-al-islam-21724b280"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://github.com/F-AI-SAL"><img src="https://img.shields.io/badge/GitHub-F--AI--SAL-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
</p>

---

### 🚀 About Me

I'm a self-driven full-stack developer who ships end-to-end products — from database schema and API design to performance-tuned frontends and production deployments. My work lives in real, customer-facing systems: cross-border wholesale commerce, food ordering & delivery, multi-tenant ERP, and local e-commerce.

- 🔭 Currently building **Izzebuy** — a China → Bangladesh wholesale B2B commerce platform
- 🧰 Comfortable across the whole stack: **Next.js / TypeScript** on the front, **Django & NestJS** on the back
- 🏗️ I like architecture that survives growth — multi-tenancy with Postgres RLS, event-driven outbox patterns, modular monoliths that can split into services
- 🇧🇩 Deep experience wiring products into the **Bangladeshi ecosystem** — bKash/Nagad payments, Pathao/RedX/Steadfast couriers, bilingual UX
- ⚡ I care about the boring-but-critical parts: auth, caching, CI, observability, and page speed

---

### 🛠️ Tech Stack

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Frontend**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Backend**

![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST-A30000?style=flat-square&logo=django&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=flat-square&logo=socketdotio&logoColor=white)

**Infra & DevOps**

![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)

---

### 📦 Featured Projects

#### 🧭 [The Lost Expedition](https://faisal-portfolio-pink.vercel.app) — my portfolio, as a place you walk through
Instead of a scrolling page, a sunlit 3D valley you explore. Five carved gateways hold the
projects below; six relics hold the engineering results, three of them buried under mounds
you dig up with a shovel.

- **Stack:** Next.js 16 · React 19 · react-three-fiber / three.js · Tailwind v4
- Procedural everything — terrain, canopy, ruins and textures are generated at runtime, so
  the site ships no 3D models and no image files
- 2,600 grass blades sway in a vertex-shader breeze; one shadow-casting sun keeps it at 60fps
- Walk with WASD or the on-screen stick, drag to look

**[▶ Enter the valley](https://faisal-portfolio-pink.vercel.app)**

#### 🛒 Izzebuy — Cross-border Wholesale B2B Commerce
A production marketplace that lets Bangladeshi buyers source directly from Chinese wholesale suppliers.

- **Stack:** Next.js 15 (App Router, RSC) · Django REST · PostgreSQL · Vercel + Railway · Cloudflare
- Supplier catalogue ingestion & normalisation for **37k+ products** (auto categorisation, name translation, image re-hosting to object storage)
- **Category-wise freight engine** — per-kg air and per-CBM sea rates driven by a rate card instead of a flat fee
- Image search (photo → live supplier offers), wholesale tier pricing, and a full JWT auth + email-verification flow
- Performance work: region co-location and edge caching took the main product API from **~5s to ~40ms**
- CI/CD with GitHub Actions, branch protection, and Sentry-based error monitoring

> Private repository — happy to walk through the architecture on request.

#### 🍔 [Food Engineering](https://github.com/F-AI-SAL/foodengineering) — Food Ordering & Delivery Platform
A foodpanda-style ordering platform for restaurants, built as a TypeScript monorepo.

- **Stack:** NestJS API (Prisma) · Next.js App Router · API gateway · notifications & realtime services · shared type contracts
- Customer side: menu, cart & checkout, **table reservations**, and **live order tracking** over WebSockets
- Ops side: a full admin control center — orders, riders, coupons, promotions, loyalty, customer segments, live chat, analytics, RBAC & audit log
- Independent services behind a reverse-proxy gateway, with an email/WhatsApp notification queue

#### ⚙️ [Automated ERP](https://github.com/F-AI-SAL/automated-erp) — Multi-tenant Restaurant ERP SaaS · [Live ↗](https://automated-erp.vercel.app)
An automation-first ERP built as a **modular monolith** that can be split into microservices without rewriting business logic.

- **Multi-tenancy via PostgreSQL Row-Level Security** — tenant isolation enforced by the database, not application code
- **Event-driven with the Postgres Outbox pattern:** durable, at-least-once, idempotent delivery at zero extra infra — swappable to Kafka behind one `EventBus` interface
- Bounded-context modules (core / sales / inventory / finance / billing); a sale posts an event that depletes stock and rolls up P&L automatically
- Workflow automation through **n8n** (low-stock alerts, WhatsApp reports, AI OCR), plus a standalone outbox dispatcher worker

#### 👕 [Clothing Shop](https://github.com/F-AI-SAL/clothingshop) — Production E-commerce for Bangladesh · [Live ↗](https://clothingshop-tvmt.onrender.com/)
A Django storefront wired into the local Bangladeshi commerce ecosystem.

- **Payments:** bKash, Nagad, and bank transfer · **Couriers:** Pathao, RedX, Steadfast, SA Paribahan
- Product variants, coupons, order lifecycle, CMS-managed banners & navigation, role-based admin
- Enterprise hardening: audit history, GDPR data export & order anonymisation, scheduled S3 backups/restore, Celery background jobs

#### 💄 [Go & Glow](https://github.com/F-AI-SAL/makeupartist) — Conversion-focused Beauty Parlor Site · [Live ↗](https://makeupartist-ten.vercel.app)
A marketing site for a Dhaka beauty parlor, built to actually convert ad traffic.

- Next.js 14 · Tailwind · shadcn/ui · Framer Motion — **bilingual (বাংলা/English)** via i18next
- SEO/marketing built in: LocalBusiness + Service + FAQ JSON-LD, sitemap, Meta Pixel, UTM-tracked campaign landing pages
- Password-protected admin panel and JSON-driven content, so services, pricing, and offers can be updated without a deploy
- MDX-powered blog and a one-line theme switch

---

### 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=F-AI-SAL&show_icons=true&hide_border=true&count_private=true&theme=tokyonight" alt="GitHub stats">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=F-AI-SAL&layout=compact&hide_border=true&theme=tokyonight" alt="Top languages">
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=F-AI-SAL&hide_border=true&theme=tokyonight" alt="GitHub streak">
</p>

---

### 📫 Get in Touch

- 📧 **Email:** [islammdfaisalal@gmail.com](mailto:islammdfaisalal@gmail.com)
- 💼 **LinkedIn:** [md-faisal-al-islam](https://www.linkedin.com/in/md-faisal-al-islam-21724b280)
- 🌐 **Portfolio:** [faisal-portfolio-pink.vercel.app](https://faisal-portfolio-pink.vercel.app)

<p align="center"><i>Open to freelance and contract work on full-stack product builds.</i></p>
