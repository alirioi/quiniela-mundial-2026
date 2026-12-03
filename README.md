# 🏆 Quiniela Mundial 2026 / World Cup 2026 Prediction Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Astro](https://img.shields.io/badge/Astro-6.x-blueviolet)](https://astro.build/)
[![React](https://img.shields.io/badge/React-19.x-blue)](https://reactjs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-Database-green)](https://supabase.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-38B2AC)](https://tailwindcss.com/)
[![Netlify](https://img.shields.io/badge/Netlify-SSR-00C7B7)](https://www.netlify.com/)

[🇪🇸 Leer en Español](#español) | [🇺🇸 Read in English](#english)

---

<a name="español"></a>
## 🇪🇸 Español

### 📝 Descripción
Plataforma full-stack de predicciones (Quiniela) para la Copa del Mundo FIFA 2026 (formato de 48 selecciones). Permite a los usuarios registrarse, pronosticar resultados de fase de grupos, eliminatorias y predicciones especiales, consultar estadísticas en tiempo real y competir en una tabla de posiciones global.

🌐 **Demo en vivo:** [quiniela.alirioi.dev](https://quiniela.alirioi.dev)

### ✨ Características Principales
- **Sistema de Predicciones:** Interfaz intuitiva para pronosticar marcadores de todos los partidos, historial con filtros por puntaje y widget de *Predicción de Oro*.
- **Fase de Eliminatorias Dinámica (48 Equipos):** Algoritmo que calcula clasificados (incluyendo mejores terceros) y emparejamientos desde dieciseisavos de final hasta la final según las reglas de la FIFA.
- **Sincronización Automática (CI/CD):** Scraper automatizado vía GitHub Actions (`sync-player-stats.yml`) que actualiza estadísticas de jugadores y resultados desde Wikipedia en fase de grupos y eliminatorias.
- **Tablero en Tiempo Real:** Visualización de resultados, tablas de grupos, estadísticas de equipos y ranking global.
- **Panel de Administración:** Gestión de usuarios, validación de pagos, actualización de resultados por fases y control del torneo.
- **Notificaciones Transaccionales:** Correos automáticos de bienvenida, confirmación de pago y recordatorios mediante Resend y React Email.
- **Seguridad y Rendimiento:** Autenticación con Supabase, políticas RLS (Row Level Security), middleware SSR en Astro y estrategias de caché para optimizar funciones serverless en Netlify.

### 🛠️ Tecnologías
- **Frontend & SSR:** Astro 6, React 19, Tailwind CSS.
- **Backend & Base de Datos:** Supabase (PostgreSQL, Auth, RLS, Edge Functions).
- **Correos:** Resend + React Email.
- **Automatización & Runtime:** Bun, GitHub Actions.
- **Despliegue:** Netlify (`@astrojs/netlify`).

### 📁 Estructura del Proyecto
```text
├── .github/workflows/   # Automatización CI/CD (sync de estadísticas y keep-alive)
├── scripts/             # Scraper de estadísticas y sincronización con Supabase
├── src/
│   ├── components/      # Componentes React y Astro (predicciones, admin, tablas)
│   ├── emails/          # Plantillas de correo con React Email
│   ├── hooks/           # Custom hooks de React
│   ├── lib/ & utils/    # Clientes Supabase, lógica de eliminatorias y helpers
│   ├── pages/           # Rutas SSR y endpoints API de Astro
│   └── middleware.ts    # Protección de rutas y gestión de sesión
└── supabase/            # Migraciones y configuración de base de datos
```

### 🚀 Instalación Local
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/alirioi/quiniela-2026.git
   cd quiniela-2026
   ```
2. Instalar dependencias con Bun:
   ```bash
   bun install
   ```
3. Configurar variables de entorno: copia `.env.example` a `.env` y completa tus credenciales de Supabase y Resend.
4. Iniciar el servidor de desarrollo:
   ```bash
   bun run dev
   ```

---

<a name="english"></a>
## 🇺🇸 English

### 📝 Description
Full-stack prediction platform (Quiniela) for the FIFA World Cup 2026 (48-team format). Users can register, predict group stage, knockout stage, and special outcomes, view live statistics, and compete on a global leaderboard.

🌐 **Live Demo:** [quiniela.alirioi.dev](https://quiniela.alirioi.dev)

### ✨ Key Features
- **Prediction System:** Intuitive UI to forecast match scores, prediction history with points filtering, and a *Gold Prediction* widget.
- **Dynamic Knockout Stage (48-Team Format):** Algorithm that resolves qualifiers (including best third-placed teams) and brackets from the Round of 32 to the Final following FIFA rules.
- **Automated Stats Sync (CI/CD):** Scheduled GitHub Actions scraper (`sync-player-stats.yml`) that syncs player stats and match data from Wikipedia across group and knockout stages.
- **Real-time Dashboard:** Live scores, group standings, team statistics, and global leaderboard.
- **Admin Panel:** User management, payment validation, phase-based match result updates, and tournament control.
- **Transactional Notifications:** Automated welcome, payment confirmation, and phase reminder emails powered by Resend and React Email.
- **Security & Performance:** Supabase Auth, PostgreSQL Row Level Security (RLS), Astro SSR middleware, and caching optimizations to minimize Netlify serverless function usage.

### 🛠️ Tech Stack
- **Frontend & SSR:** Astro 6, React 19, Tailwind CSS.
- **Backend & Database:** Supabase (PostgreSQL, Auth, RLS, Edge Functions).
- **Emails:** Resend + React Email.
- **Automation & Runtime:** Bun, GitHub Actions.
- **Deployment:** Netlify (`@astrojs/netlify`).

### 📁 Project Structure
```text
├── .github/workflows/   # CI/CD automation (stats sync & keep-alive)
├── scripts/             # Player stats scraper and Supabase sync script
├── src/
│   ├── components/      # React & Astro components (predictions, admin, standings)
│   ├── emails/          # React Email templates
│   ├── hooks/           # Custom React hooks
│   ├── lib/ & utils/    # Supabase clients, knockout bracket logic, and helpers
│   ├── pages/           # Astro SSR routes and API endpoints
│   └── middleware.ts    # Route protection and session handling
└── supabase/            # Database migrations and configuration
```

### 🚀 Local Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/alirioi/quiniela-2026.git
   cd quiniela-2026
   ```
2. Install dependencies with Bun:
   ```bash
   bun install
   ```
3. Configure environment variables: copy `.env.example` to `.env` and fill in your Supabase and Resend credentials.
4. Start the development server:
   ```bash
   bun run dev
   ```

---

## 📄 License / Licencia
Distributed under the MIT License. See `LICENSE` for more information.  
Distribuido bajo la Licencia MIT. Ver `LICENSE` para más información.

## 👨‍💻 Author / Autor
**Alirio Isea**
- Website: [alirioi.dev](https://alirioi.dev)
- GitHub: [@alirioi](https://github.com/alirioi)
