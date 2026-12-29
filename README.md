# 💸 Cuéntalo — Gestor Financiero Personal Multimoneda (Offline-First)

**Cuéntalo** es una aplicación web y móvil de código abierto diseñada para llevar el control real de tus finanzas personales en entornos multimoneda (**VES, USD, USDT**), con soporte nativo para múltiples tasas de cambio (BCV, Paralelo, Binance P2P) y sincronización *offline-first* entre tu teléfono y tu computadora a costo cero (\$0/mes).


---

## 🏗️ Arquitectura del Sistema

El sistema utiliza una arquitectura desacoplada en **Monorepo**, optimizada para ofrecer latencia cero en el registro de movimientos (incluso sin conexión a internet) y un consumo mínimo de memoria en el servidor.

```mermaid
flowchart TD
    subgraph Clientes ["📱💻 Clientes Multiplataforma (React + Vite)"]
        Web["🌐 Web App (PC / Navegador)"]
        Android["📱 App Android (CapacitorJS)"]
        Dexie[("🗄️ IndexedDB Local\n(Dexie.js + UUID v4)")]
        
        Web <--> Dexie
        Android <--> Dexie
    end

    subgraph Cloud ["☁️ Infraestructura Cloud ($0/mes)"]
        Static["⚡ Hosting Estático\n(Vercel / Cloudflare Pages)"]
        Render["🐳 Backend API en Go\n(Render Free Tier - Docker < 20MB)"]
        Supabase[("🐘 PostgreSQL\n(Supabase - Transaction Pooler :6543)")]
    end

    Static -. "Sirve SPA" .-> Web
    Dexie <-- "POST /api/v1/sync\n(Delta Sync + Last-Write-Wins)" --> Render
    Render <-- "pgx/v5 (Pool de Conexiones)" --> Supabase
```

### Decisiones Técnicas Clave
1. **Local-First con IndexedDB (`Dexie.js`):** Toda operación de lectura/escritura ocurre primero en el almacenamiento local del dispositivo. Esto garantiza respuesta instantánea y enmascara el *Cold Start* (~40s) de los contenedores gratuitos en Render.
2. **Sincronización Incremental (Delta Sync):** Los clientes generan identificadores `UUID v4` localmente para evitar colisiones de llaves primarias. El motor de sincronización envía únicamente registros pendientes (`push`) y solicita modificaciones posteriores a `last_pulled_at` (`pull`), resolviendo conflictos mediante marcas de tiempo (`updated_at`) y borrado lógico (`deleted_at`).
3. **Precisión Matemática Financiera:** Cero uso de punto flotante (`float`). Todos los montos y tasas históricas se procesan con `shopspring/decimal` en Go y se almacenan como `NUMERIC(18,4)` / `NUMERIC(18,6)` en PostgreSQL.
4. **Optimización de Recursos en Render:** El backend en Go compila a un binario estático dentro de una imagen Docker *multi-stage* (`< 20 MB`), consumiendo ~20 MB de RAM y conectándose a Supabase mediante el *Transaction Pooler* (puerto `6543`) para evitar saturación de conexiones.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología | Propósito |
| :--- | :--- | :--- |
| **Frontend & Móvil** | React 18, JavaScript, Vite, Tailwind CSS | Interfaz única adaptable (SPA para PC y base para móvil). |
| **Persistencia Local** | Dexie.js (IndexedDB), UUID v4 | Almacenamiento *offline-first* y cola de sincronización en cliente. |
| **Empaquetado Móvil** | CapacitorJS | Compilación de la aplicación web a APK nativo para Android. |
| **Backend API** | Go (Golang), Chi/Fiber, `pgx/v5`, `shopspring/decimal` | API REST concurrente, validación JWT, cálculo multimoneda y motor de sync. |
| **Base de Datos** | PostgreSQL (Supabase) | Persistencia relacional maestra con soporte transaccional ACID. |
| **Infraestructura** | Docker (Multi-stage), Render, Cloudflare Pages / Vercel | Contenedorización ligera y despliegue continuo (CI/CD). |

---

## 📂 Estructura del Monorepo

```text
finanzas-app/
├── .gitignore                 # Reglas globales (.env, IDE, SO)
├── README.md                  # Documentación y arquitectura del proyecto
├── backend/                   # API REST y motor de sincronización en Go
│   ├── cmd/api/main.go        # Punto de entrada del servidor HTTP
│   ├── internal/
│   │   ├── database/          # Conexión pgx a Supabase y migraciones SQL
│   │   ├── handlers/          # Controladores HTTP (auth, sync, rates, health)
│   │   ├── middleware/        # Autenticación JWT y configuración CORS
│   │   ├── models/            # Structs de dominio y DTOs de sincronización
│   │   └── services/          # Lógica multimoneda y transacciones atómicas
│   ├── Dockerfile             # Build multi-stage optimizado
│   ├── go.mod
│   ├── .env.example
│   └── .gitignore
└── frontend/                  # Cliente único Web (PC) y Android (Capacitor)
    ├── src/
    │   ├── db/                # Esquema Dexie.js (IndexedDB) y repositorios locales
    │   ├── services/          # Motor de sincronización (syncEngine) y cliente HTTP
    │   ├── components/        # Componentes UI (Registro rápido, balances, tasas)
    │   └── pages/             # Vistas principales de la aplicación
    ├── android/               # Proyecto nativo generado por CapacitorJS
    ├── capacitor.config.json
    ├── package.json
    ├── .env.example
    └── .gitignore
```

---

## 🚀 Configuración y Ejecución Local

### Prerrequisitos
* **Go** 1.22+
* **Node.js** 20+ y npm
* **Docker** (opcional, para probar el contenedor de producción)
* Cuenta gratuita en **Supabase** (PostgreSQL)

### 1. Configurar Backend (`/backend`)
```bash
cd backend
cp .env.example .env
# Editar .env con tu DATABASE_URL (Transaction Pooler :6543 de Supabase) y JWT_SECRET

go mod download
go run cmd/api/main.go
```
El servidor estará disponible en `http://localhost:8080` (verificar estado en `GET /health`).

### 2. Configurar Frontend Web (`/frontend`)
```bash
cd frontend
cp .env.example .env
# Editar .env con VITE_API_URL=http://localhost:8080

npm install
npm run dev
```
La aplicación web estará disponible en `http://localhost:5173`.

### 3. Compilar APK para Android (CapacitorJS)
```bash
cd frontend
npm run build
npx cap sync android
npx cap open android
```

---

## 🔐 Variables de Entorno

### Backend (`backend/.env.example`)
```env
PORT=8080
DATABASE_URL=postgresql://postgres.[USER]:[PASSWORD]@aws-0-[REGION]about:sanitized
JWT_SECRET=tu_clave_secreta_super_segura
ALLOWED_ORIGINS=http://localhost:5173,capacitor://localhost,http://localhost
```

### Frontend (`frontend/.env.example`)
```env
VITE_API_URL=http://localhost:8080
```

---

## 📄 Licencia
Este proyecto está bajo la Licencia **MIT** — consulta el archivo `LICENSE` para más detalles.
