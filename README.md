# EV Fleet Intelligence Platform

An AI-assisted platform for intelligent EV fleet management, battery health monitoring, predictive maintenance, procurement recommendations, supply-chain analysis, and sustainability tracking.

**Tech Stack:** Next.js · React · Python · FastAPI · PostgreSQL · SQLAlchemy · Scikit-learn · OpenRouter · Docker

> **Project Scope:** A prototype using simulated and demonstration fleet/battery data. It is not a live vehicle-telematics system or a safety-certified battery management product.

## Key Features

- **Fleet Dashboard:** Monitor vehicle status, fleet performance, telemetry, and charging sessions.
- **Battery Intelligence:** Predict State of Health (SOH), Remaining Useful Life (RUL), and battery degradation.
- **Predictive Maintenance:** Identify potential maintenance risks and recommended actions.
- **EV Procurement:** Explore EV catalogues and generate procurement recommendations.
- **Supply Chain Intelligence:** Analyse suppliers, battery materials, and supply-chain risks.
- **Net-Zero Analytics:** Track emissions and evaluate sustainability scenarios.
- **AI Assistant:** Ask questions about fleet operations, battery health, maintenance, and other platform modules.
- **ML Performance:** View battery model evaluation metrics.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js, React, Tailwind CSS |
| Backend | Python, FastAPI, Pydantic |
| Database | PostgreSQL, SQLAlchemy, Alembic |
| Machine Learning | NumPy, Pandas, Scikit-learn, Joblib |
| AI Integration | OpenRouter API |
| DevOps | Docker, Docker Compose, GitHub Actions |
| Testing | Pytest |

## Architecture

```text
Browser
   |
Next.js / React Frontend
   |
   | REST API
   |
FastAPI Backend
   |
   |---- PostgreSQL Database
   |
   |---- Battery ML Service
   |
   |---- OpenRouter AI API
```

## Project Structure

```text
EV-Fleet-Intelligence-Platform/
├── app/                  # FastAPI backend
│   ├── api/
│   ├── db/
│   ├── models/
│   ├── schemas/
│   └── services/
├── battery_ml/           # Battery ML pipeline
│   ├── data/
│   ├── models/
│   ├── reports/
│   ├── clean.py
│   ├── features.py
│   └── train.py
├── frontend/              # Next.js application
│   ├── app/
│   ├── components/
│   ├── context/
│   └── lib/
├── tests/                 # Automated tests
├── alembic/               # Database migrations
├── .github/workflows/     # CI pipeline
├── docker-compose.yml
├── Dockerfile.backend
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites

- Python
- Node.js and npm
- Docker Desktop
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Priyanshiagarwal2006/EV-Fleet-Intelligence-Platform.git

cd EV-Fleet-Intelligence-Platform
```

### 2. Configure Environment

Create your environment file:

```powershell
Copy-Item .env.example .env
```

Configure database credentials and your OpenRouter API key in `.env`. Never commit real credentials or API keys.

### 3. Run with Docker

```bash
docker compose up -d --build
```

### 4. Access the Application

| Component | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8000 |
| API Documentation | http://localhost:8000/docs |
| Backend Health | http://localhost:8000/health |

## Machine Learning

The Battery ML component supports:

- Battery State of Health (SOH) prediction.
- Remaining Useful Life (RUL) estimation.
- Battery degradation analysis.
- Model evaluation and performance metrics.

The pipeline uses data preprocessing, feature engineering, model training, and inference with Scikit-learn.

## AI Assistant

The platform integrates OpenRouter to provide conversational insights using application data.

It supports queries related to fleet operations, battery health, maintenance, procurement, supply chain, and sustainability. A database-grounded fallback is available when the external AI provider is unavailable.

## API Modules

The FastAPI backend provides REST endpoints for:

- Dashboard and Fleet Management
- Battery Health and ML Predictions
- Predictive Maintenance
- EV Procurement
- Supply Chain Intelligence
- Net-Zero Scenarios
- AI Assistant

Interactive API documentation is available through Swagger UI at `/docs`.

## Testing & CI/CD

- Automated backend tests using Pytest.
- Frontend production build validation.
- Docker image build validation.
- GitHub Actions for continuous integration.

Run backend tests:

```bash
python -m pytest -q
```

## Limitations & Future Scope

**Current Limitations:**
- Uses simulated and demonstration data.
- No direct real-time vehicle telemetry integration.
- Requires further production-level security and model validation.

**Future Enhancements:**
- Real-time vehicle telemetry integration.
- Role-based access and audit logging.
- Model drift monitoring and retraining.
- Cloud deployment and expanded integration testing.

---

**EV Fleet Intelligence Platform**  
*Intelligent Fleet Management · Battery Intelligence · Predictive Maintenance · Sustainable Mobility*

**Live Demo:** https://ev-fleet-intelligence-platform.vercel.app/

**GitHub:** https://github.com/Priyanshiagarwal2006/EV-Fleet-Intelligence-Platform
