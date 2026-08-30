# 🏗️ Architecture

Elite Tech Shop is a **full‑stack chaos project** built with modular discipline and cross‑stack synergy.  
This section explains the system’s layers, tooling, and deployment flow.

---

## 🔮 Frontend
- **Framework**: [Next.js](ca://s?q=Next.js_framework) + [React](ca://s?q=React_JS) + [TypeScript](ca://s?q=TypeScript_language)
- **Build Tool**: [Vite](ca://s?q=Vite_build_tool) for fast dev cycles
- **UI Layer**: TSX components styled with CSS/HTML
- **Routing**: Next.js App Router
- **Auth Flow**: Hardened login/session management
- **Testing**: Playwright + Chromium system deps (via Nix)

---

## ⚙️ Backend
- **Runtime**: [Java Spring Boot](ca://s?q=Spring_Boot_framework) (migrated from Rust Axum in v4.5)
- **API Layer**: REST endpoints exposed via `/api`
- **Build Tools**: Maven/Gradle workflows
- **Security**: Dependency checks + hardened authentication
- **Future Integration**: Angular‑style discipline planned for hybrid frontend
- **Database (planned)**: MongoDB integration for persistence

---

## 📦 Package & Environment Management
- **Frontend**: [pnpm](ca://s?q=pnpm_package_manager) for dependency control
- **Backend**: Maven/Gradle for Java modules
- **Environment**: [Nix](ca://s?q=Nix_reproducible_builds) flake for reproducible dev shells across Linux/macOS/WSL2

---

## 🗂️ Repo Structure
