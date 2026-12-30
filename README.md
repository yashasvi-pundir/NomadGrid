# NomadGrid — Multi-Agent Travel Planner

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-1C3C3C)
![Gemini](https://img.shields.io/badge/Google-Gemini%203.5%20Flash--Lite-4285F4?logo=google&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Checkpointing-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

An end-to-end **multi-agent AI travel planner** built with **LangGraph**, **Google Gemini**, **FastAPI**, and **PostgreSQL**. Given a single natural-language prompt (destination, duration, origin, and budget), four coordinated agents research live flights, discover hotels, craft a day-by-day itinerary, estimate costs, and generate a structured travel guide ready for PDF export.

---

## Key Features

- **4-Agent LangGraph Orchestration:** Splits trip planning into dedicated stages (`flight_agent`, `hotel_agent`, `itinerary_agent`, and `final_agent`) over a shared `TravelState`.
- **Real-Time Flight Lookup with IATA Resolution:** Queries live flight data through the **AviationStack API**, backed by `airportsdata` and `pycountry` to map city/country names and aliases to valid IATA codes.
- **Live Hotel & Destination Research:** Uses **Tavily Search** with snippet-length filtering to retrieve up-to-date hotel suggestions and travel details.
- **Gemini-Powered Synthesis:** Uses **`gemini-3.5-flash-lite`** via `langchain-google-genai` for itinerary generation and final formatting.
- **Persistent Thread Checkpointing:** Saves conversation state, intermediate outputs, and LLM call counts per `thread_id` in **PostgreSQL** via `langgraph-checkpoint-postgres` (`PostgresSaver`).
- **End-to-End Observability:** Supports optional **LangSmith** tracing for monitoring multi-agent runs and tool outputs.
- **Web UI with PDF Export:** FastAPI + Jinja2 interface with Markdown rendering, quick-prompt presets, one-click copy, and PDF download (`nomadgrid-travel-plan.pdf`).
- **Containerized & Cloud-Ready:** Includes `Dockerfile` and `.dockerignore` for local Docker runs or deployment on **Render Cloud**.

---

## System Architecture

```mermaid
flowchart LR
    U[User Prompt / Web UI] --> API[FastAPI Backend\nPOST /api/travel]
    API --> G[LangGraph StateGraph]

    subgraph Multi-Agent Workflow
        G --> F[1. Flight Agent\nAviationStack + IATA Resolver]
        F --> H[2. Hotel Agent\nTavily Real-Time Search]
        H --> I[3. Itinerary Agent\nGemini 3.5 Flash-Lite]
        I --> R[4. Final Response Agent\nGemini 3.5 Flash-Lite]
    end

    R --> API
    G <--> PG[(PostgreSQL\nPostgresSaver Checkpoints)]
    G -. Traces .-> LS[LangSmith Observability]
```

### Agent Responsibilities

| Stage | Node | Tool / Model | Output Stored in `TravelState` |
| :--- | :--- | :--- | :--- |
| **1** | `flight_agent` | AviationStack API, `airportsdata`, `pycountry` | `flight_results` — matched origin/destination routes, airlines, and schedules |
| **2** | `hotel_agent` | Tavily Search API | `hotel_results` — curated hotel options and pricing snippets |
| **3** | `itinerary_agent` | `ChatGoogleGenerativeAI` (`gemini-3.5-flash-lite`) | `itinerary` — practical, budget-aware day-by-day schedule |
| **4** | `final_agent` | `ChatGoogleGenerativeAI` (`gemini-3.5-flash-lite`) | Final formatted Markdown guide (summary, flights, hotels, itinerary, budget, tips) |

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Agent Orchestration** | LangGraph, LangChain |
| **LLM Provider** | Google Gemini (`gemini-3.5-flash-lite` via `langchain-google-genai`) |
| **External Data Tools** | AviationStack API, Tavily Search API, `airportsdata`, `pycountry` |
| **Backend & Validation** | FastAPI, Uvicorn, Pydantic |
| **Frontend** | Jinja2, HTML5, CSS3, Vanilla JavaScript (`marked.js`, `html2pdf.js`) |
| **Persistence & Monitoring** | PostgreSQL (`psycopg`, `langgraph-checkpoint-postgres`), LangSmith |
| **Containerization & Hosting** | Docker, Render Cloud |

---

## Project Structure

```text
.
├── app.py                  # FastAPI entry point, routes, static/template mounting
├── backend.py              # LangGraph StateGraph, 4 agents, PostgresSaver checkpointer
├── tools/
│   ├── __init__.py
│   ├── flight_tool.py      # AviationStack integration + IATA/country alias resolution
│   └── tavily_tool.py      # Tavily search client + snippet trimming
├── templates/
│   └── index.html          # Main NomadGrid travel planner UI
├── static/
│   ├── style.css           # Application styling
│   └── script.js           # API requests, Markdown rendering, PDF download logic
├── Dockerfile              # Container build instructions (Python 3.11 + Uvicorn)
├── .dockerignore           # Files excluded from Docker build context
├── requirements.txt        # Pinned Python dependencies
└── .env                    # Environment variables (not committed)
```

---

## Getting Started

### 1. Prerequisites

- **Python 3.11 or 3.12** (recommended for `langgraph` and `langchain-google-genai`)
- **PostgreSQL** (local Docker container or a managed instance on Render)
- API keys for:
  - [Google AI Studio (Gemini)](https://aistudio.google.com/)
  - [Tavily](https://tavily.com/)
  - [AviationStack](https://aviationstack.com/)
  - *(Optional)* [LangSmith](https://smith.langchain.com/) for run tracing

### 2. Clone & Install Dependencies

```bash
git clone [https://github.com/yashasvi-pundir/NomadGrid.git](https://github.com/yashasvi-pundir/NomadGrid.git)
cd NomadGrid

# Create and activate a virtual environment (Windows PowerShell)
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1

# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 3. Set Up PostgreSQL

**Option A — Local PostgreSQL via Docker:**

```bash
docker run -d \
  --name nomadgrid-pg \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=travel_db \
  -p 5432:5432 \
  postgres:17
```

**Option B — Managed PostgreSQL on Render:**
Create a PostgreSQL instance in the Render dashboard and copy the **External Database URL** for local runs (or the **Internal Database URL** when deployed on Render).

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
# Database (backend.py sets sslmode=disable for localhost and sslmode=require for remote URLs)
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/travel_db

# Core API Keys
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
TAVILY_API_KEY=your_tavily_api_key

# Fallback 3-letter IATA airport code when user omits an origin city
DEFAULT_ORIGIN_IATA=DEL

# Optional: LangSmith Observability
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=[https://api.smith.langchain.com](https://api.smith.langchain.com)
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=NomadGrid
```

### 5. Run the Application Locally

```bash
python app.py
```

Open your browser at `http://127.0.0.1:8000/`.

---

## API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Renders the NomadGrid travel planner UI |
| `GET` | `/health` | Service health check |
| `POST` | `/api/travel` | Executes the LangGraph multi-agent travel workflow |

### Example Request (`POST /api/travel`)

```bash
curl -X POST [http://127.0.0.1:8000/api/travel](http://127.0.0.1:8000/api/travel) \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Plan a 5-day trip to Tokyo from New Delhi under $1500 including flights, hotels, and sightseeing",
    "thread_id": "optional-session-id"
  }'
```

### Example Response Structure

```json
{
  "success": true,
  "thread_id": "8f3c2d1a-...",
  "answer": "# Trip Summary\n...",
  "flight_results": [...],
  "hotel_results": [...],
  "itinerary": "...",
  "llm_calls": 2
}
```

---

## Docker & Cloud Deployment

### Run with Docker Locally

```bash
docker build -t nomadgrid .
docker run --env-file .env -p 8000:8000 nomadgrid
```

### Deploy on Render Cloud

1. Push your repository (including `Dockerfile` and `.dockerignore`) to GitHub.
2. In Render, click **New -> Web Service** and connect `yashasvi-pundir/NomadGrid`.
3. Confirm the runtime is detected as **Docker**.
4. Add your environment variables in Render's **Environment** tab (`GEMINI_API_KEY`, `GEMINI_MODEL`, `AVIATIONSTACK_API_KEY`, `TAVILY_API_KEY`, `DEFAULT_ORIGIN_IATA`, and `DATABASE_URL` using your Render PostgreSQL **Internal Database URL**).
5. Click **Deploy Web Service**.

---

## Roadmap

- [ ] Parallelize `flight_agent` and `hotel_agent` execution in LangGraph to reduce end-to-end latency.
- [ ] Add Server-Sent Events (SSE) progress updates to the frontend during agent execution.
- [ ] Support multi-turn itinerary refinements using persisted PostgreSQL `thread_id` sessions.
- [ ] Add live currency conversion and seasonal weather advisories.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

## Author

**Yashasvi Pundir**
- GitHub: [@yashasvi-pundir](https://github.com/yashasvi-pundir)
- LinkedIn: [linkedin.com/in/yashasvi-pundir](https://www.linkedin.com/in/yashasvi-pundir)
