# 🧭 Project Setup & Roadmap

Este documento describe **el orden exacto y profesional** para crear, configurar y llevar a producción este proyecto full stack.

👉 **Objetivo:** que cualquier desarrollador (incluyéndote a ti en el futuro) pueda entender:

* qué ya está hecho
* qué falta por hacer
* en qué orden hacerlo
* para qué sirve cada tecnología

---

## 📌 Estado actual del proyecto

### ✅ PASOS COMPLETADOS

#### 1. Definición del stack tecnológico

Se seleccionaron tecnologías **modernas, estables y compatibles (2025–2026)** para:

* Web
* Mobile
* Backend
* Infraestructura

📍 Ver: `README.md` (Tecnologías)

---

#### 2. Creación de arquitectura base (Monorepo)

Se creó una estructura **profesional y escalable**, pensada para **reutilizar código entre web y mobile**.

```txt
apps/        → Aplicaciones finales (web, mobile, backend)
packages/    → Código compartido (UI, lógica, tipos)
docker/      → Infraestructura y servicios
```

📌 Esto permite:

* evitar duplicación de código
* escalar el proyecto sin refactor
* trabajar como equipo profesional

---

## 🗂️ Estructura del proyecto

```txt
my-project-full-stack/
├── apps/
│   ├── web/          # Next.js (Web)
│   ├── mobile/       # Expo / React Native
│   └── backend/      # Django API
│
├── packages/
│   ├── ui/           # Componentes compartidos (Tamagui)
│   ├── core/         # Hooks, lógica, servicios
│   ├── types/        # Tipos y DTOs compartidos
│   └── config/       # ESLint, Prettier, TS base
│
├── docker/
│   ├── backend/
│   ├── nginx/
│   ├── postgres/
│   └── redis/
│
├── docs/
├── .github/workflows/
├── docker-compose.yml
├── package.json
├── tsconfig.base.json
└── README.md
```

---

## 🚧 ROADMAP — Pasos pendientes (orden exacto recomendado)

> ⚠️ **IMPORTANTE:** no cambiar el orden. Cada paso prepara el siguiente.

---

## 🟢 PASO 3 — Inicializar el Monorepo (Node)

### 🎯 Objetivo

Configurar el proyecto raíz para manejar **múltiples apps y paquetes compartidos**.

### Tecnologías

* **Node.js** → runtime
* **npm / pnpm** → workspaces
* **TypeScript** → tipado global

### Qué se hará

* Configurar `package.json` raíz
* Activar workspaces
* Definir scripts globales

---

## 🟢 PASO 4 — Configuración compartida

### 🎯 Objetivo

Unificar reglas y estándares en todo el proyecto.

### Tecnologías

* **TypeScript (tsconfig.base)** → tipos compartidos
* **ESLint** → calidad de código
* **Prettier** → formato consistente

### Qué se hará

* Crear configuración base
* Extenderla en web, mobile y packages

---

## 🟢 PASO 5 — UI compartida (Tamagui)

### 🎯 Objetivo

Crear una **librería de componentes reutilizable**.

### Tecnologías

* **Tamagui** → UI unificada
* **Radix UI** → accesibilidad web

### Qué se hará

* Configurar Tamagui
* Crear componentes base (Button, Input, Layout)

---

## 🟢 PASO 6 — Frontend Web (Next.js)

### 🎯 Objetivo

Crear la aplicación web moderna y optimizada.

### Tecnologías

* **Next.js 15** → SSR / App Router
* **Auth.js** → autenticación
* **Framer Motion** → animaciones

### Qué se hará

* Inicializar Next.js
* Integrar UI compartida
* Configurar routing y layouts

---

## 🟢 PASO 7 — App Móvil (Expo / React Native)

### 🎯 Objetivo

Crear la app móvil usando **el mismo código compartido**.

### Tecnologías

* **Expo SDK** → tooling móvil
* **React Navigation** → navegación
* **Reanimated** → animaciones

### Qué se hará

* Inicializar Expo
* Consumir UI y lógica compartida
* Configurar navegación

---

## 🟢 PASO 8 — Backend (Django API)

### 🎯 Objetivo

Crear una API segura, escalable y asincrónica.

### Tecnologías

* **Django + DRF** → REST API
* **Channels** → WebSockets
* **JWT / OAuth2** → autenticación

### Qué se hará

* Crear proyecto Django
* Configurar DRF
* Crear auth y endpoints base

---

## 🟢 PASO 9 — Base de datos y cache

### Tecnologías

* **PostgreSQL** → datos
* **Redis** → cache / broker

### Qué se hará

* Modelos
* Migraciones
* Conexión a Redis

---

## 🟢 PASO 10 — Tareas en segundo plano

### Tecnologías

* **Celery** → background jobs

### Qué se hará

* Configurar workers
* Jobs asincrónicos

---

## 🟢 PASO 11 — Dockerización

### 🎯 Objetivo

Entorno reproducible y profesional.

### Tecnologías

* **Docker**
* **Docker Compose**
* **Nginx**

### Qué se hará

* Dockerfiles
* Orquestación
* Reverse proxy

---

## 🟢 PASO 12 — Seguridad

### Tecnologías

* **CORS / CSRF**
* **django-axes**
* **django-csp**

---

## 🟢 PASO 13 — Testing

### Tecnologías

* **Jest / RTL / Playwright**
* **Pytest**

---

## 🟢 PASO 14 — Observabilidad

### Tecnologías

* **Sentry**
* *(Opcional)* Prometheus + Grafana

---

## 🟢 PASO 15 — CI/CD

### Tecnologías

* **GitHub Actions**

### Qué se hará

* Lint
* Tests
* Build
* Deploy

---

## 🎓 Filosofía del proyecto

* Paso a paso
* Sin copiar y pegar a ciegas
* Entendiendo cada decisión
* Nivel profesional real

---

📌 **Este README define el camino del proyecto.**

Si alguien sigue estos pasos en orden, el resultado es una aplicación:

* escalable
* mantenible
* moderna
* lista para producción

👉 **Siguiente paso recomendado:** PASO 3 — Inicializar el monorepo (workspaces).
