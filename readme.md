# Aarogya-Access — Healthcare Accessibility Analysis

> **Closing Healthcare Gaps in Visakhapatnam — Powered by Open Data & AI**

**Aarogya-Access** is an end-to-end geospatial analytics and conversational AI platform that maps healthcare accessibility gaps across districts (piloted on **Visakhapatnam, Andhra Pradesh**). It combines open geospatial datasets, **Two-Step Floating Catchment Area (2SFCA)** drive-time network modeling, and a human-in-the-loop AI agent powered by **`openai/gpt-oss-20b`** to recommend optimal new clinic locations and generate audited reports.

---

## Features

- **7-Step Analytical Pipeline**: Automated workflow from administrative boundary resolution to site optimization and final report generation.
- **Real Drive-Time Modeling (2SFCA)**: Uses OpenStreetMap road networks instead of straight-line distances with a configurable catchment threshold (default: 30 minutes).
- **Population Demand Modeling**: Integrates **WorldPop 2020 Constrained** (100m gridded population raster) to pinpoint underserved healthcare deserts.
- **Conversational AI Agent**: Powered by hosted open-weights **`openai/gpt-oss-20b`** via Groq's OpenAI-compatible API—fast (~1000 tps), tool-calling enabled, and zero local GPU/RAM bottleneck.
- **Human-in-the-Loop Approvals**: Critical workflow steps require explicit user confirmation before execution.
- **Resilient Data Acquisition**: Supports local Geofabrik `.osm.pbf` extracts alongside multi-mirror Overpass API failover.
- **Audited Outputs**: Generates clean HTML and Markdown reports with data license and provenance tracking.
- **Secure Backend**: FastAPI + PostGIS with a dedicated read-only SQL role for agent-generated analytical queries, API rate limiting, and optional API key auth.

---

## 7-Step Analytical Workflow

1. **Resolve Boundary**: Identify the target district and download its administrative polygon from **geoBoundaries**.
2. **Acquire Open Datasets**: Fetch health facilities, road networks (OSM/Geofabrik PBF or Overpass API), and the **WorldPop 2020** constrained population raster.
3. **Validate & Clean**: Verify CRS, deduplicate facilities, normalize tags, and clip datasets to the district boundary.
4. **Build Road Network**: Construct a routable drive-time graph using OSM highway segments.
5. **Compute 2SFCA**: Calculate Two-Step Floating Catchment Area accessibility scores using a 30-minute travel threshold.
6. **Identify Underserved Areas**: Rank population grid cells in the lowest 0.25 access quantile.
7. **Site Optimization & Reporting**: Recommend optimal new clinic locations via greedy maximal covering and generate audited HTML/Markdown reports.

---

## Tech Stack & Specifications

| Category | Technologies / Specifications |
| :--- | :--- |
| **Backend API** | Python, FastAPI, Uvicorn, Pydantic, `python-dotenv` |
| **Spatial Database** | PostgreSQL + PostGIS (`psycopg`) with read-only agent role (`aarogya_ro`) |
| **Geospatial Stack** | GeoPandas, Shapely, OSMnx, NetworkX, Rasterio, Pyrosm |
| **Data Sources** | OpenStreetMap / Geofabrik `.osm.pbf`, WorldPop 2020 Constrained (`ind_ppp_2020_constrained.tif`), geoBoundaries API |
| **AI Model (LLM)** | `openai/gpt-oss-20b` (hosted open-weights via Groq OpenAI-compatible API, ~1000 tps, tool calling) |
| **Embeddings / RAG** | `BAAI/bge-small-en-v1.5` (top-k = 3 knowledge base retrieval) |

> **Swappable LLM Backend**: Aarogya-Access works with any OpenAI-compatible `/chat/completions` endpoint (Groq, OpenRouter, Ollama, vLLM, or llama.cpp) by updating `.env`.

---

## Getting Started

### Prerequisites

- Python 3.10+
- PostgreSQL with **PostGIS** extension enabled
- A Groq API key (or any OpenAI-compatible LLM endpoint)
- *(Optional)* Local Geofabrik `.osm.pbf` extract and WorldPop `.tif` file for faster, offline-resilient runs

### 1. Clone the Repository & Set Up Virtual Environment

```bash
git clone https://github.com/<your-username>/aarogya-access.git
cd aarogya-access

python -m venv .venv
# On Windows (PowerShell):
.venv\Scripts\Activate.ps1
# On Linux/macOS:
source .venv/bin/activate

pip install -r requirements.txt
```

### 2. Configure Environment Variables (`.env`)

Copy the example environment file to `.env` and fill in your credentials. **Never commit `.env` to Git.**

```env
# ---- Core ----
AARO_ENV=dev
AARO_LOG_LEVEL=INFO
AARO_DATA_DIR=data

# ---- PostGIS ----
AARO_DATABASE_URL=postgresql+psycopg://aarogya:aarogya@localhost:5432/aarogya
AARO_DATABASE_READONLY_URL=postgresql+psycopg://aarogya_ro:aarogya_ro@localhost:5432/aarogya

# ---- Local Data Overrides (Recommended) ----
AARO_OSM_FILE=path/to/your-region.osm.pbf
AARO_WORLDPOP_FILE=path/to/ind_ppp_2020_constrained.tif

# ---- LLM (Groq OpenAI-compatible endpoint) ----
AARO_LLM_BASE_URL=https://api.groq.com/openai/v1
AARO_LLM_API_KEY=your_groq_api_key_here
AARO_LLM_MODEL=openai/gpt-oss-20b
AARO_EMBEDDING_MODEL=BAAI/bge-small-en-v1.5
AARO_LLM_TIMEOUT_SECONDS=180
AARO_AGENT_MAX_ITERATIONS=6
AARO_AGENT_HISTORY_MESSAGES=16
AARO_KB_TOP_K=3

# ---- Acquisition ----
AARO_CONTACT=your-project-email@example.com
AARO_HTTP_TIMEOUT_SECONDS=60
AARO_HTTP_MAX_RETRIES=3
AARO_MAX_DOWNLOAD_MB=400
AARO_GEOBOUNDARIES_API=https://www.geoboundaries.org/api/current/gbOpen
AARO_OVERPASS_URLS=https://overpass-api.de/api/interpreter,https://overpass.kumi.systems/api/interpreter
AARO_OVERPASS_TIMEOUT_SECONDS=180
AARO_OVERPASS_TILE_DEG=0.2
AARO_OVERPASS_DELAY_SECONDS=2
AARO_EDGE_BUFFER_KM=15
AARO_REQUIRE_CONFIRMED_LICENSES=false

# ---- API & Operations ----
AARO_API_HOST=127.0.0.1
AARO_API_PORT=8000
AARO_API_KEY=
AARO_CORS_ORIGINS=http://localhost:5173,http://localhost:3000
AARO_API_MESSAGE_MAX_CHARS=2000
AARO_API_JOB_WORKERS=2
AARO_API_RATE_LIMIT_PER_MIN=300
AARO_API_AUTH_FAIL_LIMIT=10
```

> **Note**: If switching from local Ollama, remove duplicate keys in `.env` so later blank lines do not silently overwrite earlier values. Always restart Uvicorn after editing `.env`.

### 3. Run the Backend Server

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

Interactive API documentation will be available at `http://127.0.0.1:8000/docs`.

---

## Security Best Practices

- **Protect API Keys**: Keep `AARO_LLM_API_KEY` and `AARO_API_KEY` strictly in `.env` (listed in `.gitignore`). Rotate keys immediately if exposed.
- **Read-Only Agent SQL**: Always point `AARO_DATABASE_READONLY_URL` to a restricted PostgreSQL role with `SELECT`-only permissions.
- **Public Deployment**: Never leave `AARO_API_KEY` empty when binding `AARO_API_HOST` to a public interface.

---

## Future Scope & Roadmap

- **Scalability**: Parameterized ingestion across all 760+ Indian districts, cloud-native job workers, and multilingual AI chat (Telugu, Hindi, regional languages).
- **Efficiency**: Pre-cached regional Geofabrik `.osm.pbf` extracts and incremental road-network graph updates when new facilities are added.
- **Robustness**: Multi-provider LLM failover, ground-truth validation against NHM facility registries, and live ambulance GPS travel-time feeds.

---

## License & Data Attribution

- Geospatial facility and road data © **OpenStreetMap** contributors (ODbL).
- Population rasters provided by **WorldPop**.
- Administrative boundaries provided by **geoBoundaries**.