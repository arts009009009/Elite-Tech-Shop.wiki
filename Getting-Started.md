# 🚀 Getting Started

Welcome to **Elite Tech Shop** — a full‑stack chaos project powered by **Next.js frontend** and a **triple backend** (Java Spring Boot, Rust, Go), wrapped in a reproducible **Nix dev environment**.  
This guide shows how to set up your environment and run the project locally with **any package manager**.

---

## 📋 Prerequisites
- [Node.js 22+](ca://s?q=Node.js_installation)  
- Package manager of choice:  
  - [pnpm](ca://s?q=pnpm_package_manager)  
  - [npm](ca://s?q=npm_package_manager)  
  - [yarn](ca://s?q=yarn_package_manager)  
  - [bun](ca://s?q=bun_package_manager)  
  - [Deno](ca://s?q=Deno_runtime) (experimental)  
- [Java 21+ (Temurin LTS)](ca://s?q=Temurin_JDK)  
- [Rust + Cargo](ca://s?q=Rust_backend_web_development)  
- [Go](ca://s?q=Go_backend_microservices)  
- [Git](ca://s?q=Git_installation)  
- Optional: [Nix](ca://s?q=Nix_reproducible_builds) for reproducible dev shells across Linux/macOS/WSL2

---

## ⚙️ Setup
```bash
# Clone the repository
git clone https://github.com/arts009090909/Elite-Tech-Shop.git
cd Elite-Tech-Shop

# Install frontend dependencies (choose your package manager)
pnpm install   # or npm install / yarn install / bun install / deno task install

# Start frontend (Next.js)
pnpm dev       # or npm run dev / yarn dev / bun dev / deno task dev

# Start Java backend (Spring Boot)
pnpm backend:java

# Start Rust backend (Axum microservice)
pnpm backend:rust

# Start Go backend (microservice APIs)
pnpm backend:go
