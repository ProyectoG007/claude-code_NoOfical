# Analisis del Proyecto: Estacionamiento-

**Repositorio:** `ProyectoG007/Estacionamiento-`
**Lenguaje principal:** Python + JavaScript (React)
**Creado:** 2026-05-19 | **Ultima actualizacion:** 2026-05-26
**Tipo:** Repositorio privado | **Branch principal:** `main`

---

## Resumen Ejecutivo

Sistema integral de gestion de estacionamiento con reconocimiento automatico de placas vehiculares (ALPR), notificaciones por WhatsApp y panel administrativo web. Arquitectura de microservicios con 4 modulos principales desplegados via Docker Compose.

---

## Arquitectura del Sistema

```
Estacionamiento-/
|-- backend/              # API REST (FastAPI + PostgreSQL)
|   |-- main.py           # Punto de entrada de la API
|   |-- config.py         # Configuracion del entorno
|   |-- Dockerfile        # Imagen Python 3.11-slim
|   |-- requirements.txt  # Dependencias del backend
|   |-- test_main.py      # Tests con pytest
|   |-- db/
|   |   |-- session.py    # Conexion async a la BD
|   |   |-- vector_store.py  # ChromaDB para similitud de patentes
|   |-- models/
|   |   |-- __init__.py
|   |   |-- base.py
|   |   |-- vehiculo.py   # RegistroVehiculo (tabla: checkins)
|   |   |-- reserva.py    # Reserva (tabla: reservas)
|   |   |-- abono.py      # Abono (tabla: abonos)
|   |   |-- pago.py       # Pago (tabla: pagos)
|   |-- alembic/
|       |-- env.py        # Migraciones de BD
|-- frontend/             # SPA React + Vite
|   |-- index.html        # "Estacionamiento B'H"
|   |-- Dockerfile        # Node 18-alpine
|   |-- vite.config.js    # Puerto 5173
|   |-- src/
|       |-- App.jsx       # Componente principal
|       |-- main.jsx      # Entry point React
|       |-- style.css
|-- edge/                 # Servicio ALPR (reconocimiento de placas)
|   |-- alpr_service.py   # Captura RTSP + OCR de placas
|   |-- requirements.txt  # opencv-python, requests
|-- messaging/            # Notificaciones WhatsApp
|   |-- whatsapp.py       # Envio via WASenderAPI
|   |-- tunnel_whatsapp.py # Tunnel ngrok para webhooks
|-- docker-compose.yml    # Orquestacion de servicios
|-- .dockerignore
|-- README.md
```

---

## Modulos Detallados

### 1. Backend (FastAPI)

| Aspecto | Detalle |
|---------|---------|
| **Framework** | FastAPI 0.136.3 |
| **Servidor** | Uvicorn 0.48.0 |
| **ORM** | SQLAlchemy 2.0.50 (async) |
| **Base de datos** | PostgreSQL (asyncpg 0.31.0) / SQLite (aiosqlite para dev) |
| **Migraciones** | Alembic 1.18.4 |
| **Vector Store** | ChromaDB 1.5.9 |
| **Runtime** | Python 3.11-slim (Docker) |

**Modelos de datos:**

- **`RegistroVehiculo`** (`checkins`): Registros de entrada/salida de vehiculos. Incluye campos de tipo Boolean, DateTime, Float, ForeignKey, Integer, String.
- **`Reserva`** (`reservas`): Reservaciones de espacios. Campos: DateTime, Float, Integer, String.
- **`Abono`** (`abonos`): Suscripciones/abonos mensuales. Campos: DateTime, Float, Integer, String.
- **`Pago`** (`pagos`): Registro de pagos individuales. Campos: DateTime, Float, Integer, String.

**Caracteristica destacada:** Uso de **ChromaDB** como vector store para busqueda por similitud de patentes vehiculares (similitud por coseno). Esto permite encontrar coincidencias aproximadas de placas, util cuando el OCR del ALPR no es 100% preciso.

**Conexion a BD:**
- Produccion: `postgresql+asyncpg://postgres:postgres@localhost:5432/estacionamiento`
- Desarrollo/Tests: `sqlite:///./test_parking.db`
- Totalmente asincrono con `AsyncSession` y `async_sessionmaker`

### 2. Frontend (React + Vite)

| Aspecto | Detalle |
|---------|---------|
| **Framework** | React (JSX) |
| **Bundler** | Vite |
| **Puerto** | 5173 (dev) |
| **Runtime** | Node 18-alpine (Docker) |
| **Titulo** | "Estacionamiento B'H" |

Panel administrativo SPA para la gestion del estacionamiento. Incluye funcionalidades de carga de datos y visualizacion de mensajes/estados.

### 3. Edge - Servicio ALPR

| Aspecto | Detalle |
|---------|---------|
| **Vision** | OpenCV 4.13.0.92 |
| **Comunicacion** | requests 2.32.5 |
| **Entrada** | Stream RTSP (camara IP) |
| **Endpoint** | `POST /api/v1/vehiculos/check-in` |

Servicio de reconocimiento automatico de placas que:
1. Captura frames de una camara RTSP
2. Procesa las imagenes con OpenCV
3. Envia los check-ins automaticamente al backend

### 4. Messaging - WhatsApp

| Aspecto | Detalle |
|---------|---------|
| **API** | WASenderAPI (`api.wasenderapi.com`) |
| **Tunneling** | pyngrok (ngrok) |
| **Puerto por defecto** | 8000 |
| **Region** | US |

Funcionalidades:
- `enviar_ticket_whatsapp(telefono, texto_mensaje)`: Envia tickets virtuales y notificaciones por WhatsApp
- Tunnel ngrok para exponer el backend y recibir webhooks de WhatsApp

---

## Infraestructura y Despliegue

**Docker Compose** orquesta los servicios:
- `backend`: FastAPI sobre Python 3.11-slim (puerto 8000)
- `frontend`: React sobre Node 18-alpine (puerto 5173)
- Base de datos PostgreSQL (presumiblemente como servicio adicional)

---

## Flujo Principal del Sistema

```
Camara IP (RTSP)
      |
      v
[Edge: ALPR Service]  --captura frame + OCR-->  Patente detectada
      |
      v
[Backend: FastAPI]  --POST /api/v1/vehiculos/check-in-->  Registro en BD
      |
      |---> ChromaDB (busqueda por similitud de patente)
      |---> PostgreSQL (registro de check-in)
      |
      v
[Messaging: WhatsApp]  --WASenderAPI-->  Notificacion al usuario
      |
      v
[Frontend: React]  <--Panel admin-->  Gestion visual
```

---

## Stack Tecnologico Completo

| Capa | Tecnologia |
|------|-----------|
| Frontend | React, Vite, JSX |
| Backend | FastAPI, Uvicorn, Pydantic |
| ORM | SQLAlchemy 2.0 (async) |
| Base de datos | PostgreSQL (asyncpg) |
| Vector DB | ChromaDB |
| Migraciones | Alembic |
| Vision por computadora | OpenCV |
| Mensajeria | WASenderAPI (WhatsApp) |
| Tunneling | ngrok (pyngrok) |
| Contenedores | Docker, Docker Compose |
| Testing | pytest, FastAPI TestClient |

---

## Observaciones y Recomendaciones

### Fortalezas
1. **Arquitectura modular**: Separacion clara entre backend, frontend, edge y messaging
2. **Async-first**: Todo el backend es asincrono, lo que permite alta concurrencia
3. **ChromaDB para similitud**: Enfoque inteligente para manejar errores de OCR en placas
4. **Dockerizado**: Facilita el despliegue reproducible
5. **Tests existentes**: Hay una base de testing con pytest

### Areas de Mejora Potencial
1. **Seguridad**: La cadena de conexion PostgreSQL tiene credenciales hardcodeadas (`postgres:postgres`). Deberia usar variables de entorno exclusivamente.
2. **Autenticacion**: No se observa un sistema de autenticacion/autorizacion en la API (JWT, OAuth, etc.)
3. **CI/CD**: No se detectaron pipelines de integracion continua (GitHub Actions, etc.)
4. **Logging estructurado**: Considerar agregar logging centralizado
5. **Variables de entorno**: Crear un `.env.example` como referencia para el equipo
6. **Rate limiting**: Proteger los endpoints publicos de la API
7. **CORS**: Verificar la configuracion de CORS entre frontend (5173) y backend (8000)
8. **Monitoreo**: Agregar health checks y metricas (Prometheus, etc.)
