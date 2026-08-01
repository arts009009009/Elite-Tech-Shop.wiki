# 🏗️ Architecture

Elite Tech Shop is a full‑stack project designed with modular chaos and enterprise discipline.  
This section explains the system’s layers and how they interact.

---

## 🔮 Frontend
- **Framework**: [Next.js](ca://s?q=Next.js_framework) + [React](ca://s?q=React_JS) + [TypeScript](ca://s?q=TypeScript_language)
- **Build Tool**: [Vite](ca://s?q=Vite_build_tool) for fast dev cycles
- **UI**: TSX components styled with CSS/HTML
- **Routing**: Next.js App Router
- **Auth Flow**: Hardened login/session management

---

## ⚙️ Backend
- **Runtime**: [Java Spring Boot](ca://s?q=Spring_Boot_framework) (migrated from Rust Axum in v4.5)
- **API Layer**: REST endpoints exposed via `/api`
- **Build Tools**: Maven/Gradle workflows
- **Security**: Dependency checks + hardened authentication
- **Future Integration**: Angular‑style discipline planned for hybrid frontend

---

## 📦 Package Management
- **Frontend**: [pnpm](ca://s?q=pnpm_package_manager) for dependency control
- **Backend**: Maven/Gradle for Java modules

---

## 🗂️ Repo Structure
Elite-Tech-Shop/
├── frontend/        # Next.js + React + Vite
├── backend/         # Java Spring Boot services
├── docs/            # Wiki + SECURITY.md + CONTRIBUTING.md
└── scripts/         # Build + deployment helpers


---

## 🔢 Versioning Rules
- **Major** → can be double‑digit in future
- **Minor/Patch** → single digit (0–9)
- **Build Counter** → raw tally of fixes/commits
- Example: `4.5.0-build.330`

---

## 🌐 Deployment
- **Frontend**: Node.js runtime (Vercel/Netlify compatible)
- **Backend**: JVM runtime (Docker or system‑wide Temurin JDK 25)
- **Environment**: Pre‑release builds for testing, release builds safe for production
