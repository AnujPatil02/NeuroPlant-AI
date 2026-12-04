<div align="center">

<img src="assets/logo.png" alt="NeuroPlant AI logo" width="120"/>

# NeuroPlant AI
### Industrial AI & Smart Factory Digital Twin Platform

*Machine Monitoring · OEE Analytics · Predictive Maintenance · 3D Digital Twin · Production Optimisation · Energy and Quality Intelligence · GenAI Assistant*

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![React](https://img.shields.io/badge/React-Three.js-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![InfluxDB](https://img.shields.io/badge/InfluxDB-22ADF6?logo=influxdb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-Gemini-1C3C3C)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

</div>

---

## Overview

NeuroPlant AI is a smart factory platform that monitors, predicts, optimises and explains the operations of a **simulated precision automotive drivetrain factory (NeuroPlant Pune)**. Machine telemetry arrives over **MQTT and OPC-UA**, is stored in time-series and relational databases, and feeds ten analytics layers covering OEE, predictive maintenance (Remaining Useful Life, RUL), digital twin simulation, production optimisation, energy, quality, sustainability and a natural-language GenAI assistant.

| At a glance | |
|---|---|
| Production lines | 3 (`LINE01`, `LINE02`, `LINE03`) |
| CNC machines | 12 (`CNC-01` to `CNC-12`, e.g. `CNC-07` = Gear Shaft) |
| Assembly | 1 robot (`ASM-01`) plus supporting zones |
| Digital twin assets | 19 (12 CNC + 7 support) |
| Analytics layers | 10 |
| Dashboard pages | 7 |
| Plant definition | `config/plant_topology.json` (machines, lines, sensors), mirrored in `src/config/` and `digital-twin/src/config/` |
| Data | NASA CMAPSS, CWRU, AI4I 2020, plus a synthetic sensor generator |
| Startup | One command: `python start_neuroplant.py` |

> **Data note:** all machine data comes from a synthetic sensor generator with fault injection. ML models are benchmarked on public datasets.

---

## Key Features

| Area | What it does |
|---|---|
| IIoT ingestion | OPC-UA server and MQTT publisher/subscriber stream multi-sensor data with fault injection into Redis and InfluxDB |
| Real-time monitoring | Live machine status, sensor trends and alarms in Streamlit; Grafana provisioning for InfluxDB |
| OEE analytics | Availability × Performance × Quality per line and shift, downtime classification, SKU-wise ideal cycle times |
| Predictive maintenance | RUL with XGBoost, LSTM and TFT; FFT bearing-fault detection; Isolation Forest vs Z-score; SHAP; work orders |
| Digital twin | Interactive 3D factory (React Three Fiber) with live state, machine inspector and failure/maintenance simulation |
| Production optimiser | Bottleneck detection, line balancing, shift scheduling via SciPy linear programming |
| Energy intelligence | Electricity, compressed air, water and steam monitoring; energy anomalies; carbon estimation |
| Quality intelligence | Quality KPIs, fault classification, SHAP contrastive explanations per fault |
| Sustainability | ESG report generation from energy and carbon data |
| GenAI assistant | LangChain + Gemini; offline summary fallback if Gemini is unavailable |
| Reporting | Shift, executive and ESG PDF reports (fpdf2) |
| MLOps and ops | MLflow tracking and model registry, retraining module, Prometheus metrics module, Docker Compose services, one-command launcher with health checks, GitHub Actions CI |

<details>
<summary><b>Dashboard pages and example GenAI questions</b></summary>

| Page | Content |
|---|---|
| Command Center | Plant overview and KPIs |
| Machine Monitoring | Live machine status and sensors, embedded 3D digital twin |
| OEE Analytics | OEE and its components by line and shift |
| Predictive Maintenance | RUL, anomaly and bearing-fault results, SHAP |
| Production & Quality | Production optimiser and quality fault intelligence |
| Energy & ESG | Utility consumption, carbon estimates, ESG reporting |
| GenAI Assistant | Chat with persistent history and report generation |

Example questions: "Why did OEE drop on Line 2?" · "Which machine has the lowest remaining useful life?" · "Summarise the last shift." Answers are tagged with their source ("via Gemini" or "via offline summary").
</details>

---

## Screenshots

| Command Center | 3D Digital Twin |
|---|---|
| ![Command Center](docs/images/01_command_center.png) | ![Digital Twin](docs/images/02_digital_twin.png) |

| Machine Monitoring | Failure Scenario Simulation |
|---|---|
| ![Machine Monitoring](docs/images/03_machine_monitoring.png) | ![Machine Scenario](docs/images/04_machine_scenario.png) |

| Predictive Maintenance | OEE Analytics |
|---|---|
| ![Predictive Maintenance](docs/images/05_predictive_maintenance.png) | ![OEE Analytics](docs/images/06_oee_analytics.png) |

**GenAI Assistant**

![GenAI Assistant](docs/images/07_genai_assistant.png)

---

## Architecture

```
 Synthetic sensors (fault injection)
        │
        ▼
 Layer 1  OPC-UA server · MQTT publisher ──► MQTT subscriber ──► Redis + InfluxDB
        │
        ▼
 Layers 2-10: monitoring · OEE · predictive maintenance · digital twin ·
 production optimiser · energy · quality · sustainability · GenAI assistant
        │                                   │
        ▼                                   ▼
 FastAPI routers (REST endpoints)    Streamlit dashboard (7 pages)
 incl. /twin (state from OPC-UA)     + embedded React / Three.js digital twin

 PostgreSQL (SQLAlchemy models) · Grafana (InfluxDB datasource)
 MLflow (model registry) · Prometheus (metrics)
```

The editable diagram is at [`docs/architecture_diagram.drawio`](docs/architecture_diagram.drawio).

| # | Layer | Folder | Highlights |
|---|---|---|---|
| 1 | Data ingestion | `src/layer1_ingestion` | OPC-UA, MQTT, InfluxDB writer, sensor generator |
| 2 | Monitoring | `src/layer2_monitoring` | Grafana datasource and dashboard provisioning |
| 3 | OEE analytics | `src/layer3_oee` | OEE calculator, downtime classifier |
| 4 | Predictive maintenance | `src/layer4_predictive_maintenance` | XGBoost, LSTM, TFT, FFT, Isolation Forest, Z-score, SHAP, registry, work orders |
| 5 | Digital twin | `src/layer5_digital_twin` | Twin state, production simulator, downtime impact |
| 6 | Production optimiser | `src/layer6_production_optimizer` | Bottleneck detector, line balancing, LP scheduler |
| 7 | Energy intelligence | `src/layer7_energy_intelligence` | Electricity, compressed air, water/steam, carbon, anomalies |
| 8 | Quality intelligence | `src/layer8_quality_intelligence` | Quality KPIs, fault classifier, SHAP contrastive explainer |
| 9 | Sustainability | `src/layer9_sustainability` | ESG report generator |
| 10 | GenAI assistant | `src/layer10_genai_assistant` | LangChain agent, query router, report generators |

Supporting modules: `src/mlops`, `src/notifications`, `src/observability` (Prometheus metrics), `src/api` (FastAPI app and routers for alerts, assistant, energy, maintenance, monitoring, OEE, quality and twin).

**3D digital twin:** built with React, React Three Fiber and Three.js, bundled with Vite and embedded in Streamlit through a two-way bridge. A scenario simulation contrasts an **unoptimised failure**, which cascades to a CRITICAL state on `ASM-01`, with an **optimised maintenance plan**, which puts the machine in MAINTENANCE with no cascade.

---

## Methodology

| Task | Methods | Data |
|---|---|---|
| Remaining Useful Life | XGBoost, LSTM, Temporal Fusion Transformer, compared with a benchmark script | NASA CMAPSS |
| Bearing fault detection | FFT frequency-band energy analysis | CWRU bearing dataset |
| Anomaly detection | Isolation Forest vs rolling Z-score | AI4I 2020 |
| Explainability | SHAP for RUL drivers and per-fault contrastive explanations | Model outputs |
| Optimisation | SciPy linear programming for shift scheduling and line balancing | Plant topology and OEE data |
| Experiment tracking | MLflow runs and model registry | All trained models |

Benchmarks are in `src/layer4_predictive_maintenance/model_benchmark.py` and `anomaly_benchmark.py`. Run them to reproduce results.

---

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python 3.11, JavaScript (ES modules) |
| Backend | FastAPI, SQLAlchemy |
| Dashboard | Streamlit, Plotly |
| 3D twin | React 18, React Three Fiber, drei, Three.js, Vite |
| IIoT | MQTT (Mosquitto), OPC-UA |
| Databases | PostgreSQL, InfluxDB, Redis |
| Monitoring | Grafana, Prometheus |
| ML / AI | XGBoost, TensorFlow/Keras (LSTM), PyTorch (TFT), scikit-learn, SHAP, SciPy, MLflow |
| GenAI | LangChain, Google Gemini |
| Reporting | fpdf2 |
| DevOps | Docker Compose, GitHub Actions |

---

## Project Structure

```
NeuroPlant-AI/
├── .github/workflows/ci.yml       CI pipeline
├── assets/                        Logos
├── config/plant_topology.json     Plant layout (machines, lines, sensors)
├── dashboard/                     Streamlit entry point and UI components
│   ├── streamlit_app.py
│   └── ui/                        theme, sidebar, topbar, charts, components
├── pages/                         7 Streamlit pages
├── digital-twin/                  React + Three.js 3D digital twin
│   ├── src/                       scene, ui, data, bridge, interaction, styles
│   └── streamlit_integration/
├── src/
│   ├── api/                       FastAPI app, auth, routers
│   ├── config/                    Settings and topology
│   ├── database/                  PostgreSQL models, InfluxDB client
│   ├── layer1_ingestion/ ... layer10_genai_assistant/
│   ├── mlops/                     MLflow tracking, retraining
│   ├── notifications/             Push notification service
│   └── observability/             Prometheus metrics
├── docker/                        Mosquitto and Prometheus config
├── docker-compose.yml             Backing services
├── scripts/                       Database seeding scripts
├── data/                          Datasets (not committed)
├── docs/                          Architecture diagram, dataset guide, screenshots
├── .env.example                   Environment template
├── requirements.txt
└── start_neuroplant.py            One-click launcher
```

---

## Getting Started

**Prerequisites:** Python 3.11, Docker Desktop, and Node.js 18+ with npm (used once to build the digital twin). A Gemini API key is optional; without it the assistant uses an offline summary.

**1. Clone and install**

```bash
git clone https://github.com/AnujPatil02/NeuroPlant-AI.git
cd NeuroPlant-AI
python -m venv venv
venv\Scripts\activate            # Windows
# source venv/bin/activate       # macOS / Linux

pip install -r requirements.txt
```

**2. Configure environment.** Copy the template, then replace every `REPLACE_...` value in `.env`. Never commit `.env`.

```bash
copy .env.example .env           # Windows
# cp .env.example .env           # macOS / Linux
```

Generate a strong random value for each password and token:

```bash
python -c "import secrets; print(secrets.token_urlsafe(24))"
```

Docker Compose reads the same `.env` file and refuses to start if a required secret is missing.

**3. Download datasets** (needed for the Layer 4 benchmarks and model training). Datasets are not stored in this repository; see [`docs/dataset_download_guide.md`](docs/dataset_download_guide.md).

| Dataset | Used for | Folder |
|---|---|---|
| [NASA CMAPSS](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/) | RUL models | `data/raw/cmapss/` |
| [CWRU Bearing](https://engineering.case.edu/bearingdatacenter) | FFT fault detection | `data/raw/cwru/` |
| [AI4I 2020](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset) | Anomaly benchmark | `data/raw/ai4i/` |

**4. Launch everything**

```bash
python start_neuroplant.py
```

The launcher runs these steps in order, with health checks between them:

1. Checks Python, required project files and environment variables
2. Starts the backing services with `docker compose up -d` and waits for Redis, PostgreSQL and the MQTT broker
3. Seeds the OEE and SKU cycle-time tables if they are empty
4. Builds the digital twin (`npm install` and `npm run build`) if `digital-twin/dist` is missing
5. Starts the OPC-UA server, MQTT publisher and MQTT subscriber
6. Starts the FastAPI backend and refreshes the twin cache
7. Opens the Streamlit dashboard

Press `Ctrl + C` to stop the Python services. Stop the Docker containers with `docker compose down`.

| Endpoint | URL |
|---|---|
| Dashboard | http://localhost:8501 |
| API docs | http://127.0.0.1:8000/docs |
| OPC-UA server | `opc.tcp://localhost:4840/neuroplant/server/` |
| Grafana | http://localhost:3001 |
| MLflow | http://localhost:5000 |
| Prometheus | http://localhost:9090 |

> **Note:** the launcher frees ports 4840, 8000 and 8501 by stopping any process already listening on them.

**Docker services** use non-default host ports to avoid clashes with other local projects, and are bound to `127.0.0.1` only:

| Service | Port |
|---|---|
| PostgreSQL | 5444 |
| MQTT broker (Mosquitto) | 1884 |
| InfluxDB | 8087 |
| Redis | 6379 |
| Grafana | 3001 |
| MLflow | 5000 |
| Prometheus | 9090 |

<details>
<summary><b>Run components individually</b></summary>

Use a separate terminal for each command, from the project root with the virtual environment active.

```bash
docker compose up -d

python -m scripts.seed_sku_cycle_times
python -m scripts.seed_demo_oee_data

python -m src.layer1_ingestion.opcua_server
python -m src.layer1_ingestion.mqtt_publisher
python -m src.layer1_ingestion.mqtt_subscriber

uvicorn src.api.main:app --host 127.0.0.1 --port 8000 --reload
streamlit run dashboard/streamlit_app.py

cd digital-twin
npm install
npm run build        # production build used by the dashboard
npm run dev          # optional: Vite dev server for twin development
```
</details>

---

## Limitations

- The factory and its sensor data are simulated; no real plant data is used.
- RUL and anomaly models are benchmarked on public datasets (CMAPSS, AI4I), so reported metrics reflect those datasets rather than real plant performance.
- Carbon and ESG figures rely on assumed emission factors.
- Local, single-machine deployment only. Docker Compose runs the backing services; the launcher runs the rest.

---

## Skills Demonstrated

- Industrial data ingestion: OPC-UA and MQTT into Redis, InfluxDB and PostgreSQL, driven by a plant topology file
- Condition monitoring: FFT bearing-fault analysis, RUL (XGBoost, LSTM, TFT), Isolation Forest vs Z-score
- Manufacturing KPIs: OEE, downtime classification, energy and quality analytics
- Explainable ML: SHAP for RUL drivers and per-fault contrastive explanations
- Optimisation: SciPy linear programming for line balancing and shift scheduling
- Interactive 3D digital twin with failure-cascade simulation (React Three Fiber)
- Full-stack delivery: FastAPI, Streamlit, MLflow registry, Docker Compose, GitHub Actions CI, one-command launcher with health checks
- LLM assistant with query routing over plant data and an offline fallback (LangChain + Gemini)

---

## Acknowledgements

- [NASA Prognostics Center of Excellence](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/): CMAPSS dataset
- [Case Western Reserve University Bearing Data Center](https://engineering.case.edu/bearingdatacenter): bearing dataset
- [UCI Machine Learning Repository](https://archive.ics.uci.edu/): AI4I 2020 dataset

---

## License

MIT

---

## Author

**Anuj Patil**
Final-year B.E. Computer Science Engineering (IoT and Cybersecurity), University of Mumbai

[GitHub](https://github.com/AnujPatil02) · [LinkedIn](https://www.linkedin.com/in/anuj-patil-094396450/)