# CLAUDE.md — HealthAI Platform

Archivo de contexto para Claude Code. Lee esto antes de cualquier tarea.

---

## Qué es este proyecto

**HealthAI Platform** es una plataforma web de salud integral que permite a los usuarios:
- Subir exámenes médicos (PDF/imagen) para extracción automática de valores clínicos
- Registrar sensaciones corporales (síntomas, energía, estado de ánimo)
- Importar métricas de dispositivos wearables (Garmin, Polar) vía CSV/JSON
- Recibir recomendaciones personalizadas generadas por un sistema multi-agente con IA

Es un proyecto de grado universitario. El diferenciador académico es la **arquitectura multi-agente**.

**Datos académicos:**
- Universidad: CUN — Corporación Unificada Nacional de Educación Superior
- Programa: Ingeniería de Sistemas
- Curso: 52233 — Trabajo de Grado 3: Modelos de Innovación en Ingeniería de Sistemas
- Docente: Hugo Herley Malaver Guzmán
- Estudiante: Carlos Mario Rodriguez Giraldo

---

## Stack tecnológico

| Capa | Tecnología |
|------|-----------|
| Backend / API | Go + Gin Framework |
| Frontend | Templ + HTMX (Go nativo) |
| Base de datos | MySQL + GORM |
| Motor IA | Claude API (claude-sonnet-4-20250514) |
| OCR | Tesseract o API externa |
| Autenticación | JWT (golang-jwt/jwt) |
| Contenedores | Docker + docker-compose |
| Despliegue | Por definir (VPS / Railway / Render) |

---

## Módulo Go

```
github.com/tuusuario/healthai
```

---

## Estructura de carpetas

```
healthai/
├── cmd/
│   └── server/
│       └── main.go              # Entry point
├── internal/
│   ├── auth/                    # JWT, middleware de autenticación
│   ├── handlers/                # HTTP handlers (Gin)
│   ├── models/                  # Structs de dominio + GORM models
│   ├── repository/              # Acceso a MySQL (queries)
│   ├── services/                # Lógica de negocio
│   └── agents/                  # Motor multi-agente
│       ├── orchestrator.go      # Orquestador central
│       ├── medical.go           # Agente Médico
│       ├── physical.go          # Agente de Rendimiento Físico
│       └── psychological.go     # Agente Psicológico
├── web/
│   ├── templates/               # Archivos Templ (.templ)
│   └── static/                  # CSS, JS, assets
├── migrations/                  # Scripts SQL de migración
├── docker-compose.yml
├── Dockerfile
├── .env.example
└── CLAUDE.md
```

---

## Arquitectura multi-agente (core del proyecto)

El sistema tiene 3 agentes especializados coordinados por un Orquestador:

### Agente Médico (`internal/agents/medical.go`)
- **Entradas:** PDF de exámenes, valores de laboratorio extraídos por OCR, historial clínico
- **Proceso:** Extrae valores (glucosa, colesterol, hemoglobina, etc.), compara con rangos normales, detecta anomalías
- **Salidas:** Alertas de valores anormales, tendencias clínicas, contexto médico estructurado

### Agente de Rendimiento Físico (`internal/agents/physical.go`)
- **Entradas:** HRV, VO2max, datos de sueño, carga de entrenamiento (Garmin/Polar)
- **Proceso:** Analiza tendencias de rendimiento, estado de recuperación, carga acumulada
- **Salidas:** Recomendaciones de entrenamiento, zonas de intensidad, tiempo de recuperación óptimo

### Agente Psicológico (`internal/agents/psychological.go`)
- **Entradas:** Registro diario de sensaciones (energía 1-10, ánimo 1-10, síntomas libres)
- **Proceso:** Detecta patrones de estrés, fatiga crónica, correlaciones con métricas físicas
- **Salidas:** Alertas de burnout, patrones identificados, estrategias de bienestar

### Orquestador Central (`internal/agents/orchestrator.go`)
- Recibe outputs de los 3 agentes
- Llama a Claude API con contexto consolidado
- Genera resumen holístico de salud con recomendaciones priorizadas
- Guarda resultado en tabla `recommendations` de MySQL

---

## Esquema de base de datos (MySQL)

```sql
-- Usuarios
users (id, email, password_hash, name, birth_date, created_at)

-- Perfil de salud base
health_profiles (id, user_id, height_cm, weight_kg, conditions, medications, updated_at)

-- Exámenes médicos subidos
medical_exams (id, user_id, file_path, file_type, exam_date, extracted_values JSON, processed_at)

-- Métricas de dispositivos wearables
device_metrics (id, user_id, source, metric_date, hrv_ms, vo2max, sleep_hours,
                sleep_quality, resting_hr, training_load, raw_data JSON)

-- Registro de sensaciones corporales
body_sensations (id, user_id, recorded_at, energy_level TINYINT, mood_level TINYINT,
                symptoms TEXT, notes TEXT)

-- Recomendaciones generadas por agentes
recommendations (id, user_id, generated_at, medical_analysis JSON,
                physical_analysis JSON, psychological_analysis JSON,
                holistic_summary TEXT, priority_actions JSON)
```

---

## Variables de entorno

```env
# API
PORT=8080
ENV=development

# Base de datos
DB_HOST=localhost
DB_PORT=3306
DB_USER=healthai
DB_PASSWORD=secret
DB_NAME=healthai_db
DB_DSN="${DB_USER}:${DB_PASSWORD}@tcp(${DB_HOST}:${DB_PORT})/${DB_NAME}?parseTime=true"

# Anthropic
ANTHROPIC_API_KEY=sk-ant-...
ANTHROPIC_MODEL=claude-sonnet-4-20250514

# JWT
JWT_SECRET=supersecretkey
JWT_EXPIRY_HOURS=24

# Almacenamiento de archivos
UPLOAD_DIR=./uploads
MAX_FILE_SIZE_MB=10
```

---

## Comandos de desarrollo

```bash
# Instalar dependencias
go mod tidy

# Correr servidor en desarrollo
go run cmd/server/main.go

# Generar templates Templ
templ generate

# Correr con hot reload (usando air)
air

# Levantar MySQL con Docker
docker-compose up -d db

# Levantar todo el stack
docker-compose up -d

# Correr migraciones
go run cmd/migrate/main.go

# Tests
go test ./...

# Build para producción
go build -o bin/healthai cmd/server/main.go
```

---

## Convenciones de código Go

- Errores siempre manejados explícitamente, nunca ignorar con `_`
- Handlers en `internal/handlers/`, un archivo por dominio (auth, users, metrics, agents)
- Lógica de negocio en `internal/services/`, nunca en handlers
- Queries en `internal/repository/`, nunca SQL directo en services
- Structs con tags GORM y JSON en `internal/models/`
- Context (`ctx context.Context`) siempre como primer parámetro en services y repos
- Logging con `log/slog` (stdlib Go 1.21+)
- Variables de entorno cargadas con `godotenv` en main.go únicamente

---

## Fases de desarrollo

| Fase | Título | Duración | Estado |
|------|--------|----------|--------|
| 01 | Fundamentos (auth, BD, API base) | 4 sem | ⬜ Pendiente |
| 02 | Ingesta de datos (archivos, métricas, sensaciones) | 5 sem | ⬜ Pendiente |
| 03 | Motor de agentes IA | 6 sem | ⬜ Pendiente |
| 04 | Dashboard & UX (Templ + HTMX) | 4 sem | ⬜ Pendiente |
| 05 | Despliegue & validación | 3 sem | ⬜ Pendiente |

**Fase actual:** 01 — Fundamentos

---

## Estrategia Git Flow

### Ramas permanentes
| Rama | Propósito |
|------|-----------|
| `main` | Código en producción, solo recibe merges desde `release/*` y `hotfix/*` |
| `develop` | Integración continua, base de todas las features |

### Ramas temporales
| Tipo | Nomenclatura | Se crea desde | Se mergea a |
|------|-------------|---------------|-------------|
| Feature | `feature/<short-name>` | `develop` | `develop` |
| Release | `release/<version>` | `develop` | `main` + `develop` |
| Hotfix | `hotfix/<description>` | `main` | `main` + `develop` |

### Reglas obligatorias
- **Nunca** hacer commits directos a `main` o `develop`
- Toda nueva funcionalidad arranca con: `git checkout -b feature/<name> develop`
- Al terminar una feature: merge a `develop` con `--no-ff` (preserva historial)
- Versiones siguen semver: `v1.0.0`, `v1.1.0`, `v1.0.1`
- Las ramas `feature/*` se eliminan después del merge

### Convención de commits (Conventional Commits)
```
<tipo>(<scope>): <descripción corta>

tipos: feat | fix | docs | refactor | test | chore | ci
```
Ejemplos:
```
feat(auth): add JWT login endpoint
fix(db): handle nil pointer in user query
refactor(agents): extract prompt builder to helper
```

### Flujo típico de una tarea
```bash
# 1. Partir siempre desde develop actualizado
git checkout develop && git pull

# 2. Crear rama de feature
git checkout -b feature/task-name

# 3. Trabajar y commitear
git commit -m "feat(scope): description"

# 4. Mergear de vuelta a develop
git checkout develop
git merge --no-ff feature/task-name -m "Merge feature/task-name"
git push origin develop

# 5. Eliminar rama local
git branch -d feature/task-name
```

---

## Cómo trabajar con este proyecto en Claude Code

Al iniciar una sesión, indica siempre:
- En qué fase estás
- Qué tarea específica vas a implementar
- Si hay algo bloqueante o una decisión de diseño pendiente

Ejemplo: *"Estamos en Fase 01. Implementa el sistema de autenticación JWT con registro y login."*

---

## Memoria del proyecto (contexto persistente)

### Entregables académicos

| Entregable | Estado | Fecha límite | Notas |
|------------|--------|--------------|-------|
| ACA 1 — Anteproyecto | ✅ Entregado | 2026-05-08 | Entregado extemporáneamente el 2026-05-10. PDF en `docus/aca1_healthai.pdf`, Google Doc en Drive. |
| Parcial 1 | ⬜ Pendiente | 2026-05-10 20:00 | Habilitado desde 2026-05-08 |
| ACA 2 | ⬜ Pendiente | 2026-06-05 | Abre 2026-05-18 |
| Parcial 2 | ⬜ Pendiente | 2026-06-07 | Abre 2026-06-05 |
| ACA 3 | ⬜ Pendiente | Por definir | |
| Parcial 3 | ⬜ Pendiente | Por definir | |

### Flujo de entregables académicos

1. Redactar el contenido según el plan en `plans/`
2. Crear el documento directamente en **Google Docs** vía MCP Google Drive

No se generan PDFs ni HTMLs locales para entregables académicos.

### Reglas aprendidas (no repetir errores)

- **Nombre de universidad:** siempre **CUN — Corporación Unificada Nacional de Educación Superior**. Nunca asumir otro nombre.
- **Correo del docente:** hugo_malaver@cun.edu.co
- **Planes de entregables:** guardar en `plans/` con nombre descriptivo y revisar al iniciar cada sesión relacionada.
