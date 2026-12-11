# Hola, soy Jose Ayala

Estudiante de **Ingeniería Electrónica (UNAD)** enfocado en **Ciberseguridad / Operaciones de Seguridad (SOC)** y **Desarrollo Back-end** con **TypeScript, Python, Node.js, PostgreSQL, Docker y MCP**. Construyo plataformas de monitoreo/triaje de seguridad y APIs REST seguras con validación estricta, pruebas automatizadas e ingeniería asistida por IA.

---

## Enfoque profesional

- **Ciberseguridad y Operaciones SOC (Entry-Level):** monitoreo de red, evaluación de alertas, análisis de intrusiones, reglas declarativas tipo Sigma mapeadas a MITRE ATT&CK, respuesta a incidentes y reportes forenses.
- **Desarrollo Back-end y Full-Stack Junior:** APIs REST y tiempo real (SSE/WebSockets) con Node.js/TypeScript y Python/Django, modelado relacional en PostgreSQL, autenticación JWT/RBAC, contenedores Docker non-root y CI/CD en GitHub Actions.
- **Desarrollo asistido por IA:** Spec-Driven Development, Agent Skills, servidores MCP de solo lectura con defensa contra prompt injection y validación continua con pruebas automatizadas.

---

## Proyecto insignia

### [SentinelOps — Mini-SIEM y Plataforma de Triaje SOC](https://github.com/RainbowDash23/Mini-SIEM-Plataforma-de-Triaje-SOC-con-Ingesta-en-Tiempo-Real-Servidor-MCP)
Plataforma de triaje SOC e ingesta en tiempo real construida en **TypeScript, React, PostgreSQL 16 y Python 3.12**:
- Motor declarativo de reglas tipo **Sigma** mapeadas a **MITRE ATT&CK** (`T1110`, `T1046`, `T1110.003`, `T1190`, `T1078`), stream en vivo por **SSE**, analítica interactiva **Top IPs / Tácticas MITRE** y exportación forense sanitizada en **Markdown y JSON**.
- **Colector real de logs en Python 3.12** (librería estándar, parsers `auth.log`, Nginx y JSONL) y **servidor MCP de solo lectura** con delimitación contra prompt injection y auditoría.
- Autenticación **JWT/RBAC**, ingesta con API Key hasheada (SHA-256 + `timingSafeEqual`), contenedores **Docker/Kiri non-root**, documentación visual con capturas **WebP** y pipeline **GitHub Actions CI** (Vitest, integración PostgreSQL 16, Playwright E2E, Ruff/pytest y build de imágenes).

`TypeScript` `React` `Fastify` `PostgreSQL 16` `Python 3.12` `MCP` `Sigma / MITRE ATT&CK` `Docker / Kiri` `Playwright` `Vitest` `GitHub Actions`

---

## Otros proyectos destacados

### [lioshort — URL Shortener](https://github.com/RainbowDash23/url-shortener)
Acortador de URLs minimalista con **Next.js 15, TypeScript y Tailwind CSS v4**, redirección HTTP `302` real, conteo atómico de clics, aislamiento anti-IDOR y persistencia dual SQLite/PostgreSQL.
`Next.js 15` `TypeScript` `Tailwind CSS` `SQLite` `PostgreSQL` `Zod` `Vitest`

### [Peripherals Hub](https://github.com/RainbowDash23/peripherals-hub)
Hub de escritorio modular en **Electron, React, TypeScript y `node-hid`** para inspeccionar y configurar periféricos de alto rendimiento (MAD60HE, Ajazz AJ159 Pro) con validación Zod y modo de solo lectura seguro por defecto.
`Electron` `React` `TypeScript` `Tailwind CSS` `node-hid` `Zod`

### [Realtime Chat API](https://github.com/RainbowDash23/realtime-chat-api)
API de mensajería y notificaciones en tiempo real con **Node.js, Express y Socket.io**. Incluye autenticación JWT, chats directos y grupales, presencia online/offline y pruebas automatizadas con Jest y Supertest.
`Node.js` `Express` `Socket.io` `PostgreSQL` `JWT` `Jest`

### [E-commerce API](https://github.com/RainbowDash23/ecommerce-api)
API REST para tienda en línea construida con **Django REST Framework**, gestión de productos, carritos, órdenes e inventario sobre PostgreSQL con autenticación por tokens.
`Python` `Django REST Framework` `PostgreSQL`

### [Task Manager API](https://github.com/RainbowDash23/task-manager-api)
API REST de gestión de tareas y usuarios con **Node.js y Express**, autenticación JWT, validaciones y persistencia en PostgreSQL.
`Node.js` `Express` `PostgreSQL` `JWT`

### [Vet App](https://github.com/RainbowDash23/vet-app)
Plataforma de gestión multi-clínica para administrar pacientes, dueños, citas y expedientes veterinarios con acceso asistencial mediante llaveros NFC.
`Full-Stack` `NFC` `Multi-clínica`

### [Little Lemon — Restaurant API](https://github.com/RainbowDash23/capstone-project)
API REST construida con **Django REST Framework** para gestión de menú y reservas de un restaurante (proyecto capstone del Meta Back-End Developer Certificate).
`Python` `Django` `DRF` `SQLite`

### [SISSU — Módulo de Evaluación Nutricional (IMC)](https://github.com/RainbowDash23/Proyecto-IMC)
Aplicación web con **Flask** que calcula el IMC, clasifica resultados según la OMS y genera recomendaciones con historial visual.
`Python` `Flask` `PostgreSQL` `Chart.js`

### [Genshin Quest Guide](https://github.com/RainbowDash23/genshin-impact-guide)
Guía interactiva de misiones de mundo organizada por regiones con búsqueda, filtros y progreso persistente en `localStorage`.
`React` `TypeScript` `Tailwind CSS` `Vite`

---

## Tecnologías y herramientas

**Seguridad y Operaciones (SOC)**
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-C62828?style=flat&logo=shieldsdotio&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Wireshark & Redes LAN](https://img.shields.io/badge/Network_Security-1679A7?style=flat&logo=wireshark&logoColor=white)
![JWT & RBAC](https://img.shields.io/badge/JWT_%26_RBAC-111827?style=flat&logo=jsonwebtokens&logoColor=white)

**Back-end y Bases de datos**
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=flat&logo=python&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat&logo=fastify&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)

**Front-end**
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)

**Contenedores, Testing, CI e IA**
![Docker](https://img.shields.io/badge/Docker_%2F_Kiri-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![MCP](https://img.shields.io/badge/MCP_Server-1F2937?style=flat&logo=modelcontextprotocol&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

## Certificaciones y formación

- **Cisco CyberOps Associate** — Cisco Networking Academy (vía UNAD)
- **CCNA: Introduction to Networks** — Cisco Networking Academy (vía UNAD)
- **Meta Back-End Developer Professional Certificate** — Meta (vía Coursera)
- **Curso de Desarrollo con IA: El Nuevo Programador** — BIG School
- **Ingeniería Electrónica** — Universidad Nacional Abierta y a Distancia (UNAD), en curso

---

<picture data-importer="pacman">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rainbowdash23/rainbowdash23/pacman-output/galaga-contribution-graph-dark.svg?game=galaga">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rainbowdash23/rainbowdash23/pacman-output/galaga-contribution-graph.svg?game=galaga">
  <img alt="pacman contribution graph" src="https://raw.githubusercontent.com/rainbowdash23/rainbowdash23/pacman-output/galaga-contribution-graph.svg?game=galaga">
</picture>

---

## Contacto

Puedes explorar mis proyectos o abrir una conversación directamente desde mi perfil en [github.com/RainbowDash23](https://github.com/RainbowDash23).