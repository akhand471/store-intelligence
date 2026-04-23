# Store Intelligence — README

## Apex Retail Store Intelligence API

End-to-end pipeline from raw CCTV footage to live store analytics.

**Live Dashboard → [http://localhost:3000](http://localhost:3000)**  
**API Docs → [http://localhost:8000/docs](http://localhost:8000/docs)**

---

## Quick Start (5 commands)

```bash
git clone <repo-url> store-intelligence && cd store-intelligence

# 1. Start the full stack
docker compose up -d --build

# 2. Seed synthetic data for all stores (runs the event generator)
docker compose exec api python pipeline/simulate.py --all-stores --duration-minutes 60 --visitors 50 --api-url http://localhost:8000

# 3. Verify the API is healthy
curl http://localhost:8000/health

# 4. Check live metrics for Bangalore Store 2
curl http://localhost:8000/stores/STORE_BLR_002/metrics

# 5. Open the live dashboard
open http://localhost:3000
```

---

## Running the Detection Pipeline (real CCTV clips)

### Prerequisites
- Python 3.11+
- CCTV clips in `.mp4` format
- `yolov8m.pt` (download from ultralytics or copy from VisionIQ)

### Setup

```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

### Process a single clip

```bash
python pipeline/detect.py \
  --video /path/to/BLR_002_ENTRY.mp4 \
  --store-id STORE_BLR_002 \
  --camera-id CAM_ENTRY_01 \
  --camera-type entry \
  --layout data/store_layout.json \
  --output data/events.jsonl \
  --clip-start "2026-03-03T09:00:00Z" \
  --model yolov8m.pt \
  --every-n-frames 3 \
  --api-url http://localhost:8000
```

### Process all 5 stores (batch)

```bash
export CLIPS_DIR=/path/to/cctv_clips
export API_URL=http://localhost:8000
bash pipeline/run.sh
```

### Ingest events from JSONL file

```bash
python -c "
import json, requests
events = [json.loads(l) for l in open('data/events.jsonl')]
r = requests.post('http://localhost:8000/events/ingest', json={'events': events[:500]})
print(r.json())
"
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/events/ingest` | Ingest up to 500 events. Idempotent. |
| `GET` | `/stores/{id}/metrics` | Today's visitor count, conversion rate, dwell, queue depth |
| `GET` | `/stores/{id}/funnel` | Entry → Zone → Billing → Purchase funnel |
| `GET` | `/stores/{id}/heatmap` | Zone visit frequency & dwell, normalised 0–100 |
| `GET` | `/stores/{id}/anomalies` | Active anomalies with severity and suggested actions |
| `GET` | `/health` | Service health, per-store feed freshness |
| `WS` | `/ws` | Real-time event stream for dashboard |

All endpoints support `?date=YYYY-MM-DD` for historical queries.

---

## Running Tests

```bash
# In virtualenv
pip install -r requirements.txt
pytest tests/ --cov=app --cov-report=term-missing
```

Expected coverage: >70% on `app/` module.

---

## Project Structure

```
store-intelligence/
├── pipeline/          # Detection + event emission
│   ├── detect.py      # YOLOv8m + ByteTrack main script
│   ├── tracker.py     # Re-ID and zone tracking
│   ├── staff_detector.py  # Staff heuristics
│   ├── emit.py        # Event schema builder
│   ├── simulate.py    # Synthetic event generator (no clips needed)
│   └── run.sh         # Batch processing shell script
├── app/               # FastAPI service
│   ├── main.py        # Entrypoint + middleware
│   ├── models.py      # Pydantic + SQLAlchemy schemas
│   ├── database.py    # SQLite setup
│   ├── ingestion.py   # POST /events/ingest
│   ├── metrics.py     # GET /stores/{id}/metrics
│   ├── funnel.py      # GET /stores/{id}/funnel
│   ├── heatmap.py     # GET /stores/{id}/heatmap
│   ├── anomalies.py   # GET /stores/{id}/anomalies
│   ├── health.py      # GET /health
│   └── ws.py          # WebSocket manager
├── dashboard/         # Live web dashboard (HTML/CSS/JS + nginx)
├── tests/             # pytest test suite (>70% coverage)
├── docs/
│   ├── DESIGN.md      # Architecture + AI-assisted decisions
│   └── CHOICES.md     # Three key decisions with full reasoning
├── data/
│   └── store_layout.json
├── docker-compose.yml
├── Dockerfile.api
└── README.md          # This file
```

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `sqlite:////app/data/store_intelligence.db` | SQLAlchemy DB URL |
| `PORT` | `8000` | API listen port |

---

## Architecture Notes

See `docs/DESIGN.md` for full architecture overview and `docs/CHOICES.md` for key technical decisions.

- **Detection**: YOLOv8m + ByteTrack. Re-ID via BGR histogram + spatial proximity.
- **Storage**: SQLite (event-centric, append-only). Swap to PostgreSQL via `DATABASE_URL`.
- **API**: FastAPI + Uvicorn. All metrics computed on-demand via SQL aggregation.
- **Dashboard**: Static HTML/CSS/JS served by nginx. WebSocket for live updates.
- **Idempotency**: `event_id` primary key with `INSERT OR IGNORE`. Safe to call twice.
- **Structured logging**: Every request logs `trace_id`, `store_id`, `endpoint`, `latency_ms`.
