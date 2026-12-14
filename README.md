# ⚽ Quinieleros Premium — Plataforma Full-Stack de Análisis, Escrutinio y Reducción

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django%20REST-Framework-092E20?logo=django&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-Beat%20%26%20Worker-37814A?logo=celery&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7%20Cache%20%26%20Broker-DC382D?logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-SPA-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-Build-646CFF?logo=vite&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Studio%20Local-000000?logo=flask&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Vectorized-013243?logo=numpy&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Reverse%20Proxy-009639?logo=nginx&logoColor=white)

Plataforma web integral para la gestión, análisis estadístico, automatización de datos, comprobación masiva de apuestas y optimización de combinaciones de **La Quiniela** (`1X2` y `Pleno al 15`).

El sistema combina un **frontend interactivo en React + TypeScript + Vite (`quiniela-app`)**, un **backend en Django + Django REST Framework (`quiniela-backend`)** respaldado por **PostgreSQL, Redis y Celery** en contenedores **Docker**, junto con una herramienta complementaria de generación y reducción vectorizada de combinaciones (**Quiniela Studio Local**) desarrollada en **Flask y NumPy**.

> **Nota sobre el repositorio:** Este repositorio contiene la documentación de arquitectura, un fichero de prueba y una demostración visual de la interfaz. El código fuente y las configuraciones sensibles se mantienen privados.

### Recursos y Demo Rápida

- **Web en producción:** [https://quinielerospremium.es/](https://quinielerospremium.es/)
- **Archivo de prueba para el comprobador:** [`Simulación_116_combinaciones.txt`](./Simulación_116_combinaciones.txt)
- **Vista previa de la interfaz:**

![Demo de la interfaz de Quinieleros Premium](./Vídeo_prueba_interfaz.gif)

---

## 🏗️ Arquitectura del Sistema


```mermaid
flowchart LR
    classDef ext fill:#f8fafc,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    classDef ing fill:#eff6ff,stroke:#2563eb,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#f0fdf4,stroke:#16a34a,stroke-width:1.5px,color:#14532d
    classDef api fill:#fefce8,stroke:#ca8a04,stroke-width:1.5px,color:#713f12
    classDef front fill:#faf5ff,stroke:#9333ea,stroke-width:1.5px,color:#581c87
    classDef ops fill:#fff7ed,stroke:#ea580c,stroke-width:1.5px,color:#7c2d12

    subgraph EXT["1. Fuentes y Herramientas"]
        direction TB
        SRC["🌐 Datos Externos\nJornadas · Porcentajes 1X2\nMarcadores · Escrutinio"]:::ext
        STU["🧮 Quiniela Studio\nFlask + NumPy\nReducción y exportación .txt"]:::ext
    end

    subgraph AUTO["2. Ingesta Automatizada"]
        direction TB
        BEAT["⏱️ Celery Beat + Worker\nScraping · Tareas programadas\nBloqueo y reintentos"]:::ing
    end

    subgraph CORE["3. Datos y Caché"]
        direction TB
        DB[("🐘 PostgreSQL 16\nJornadas · Equipos · Goles\nEstadísticas · Premios")]:::data
        CACHE[("⚡ Redis 7\nCaché con TTL · Rate limit\nBroker asíncrono")]:::data
        SIG["🔄 Signals Post-Commit\nRefresca/invalida caché\ntras guardar cambios"]:::data
    end

    subgraph BACK["4. API REST y Analítica"]
        direction TB
        API["🔌 Django + DRF\nBoleto · Semáforo de dificultad\nComprobador .txt · Escrutinios"]:::api
        ADM["📊 Panel Staff\nPredicción y detector\nde partidos trampa"]:::api
    end

    subgraph UI["5. Experiencia Web (SPA)"]
        direction TB
        SPA["💻 React + TypeScript + Vite\nBoleto · Semáforo · Escrutinio\nAuditoría de ficheros .txt"]:::front
    end

    subgraph OPS["6. Despliegue en VPS"]
        direction TB
        DCK["🐳 Docker Compose + Nginx\nServicios aislados · SSL · Logs\nGoAccess + Watchtower"]:::ops
    end

    SRC -->|"Extracción periódica"| BEAT
    BEAT -->|"Persiste jornadas y datos"| DB
    DB -->|"Dispara tras commit"| SIG
    SIG -->|"Sincroniza / limpia"| CACHE
    DB <-->|"Lectura / escritura"| API
    CACHE <-->|"Caché y límites"| API
    DB --> ADM
    API <-->|"JSON y validación .txt"| SPA
    STU -.->|"Genera / audita .txt"| SPA
    DCK --- SPA
    DCK --- API
    DCK --- BEAT

```

El ecosistema está dividido en servicios desacoplados orquestados mediante `docker-compose.yml`:

* **Frontend Web (`quiniela-app` — React + Vite + Nginx):** Single Page Application servida en producción a través de Nginx (puertos `80`/`443`), con estado global de jornada (`JornadaProvider`), control de acceso por mayoría de edad (`AgeGate`), gestión granular de consentimiento de cookies y analítica (`Microsoft Clarity` / `cookieScripts.js`), además de registro de tráfico en `nginx_logs/` monitorizado con **GoAccess**.
* **Backend API & Admin (`quiniela-backend` — Django + DRF + Gunicorn):** Gestión de temporadas, jornadas, equipos, alias, partidos, estadísticas, goles y premios oficiales; exposición de endpoints públicos protegidos con *rate limiting* (`django-ratelimit`) y paneles de predicción para administradores.
* **Procesamiento Asíncrono (`Celery` + `Celery Beat`):** Tareas programadas para la extracción automática de jornadas futuras, actualización de botes y porcentajes apostados, captura de marcadores en juego/finalizados y descarga del escrutinio oficial.
* **Caché y Broker (`Redis 7`):** Almacenamiento en memoria con TTL adaptativo según el estado de cada jornada, invalidación automática post-commit mediante señales de Django (`signals.py`) y bloqueo distribuido de peticiones HTTP redundantes.
* **Base de Datos (`PostgreSQL 16`):** Persistencia relacional del histórico de temporadas, equipos y sus variantes (`EquipoAlias`), partidos, estadísticas acumuladas/promedios y escrutinios.
* **Mantenimiento y Monitorización:** Analítica de logs en tiempo real con **GoAccess** (`127.0.0.1:7890`) y supervisión automática de contenedores con **Watchtower**.
* **Quiniela Studio Local (`flask_quiniela.py` — Flask + NumPy):** Herramienta complementaria para la confección interactiva de boletos, asignación de pesos porcentuales y reducción de apuestas por probabilidad conjunta, distancia de Hamming o enfoque híbrido.

---

## 🚀 Funcionalidades Principales

### 1. Frontend Web (`quiniela-app`)
* **Contexto Global de Jornada (`JornadaContext.tsx`, `JornadaProvider.tsx`, `useJornadaInfo.tsx`):** Centraliza la información de la jornada activa (número, bote acumulado, fecha/hora de cierre y estado) para sincronizar toda la interfaz sin peticiones duplicadas.
* **Landing Page y Secciones Funcionales (`LandingPage.tsx`):**
  * **Boleto Interactivo y Escrutinio (`BoletoQuiniela.tsx`, `EscrutinioPanel.tsx`):** Visualización de los 14 partidos + Pleno al 15, porcentajes jugados en `1X2` y goles, forma reciente (`G/E/P`), cronología de goles, estadísticas por equipo y reparto oficial de premios.
  * **Comprobador Pro (`ComprobadorPro.tsx`, `comprobador_service.ts`):** Subida de ficheros `.txt` con apuestas reducidas o condicionadas para auditar en tiempo real los aciertos confirmados, fallos, encuentros pendientes, máxima aspiración de premio y cruce con el escrutinio oficial.
  * **Semáforo de Jornada (`SemaforoJornada.tsx`, `semaforo_service.ts`):** Indicador visual del nivel de dificultad de la jornada (`🟢 FÁCIL`, `🟡 MEDIA`, `🔴 DIFÍCIL`) destacando los fijos más claros y los encuentros inciertos donde conviene cubrir con dobles o triples.
  * **Secciones Informativas y Legales:** Explicación del método (`MetodoSection.jsx`, `HowItWorks.jsx`), administración (`Administracion.jsx`), preguntas frecuentes (`FAQ.jsx`), verificación de mayoría de edad (`AgeGate.jsx`) y gestión completa de cookies con modal de política (`CookieBanner.jsx`, `PoliticaCookies.jsx`).

### 2. API Pública y Análisis de Jornada (`quiniela-backend`)
* **Boleto Completo (`/boleto/`):** Devuelve los 14 partidos + Pleno al 15 de la jornada actual o solicitada (`?jornada=N`), incluyendo porcentajes, forma reciente (últimos 5 encuentros), estadísticas acumuladas/promedios, evolución de goles y escrutinio si está disponible.
* **Semáforo de Jornada (`/semaforo/`):** Clasifica automáticamente la dificultad de la jornada (`🟢 FÁCIL`, `🟡 MEDIA`, `🔴 DIFÍCIL`) y sugiere signos (`FIJO`, `DOBLE`, `TRIPLE`) según la distribución de probabilidades.
* **Comprobador de Apuestas `.txt` (`/comprobador/`):** Valida ficheros de combinaciones en formato estándar de 16 caracteres (`[1X2]{14}[012M]{2}`, hasta 31.104 líneas / 2 MB), calculando aciertos confirmados, fallos, partidos pendientes, aspiración máxima y cruce con los premios oficiales.
* **Jornadas Disponibles e Info General (`/jornadas-disponibles/`, `/info-jornada/`, `/escrutinios-recientes/`):** Consulta rápida del bote actual, fecha de cierre e histórico de los últimos 5 escrutinios oficiales ordenados cronológicamente.

### 3. Automatización y Scraping (`Celery`)
* **`script_actualizar_quiniela` (`script_quiniela.py`):** Extrae próximas jornadas, calcula dinámicamente la temporada (cambio de ciclo a partir de agosto), sincroniza botes y crea los 15 encuentros mapeando nombres mediante `EquipoAlias`.
* **`actualizar_porcentajes_quinielista` (`actualizar_porcentajes.py`):** Descarga y actualiza los porcentajes apostados (`1X2` y goles del Pleno al 15) para jornadas activas.
* **`actualizar_resultados_jornada_actual` (`script_quiniela.py`):** Obtiene marcadores de partidos disputados una vez superado el margen de seguridad (180 minutos desde el inicio), aplicando un bloqueo en Redis de 1 petición/hora para evitar sobrecarga.
* **`obtener_escrutinio_oficial` (`escrutinio.py`):** Descarga las categorías de premios, acertantes e importes una vez finalizada y cerrada la jornada, guardándolos de forma atómica.
* **`datos_partido.py`:** Scraper auxiliar para estadísticas avanzadas de partido, temporada, promedios, goleadores y racha de últimos 5 resultados.

### 4. Informes Avanzados de Administración (`@staff_member_required`)
* **Reporte de Predicción (`reporte_prediccion.html`):** Ajusta los porcentajes base combinando forma reciente, diferencia de goles esperados (marcados vs. encajados) y tendencia al empate para proponer una columna base y nivel de confianza.
* **Reporte Detallado y Detector de Sorpresas (`reporte_detallado.html`):** Evalúa alertas tácticas y estadísticas (forma del visitante, capacidad ofensiva, *BTTS*, tendencia `+2.5` goles, porterías a cero, tiros a puerta) para etiquetar cada encuentro como `🟢 LÓGICO`, `🟡 CON MATICES` o `🔴 PARTIDO TRAMPA`.

### 5. Quiniela Studio Local (`flask_quiniela.py`)
Aplicación web complementaria en Flask + NumPy que permite:
* Configurar boletos interactivos con pesos porcentuales personalizados por signo.
* Generar combinaciones mediante cuatro modos:
  1. **Al Directo:** Todas las combinaciones posibles.
  2. **Máxima Probabilidad:** Top-$K$ columnas con mayor probabilidad conjunta calculada en espacio logarítmico.
  3. **Reducción por Diversidad (Hamming):** Maximiza la distancia mínima entre columnas respetando cuotas proporcionales a los pesos manuales.
  4. **Híbrido Probabilístico:** Combina puntuación de probabilidad conjunta, diversidad de Hamming y control de cuotas por signo.
* Exportar las apuestas a `.txt` o analizar un fichero `.txt` existente para auditar los porcentajes reales jugados en cada casilla.

---

## 📁 Estructura del Proyecto

```text
├── nginx_logs/
│   ├── access.log
│   └── error.log
├── quiniela-app/
│   ├── public/
│   │   ├── js/
│   │   │   └── clarity-loader.js
│   │   ├── android-chrome-192x192.png
│   │   ├── android-chrome-512x512.png
│   │   ├── apple-touch-icon.png
│   │   ├── banner_quinieleros_2.jpg
│   │   ├── banner_quinieleros_2.webp
│   │   ├── favicon.ico
│   │   ├── favicon-16x16.png
│   │   ├── favicon-32x32.png
│   │   ├── favicon-96x96.png
│   │   ├── robots.txt
│   │   ├── site.webmanifest
│   │   └── sitemap.xml
│   ├── src/
│   │   ├── assets/
│   │   │   └── react.svg
│   │   ├── components/
│   │   │   ├── AgeGate/
│   │   │   │   ├── AgeGate.jsx
│   │   │   │   └── AgeGate.module.css
│   │   │   ├── CookieBanner/
│   │   │   │   ├── CookieBanner.jsx
│   │   │   │   ├── CookieBanner.module.css
│   │   │   │   ├── cookieScripts.js
│   │   │   │   └── useCookieConsent.js
│   │   │   ├── layout/
│   │   │   │   ├── Footer.jsx
│   │   │   │   ├── Footer.module.css
│   │   │   │   ├── Header.jsx
│   │   │   │   └── Header.module.css
│   │   │   └── ui/
│   │   │       ├── Button.jsx
│   │   │       └── Button.module.css
│   │   ├── context/
│   │   │   ├── JornadaContext.tsx
│   │   │   └── JornadaProvider.tsx
│   │   ├── features/
│   │   │   └── quiniela/
│   │   │       ├── components/
│   │   │       │   ├── BoletoQuiniela.tsx
│   │   │       │   └── EscrutinioPanel.tsx
│   │   │       └── quiniela.module.css
│   │   ├── hooks/
│   │   │   └── useJornadaInfo.tsx
│   │   ├── pages/
│   │   │   ├── LandingPage/
│   │   │   │   ├── sections/
│   │   │   │   │   ├── Administracion.jsx
│   │   │   │   │   ├── ComprobadorPro.tsx
│   │   │   │   │   ├── CtaFinal.jsx
│   │   │   │   │   ├── FAQ.jsx
│   │   │   │   │   ├── Hero.jsx
│   │   │   │   │   ├── HowItWorks.jsx
│   │   │   │   │   ├── MetodoSection.jsx
│   │   │   │   │   ├── QuinielaSection.jsx
│   │   │   │   │   ├── SemaforoJornada.tsx
│   │   │   │   │   └── StatsBar.jsx
│   │   │   │   ├── LandingPage.module.css
│   │   │   │   └── LandingPage.tsx
│   │   │   ├── PoliticaCookies/
│   │   │   │   ├── PoliticaCookies.jsx
│   │   │   │   └── PoliticaCookies.module.css
│   │   │   └── QuinielaPage.jsx
│   │   ├── services/
│   │   │   ├── boleto_service.ts
│   │   │   ├── comprobador_service.ts
│   │   │   └── semaforo_service.ts
│   │   ├── App.css
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── .dockerignore
│   ├── .gitignore
│   ├── Dockerfile
│   ├── eslint.config.js
│   ├── index.html
│   ├── nginx.conf
│   ├── package.json
│   ├── package-lock.json
│   ├── tsconfig.json
│   ├── vite.config.js
│   └── vite-env.d.ts
├── quiniela-backend/
│   ├── app_quiniela/
│   │   ├── __init__.py
│   │   ├── api.py
│   │   ├── asgi.py
│   │   ├── celery.py
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── main/
│   │   ├── migrations/
│   │   │   ├── __init__.py
│   │   │   ├── 0001_initial.py
│   │   │   ├── 0002_partido_porc_1_partido_porc_15l_0_partido_porc_15l_1_and_more.py
│   │   │   ├── 0003_estadisticapartido_gol.py
│   │   │   ├── 0004_remove_gol_asistente_alter_estadisticapartido_tipo.py
│   │   │   ├── 0005_partido_reintentos_pos_partido_and_more.py
│   │   │   ├── 0006_partido_forma_local_partido_forma_visitante.py
│   │   │   ├── 0007_jornadaquiniela_escrutinio_completo_premioquiniela.py
│   │   │   ├── 0008_partido_goles_local_partido_goles_visitante.py
│   │   │   ├── 0009_partido_scraping_desactivado.py
│   │   │   ├── 0010_partido_pre_actualizado_en.py
│   │   │   └── 0011_alter_equipo_options_alter_equipoalias_options_and_more.py
│   │   ├── tasks/
│   │   │   ├── __init__.py
│   │   │   ├── actualizar_porcentajes.py
│   │   │   ├── datos_partido.py
│   │   │   ├── escrutinio.py
│   │   │   └── script_quiniela.py
│   │   ├── templates/
│   │   │   └── admin/
│   │   │       ├── reporte_detallado.html
│   │   │       └── reporte_prediccion.html
│   │   ├── __init__.py
│   │   ├── admin.py
│   │   ├── apps.py
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── signals.py
│   │   ├── tests.py
│   │   ├── urls.py
│   │   ├── utils.py
│   │   └── views.py
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── manage.py
│   └── requirements.txt
├── .env
├── backup.json
├── docker-compose.yml
└── README.md
```

## 🔌 Endpoints de la API

| Método | Ruta | Descripción | Rate Limit |
| :--- | :--- | :--- | :--- |
| `GET` | `/info-jornada/` | Número de jornada actual, bote acumulado y fecha de cierre. | `30/m` |
| `GET` | `/jornadas-disponibles/` | Lista de jornada actual y anterior con su estado de cierre y escrutinio. | `30/m` |
| `GET` | `/boleto/?jornada=<N>` | Boleto completo (14 partidos + Pleno), estadísticas, goles y premios. | `30/m` |
| `GET` | `/semaforo/` | Clasificación de dificultad de la jornada, favoritos y partidos inciertos. | `30/m` |
| `POST` | `/comprobador/` | Comprueba un fichero `.txt` (`multipart/form-data`, campo `archivo`) contra resultados reales. | `15/m` |
| `GET` | `/escrutinios-recientes/` | Últimos 5 escrutinios oficiales ordenados cronológicamente. | `30/m` |

---

## 🐳 Despliegue y Operaciones con Docker

En el entorno de producción (`~/QUINIELAS`), todo el stack corre mediante contenedores Docker definidos en `docker-compose.yml` y configurados mediante `.env`:

* **`quiniela_frontend`:** Nginx sirviendo el build de `quiniela-app` (puertos `80` y `443`).
* **`quiniela_backend`:** Django + Gunicorn (`quiniela-backend`, puerto interno `8000`).
* **`quiniela_celery` y `quiniela_celery_beat`:** Workers y planificador periódico de tareas Celery.
* **`quiniela_db`:** Base de datos relacional (`postgres:16-alpine`).
* **`quiniela_redis`:** Caché y broker de mensajes (`redis:7-alpine`).
* **`quiniela_stats`:** Analizador de tráfico web sobre `nginx_logs/` (`allinurl/goaccess`).
* **`quiniela_watchtower`:** Monitorización y actualización automática de contenedores (`containrrr/watchtower`).


## 💻 Ejecución en Desarrollo Local
### Frontend (`quiniela-app`)

```bash
cd quiniela-app
npm install
npm run dev
```

### Backend (`quiniela-backend`)

```bash
cd quiniela-backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

### Quiniela Studio Local (`flask_quiniela.py`)

```bash
cd script_quiniela_reducciones
pip install flask numpy
python flask_quiniela.py
```

La interfaz local estará disponible en `http://127.0.0.1:5000`.
