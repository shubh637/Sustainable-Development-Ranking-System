<div align="center">

# 🌍 SustainRank — ESG Intelligence Platform

**A full-stack sustainability ranking system for organisations, aligned to all 17 UN Sustainable Development Goals.**

[![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)](https://openjdk.org/projects/jdk/21/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3.5-brightgreen?logo=springboot)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-19-61dafb?logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646cff?logo=vite)](https://vite.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql)](https://www.postgresql.org/)

</div>

---

## Overview

SustainRank lets organisations measure, benchmark and improve their ESG (Environmental, Social, Governance) performance. It provides a unified multi-step assessment wizard, a live competitive leaderboard, and a radar-chart dashboard — all aligned to internationally recognised frameworks.

| Framework | Coverage |
|-----------|----------|
| GHG Protocol | Carbon emission calculations (Scope 1, 2, 3) |
| ISO 50001 | Energy management benchmarking |
| GRI 306 | Waste diversion & circular economy scoring |
| UN SDG 8 | Workforce development & social scoring |

---

## Screenshots

<div align="center">

**Home — Hero**
<img src="./app_images/home-hero.png" alt="SustainRank Home" width="800" />

**Home — Platform Overview**
<img src="./app_images/home-platform.png" alt="Platform Overview" width="800" />

**Full ESG Assessment Wizard**
<img src="./app_images/assessment-wizard.png" alt="Assessment Wizard" width="800" />

**Performance Dashboard — Normal User View**
<img src="./app_images/user_dashboard.png" alt="Performance Dashboard (User View)" width="800" />

**Performance Dashboard — Admin View**
<img src="./app_images/admin_dashboard.png" alt="Performance Dashboard (Admin View)" width="800" />

**17 UN SDG Goals Index**
<img src="./app_images/sdg-goals.png" alt="SDG Goals Index" width="800" />

**ESG Report Analysis — Completeness & Metrics**
<img src="./app_images/report-analysis.png" alt="ESG Report Analysis" width="800" />

**ESG Report Analysis — Benchmarking Chart**
<img src="./app_images/report-benchmarks.png" alt="Benchmarking Chart" width="800" />

**ESG Report Analysis — AI Insights**
<img src="./app_images/report-ai-insights.png" alt="AI Insights" width="800" />

</div>

---

## Features

- **Full ESG Assessment Wizard** — Unified 6-step flow (Organisation → Carbon → Energy → Waste → Social → Financial) replacing five separate calculators; jump between steps freely, visual completion indicators per step
- **ESG Report Analysis** — Upload any PDF annual/sustainability/BRSR report to automatically extract ESG metrics, benchmark against IT/Tech sector averages, score report completeness (X/15 standard indicators), and get AI-powered insights
- **ESG Dashboard** — Live peer rankings, radar chart, change-vs-last-run metrics
- **AI Recommendations** — Context-aware ESG improvement suggestions on every result page and the dashboard; provider-agnostic (OpenAI, Gemini, Anthropic, Ollama, OpenRouter)
- **Company Profile** — Edit company name, industry, employee count; change password
- **History** — Last 20 calculation runs per organisation
- **JWT Authentication** — Stateless, secure, no cookies required
- **17 SDG Goal Index** — Interactive cards linking to UN documentation

---

## Tech Stack

### Backend
| Layer | Technology |
|-------|-----------|
| Language | Java 21 |
| Framework | Spring Boot 3.3.5 |
| Security | Spring Security + JWT (jjwt 0.12.6, HS256) |
| Database | PostgreSQL 16 (Hibernate / JPA) |
| Build | Maven |

### Frontend
| Layer | Technology |
|-------|-----------|
| Framework | React 19 + Vite 8 |
| Routing | React Router v7 |
| HTTP | Axios (JWT Bearer interceptor) |
| Charts | Chart.js 4 + react-chartjs-2 |
| Icons | Bootstrap Icons 1.13 |
| Styling | BEM CSS classes in `main.css` |

---

## Project Structure

```
Sustainable-Development-Ranking-System/
├── backend/                          # Spring Boot REST API
│   ├── pom.xml
│   └── src/main/java/com/sustainability/
│       ├── ai/                       # AI recommendations (provider-agnostic)
│       ├── config/                   # SecurityConfig, JwtConfig
│       ├── controller/               # AuthController, CalculatorController, DashboardController, ProfileController, …
│       ├── dto/                      # Request/Response DTOs (with Bean Validation)
│       ├── entity/                   # AppUser, SustainabilityProfile, CalculationHistory
│       ├── exception/                # GlobalExceptionHandler
│       ├── repository/               # Spring Data JPA repositories
│       ├── security/                 # JwtUtil, JwtAuthFilter, UserDetailsServiceImpl
│       ├── service/                  # Business logic (carbon, energy, waste, eevta, score, dashboard, profile, …)
│       ├── report/                   # ReportController, ReportService, ReportAnalysisResult (PDF analysis)
│       └── util/                     # CalcUtils (emission factors, benchmarks), SdgConstants
│   └── src/main/resources/
│       ├── application.properties.example   # ← copy to application.properties
│       └── application.properties           # ← gitignored, your local config
│
├── frontend/                         # React SPA
│   ├── vite.config.js                # Vite dev proxy → localhost:8000
│   ├── .env.example                  # ← copy to .env
│   └── src/
│       ├── api/                      # axiosInstance, auth.js, calculators.js, dashboard.js, ai.js
│       ├── components/               # Header, Footer, AiRecommendations
│       ├── context/                  # AuthContext (JWT localStorage)
│       └── pages/                    # AssessmentWizard, AggResultPage, DashboardPage, ProfilePage, ReportAnalysisPage, …
│
├── .gitignore
├── SETUP.md
└── README.md
```

---

## Quick Start

**Fastest way — Docker:**

```bash
cp .env.example .env
# Edit .env with your DB password and JWT secret
docker compose up --build
```

Open `http://localhost:80` in your browser.

**Manual setup:** See [SETUP.md](./SETUP.md) for full step-by-step instructions covering PostgreSQL, backend, frontend, demo data, and production deployment.

---

## Author

**Shubham Sain**  
[![GitHub](https://img.shields.io/badge/GitHub-2025sl93031--ShubhamSain-black?logo=github)](https://github.com/2025sl93031-ShubhamSain)
