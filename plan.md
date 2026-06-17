# MandiBuddy — MVP Implementation Plan
## Build Blitz 2026 | 4-Hour Sprint

A full-stack farm market intelligence platform helping India's 140M smallholder farmers access real-time mandi prices, MSP benchmarks, weather advisories, government scheme eligibility, and FPO directories.

> [!NOTE]
> **DB Strategy**: SQLite locally (zero setup, single file), Railway PostgreSQL plugin in production (one-click add-on, just a `DATABASE_URL` env var). No Supabase. Auth is phone-number-based farmer ID stored in `localStorage` — no JWT, no OAuth.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        FRONTEND (Vercel)                            │
│         React + TypeScript + Vite                                   │
│   Chat UI  │  Admin Dashboard  │  Registration  │  Alert Config     │
└────────────────────────┬────────────────────────────────────────────┘
                         │ HTTP/REST
┌────────────────────────▼────────────────────────────────────────────┐
│                      API GATEWAY (Railway)                          │
│                    FastAPI (Python) + SQLite/Postgres               │
│  /query  /price  /weather  /predict  /eligibility  /fpo  /admin    │
└──────┬──────────┬──────────┬──────────┬──────────┬─────────────────┘
       │          │          │          │          │
  ┌────▼──┐  ┌───▼───┐  ┌───▼───┐  ┌──▼────┐  ┌──▼──────┐
  │Gemini │  │Price  │  │Weather│  │Price  │  │Scheme   │
  │ NLU   │  │Engine │  │Engine │  │Predict│  │Eligiblty│
  └───────┘  └───┬───┘  └───┬───┘  └──┬────┘  └─────────┘
                 │          │          │
         ┌───────▼──────────▼──────────▼──────┐
         │     SQLite (local) / Postgres (prod) │
         │  farmers │ crops │ districts        │
         │  mandi_prices │ fpos │ query_logs   │
         │  weather_cache │ alert_subscriptions │
         └──────────────────────────────────────┘
                 │                    │
         ┌───────▼──────┐   ┌─────────▼──────────────────┐
         │ Aiven Redis  │   │  Live External APIs          │
         │ 15-min price │   │  Agmarknet (data.gov.in)    │
         │ 1-hr weather │   │  Open-Meteo (weather)       │
         └──────────────┘   │  CACP MSP (seeded JSON)     │
                            └────────────────────────────┘
```

---

## Tech Stack Decision

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Frontend | React + TypeScript + Vite | Fast scaffold, TS type safety, Vite HMR |
| Styling | Vanilla CSS + CSS Variables | No build complexity, full control |
| Backend | FastAPI (Python) | Fast, auto OpenAPI docs, async support |
| Database | **SQLite** (local) → **Railway Postgres** (prod) | SQLite = zero setup, single file. Same SQLAlchemy code, swap `DATABASE_URL` |
| Auth | Phone number → `farmer_id` in localStorage | No JWT, no sessions. Farmer registers with name + phone, gets UUID back, stored client-side |
| Cache | **Aiven Redis** (remote, free tier) | Production-grade Redis via `REDIS_URL` env var. `redis-py` client. 15-min TTL prices, 1-hr weather |
| NLU/AI | Google Gemini Flash (free tier) | Intent classification + multilingual responses |
| Mandi Prices | **Agmarknet / data.gov.in API** + seed fallback | Free, no API key. Adapter pattern: try live API, fall back to seeded 30-day CSV fixture |
| Weather | **Open-Meteo API** (live, always) | Free, no key, no rate limit. `GET ?latitude=&longitude=&daily=` returns 7-day forecast |
| MSP Data | **CACP 2024–25 JSON** (seeded static) | Published annual table. Seed once, update yearly in prod |
| Prediction | scikit-learn (Linear Regression) | Trained on seeded 30-day history at startup. Explainable output |
| Deployment | Railway (backend) + Vercel (frontend) | Free tier, fast CI/CD |

---

## Open Questions

> [!IMPORTANT]
> **Team Size**: This plan assumes a single developer. Role assignments from the problem statement (E1–E5) are collapsed into a prioritized solo build order.

> [!IMPORTANT]
> **Deployment**: Do you have Railway and Vercel accounts ready? Backend runs locally during build, Railway deploy happens in Sprint 6.

> [!IMPORTANT]
> **Aiven Redis**: Set up a free Aiven Redis instance (takes 2 mins) and paste the `REDIS_URL` into `.env`. The backend will fall back to in-memory dict if `REDIS_URL` is not set.

> [!WARNING]
> **Gemini API Key**: The plan uses Gemini Flash for NLU. Do you have a key? If not, fallback is a regex intent parser — deterministic and zero-latency, actually better for demo reliability.

> [!NOTE]
> **Language Support**: The problem mentions Hindi, Marathi, Telugu, Punjabi. Gemini handles multilingual responses natively. Demo focuses on English + Hindi for the sprint.

---

## Proposed Changes

### Sprint 1 (0:00–0:30) — Foundation & Database

#### [NEW] `backend/` — FastAPI scaffold

**`backend/main.py`** — FastAPI app entry point, CORS, health check, router includes

**`backend/database.py`** — SQLAlchemy engine with environment-aware DB URL:
```python
# .env
DATABASE_URL=sqlite:///./mandibuddy.db   # local dev
DATABASE_URL=postgresql://...            # Railway prod
REDIS_URL=rediss://user:pass@aiven-host:port  # Aiven Redis
GEMINI_API_KEY=...                       # Gemini Flash
```

**`backend/cache.py`** — Redis adapter with in-memory fallback:
```python
# Uses Aiven Redis if REDIS_URL set, else in-memory dict
cache.get("price:tomato:nashik")     # TTL: 15 min
cache.get("weather:nashik")          # TTL: 1 hr
```

**`backend/schema.sql`** — Full normalized schema (8 tables, FK constraints, indexes)
```sql
-- Key tables:
farmers(id, name, phone, district_id, land_hectares, language, created_at)
crops(id, name_en, name_hi, name_mr, name_te, name_pa, category)
districts(id, name, state, lat, lon)
mandi_prices(id, crop_id, district_id, modal_price, min_price, max_price, msp, date, source)
weather_cache(id, district_id, forecast_json, fetched_at, expires_at)
fpos(id, name, district_id, lat, lon, contact, commodity_focus)
alert_subscriptions(id, farmer_id, crop_id, threshold_pct, direction, active)
query_logs(id, farmer_id, raw_query, intent, crop_id, district_id, response_ms, channel, created_at)
scheme_eligibility(id, farmer_id, scheme, eligible, checked_at, reason)
```

**`backend/scripts/seed.py`** — One-command DB seed:
```bash
python scripts/seed.py   # creates tables + seeds all data
```
- 15 districts (Maharashtra, Punjab, AP, UP, MP) with lat/lon
- 10 crops (tomato, wheat, rice, tur dal, onion, potato, cotton, soybean, maize, sugarcane)
- 30 days × 10 crops × 10 districts of mandi price history (seeded with realistic seasonal variance)
- MSP table (25 crops from CACP 2024–25)
- 15 FPOs seeded with NABARD structure
- 5 sample farmers (for eligibility demo)

**Hard Deliverable**: `GET /health` → 200, psql connects, all tables seeded

---

### Sprint 2 (0:30–1:15) — Core Intelligence APIs

#### [NEW] `backend/routers/` — API route modules

**`backend/routers/prices.py`**
- `GET /price/{crop}/{district}` — query `mandi_prices` JOIN `crops` JOIN `districts`
- Compute MSP gap %: `((modal_price - msp) / msp) * 100`
- Flag if below MSP, return 3-day trend array
- Log to `query_logs`

**`backend/routers/weather.py`**
- `GET /weather/{district}` — Check `weather_cache` (1-hr TTL)
- Cache miss → Open-Meteo API call with district lat/lon
- Parse 3-day forecast, apply crop-specific risk rules:
  - Frost alert: temp < 4°C for wheat/gram
  - High humidity > 85%: fungal risk for rice/vegetables
  - No rain > 5 days + temp > 38°C: drought stress for pulses
- Store in `weather_cache`, return structured advisory

**`backend/routers/eligibility.py`**
- `GET /eligibility/{farmer_id}` — Rule-based engine
- PM-Kisan: land ≤ 2 hectares, valid bank account (assumed), active farmer
- PMFBY: crop must be in notified list for district, premium check
- Return eligibility + application guidance + helpline numbers

**`backend/routers/fpo.py`**
- `GET /fpo/{district}` — Haversine distance on district centroids
- Return nearest 3 FPOs with name, contact, commodity focus

**`backend/routers/farmers.py`**
- `POST /farmer/register` — Create farmer profile (name, phone, district, land, language) → return `farmer_id` UUID
- Client stores `farmer_id` in `localStorage` — no session tokens, no auth middleware needed

**Hard Deliverable**: All 5 GET endpoints return real data, query_logs writing

---

### Sprint 3 (1:15–2:00) — NLU Layer + Intent Router

#### [NEW] `backend/routers/query.py` — Main intent router

**`POST /query`** accepts:
```json
{"message": "nashik mein tomato ka bhav kya hai", "farmer_id": "uuid", "language": "hi"}
```

**Intent Classification** (Gemini Flash or regex fallback):
- `PRICE_QUERY` → extract crop + district → call price service
- `WEATHER_QUERY` → extract district → call weather service
- `ELIGIBILITY_QUERY` → call eligibility service
- `FPO_QUERY` → extract district → call FPO service
- `PREDICTION_QUERY` → call prediction service
- `SCHEME_INFO` → return scheme guidance
- `REGISTRATION` → guide through farmer registration

**Response Composer** — Builds bundled advisory card:
```json
{
  "intent": "PRICE_QUERY",
  "language": "hi",
  "price_data": {...},
  "weather_advisory": {...},  // always appended
  "msp_alert": "⚠️ Price 15% below MSP",
  "response_text": "नमस्ते! नासिक में टमाटर का आज का भाव ₹1,840/क्विंटल है...",
  "response_ms": 287
}
```

**Multilingual output**: Gemini generates response in detected/requested language

**Hard Deliverable**: POST /query with Hindi input returns correct advisory in < 3s

---

### Sprint 4 (2:00–2:45) — Frontend

#### [NEW] `frontend/` — React + TypeScript + Vite

**Design System** (`frontend/src/styles/`)
- CSS Variables: emerald green primary (#10b981), warm amber (#f59e0b), dark slate bg
- Google Fonts: Inter (UI) + Noto Sans Devanagari (Hindi support)
- Glassmorphism cards, smooth transitions, mobile-first

**Components**:

**`ChatInterface.tsx`** — WhatsApp-style chat UI
- Message bubbles (user right / bot left)
- Typing indicator animation
- Language selector dropdown (EN/HI/MR)
- Quick action chips: "Price Check", "Weather", "Scheme Eligibility"

**`AdvisoryCard.tsx`** — Rich response card
- Price widget: current price, MSP comparison bar, 3-day sparkline
- Weather widget: 3-day forecast with crop risk badges
- Eligibility widget: PM-Kisan / PMFBY status chips
- FPO widget: nearest 3 with contact buttons

**`FarmerRegistration.tsx`** — Onboarding modal
- Name, phone, district dropdown, land holding, language preference

**`AlertSubscription.tsx`** — Alert config panel
- Crop selector, threshold %, above/below toggle

**`AdminDashboard.tsx`** — Analytics page (Chart.js)
- Query volume by district (bar chart)
- Price trends by crop (line chart)
- Scheme uptake pie chart
- Active farmers count

**Hard Deliverable**: Full browser flow — register → chat → receive advisory card

---

### Sprint 5 (2:45–3:30) — Prediction + Admin + Alerts

#### [NEW] `backend/routers/predict.py`

**`GET /predict/{crop}/{district}`**
- Load 30-day historical mandi prices from DB
- Train scikit-learn Linear Regression (or 7-day rolling average + trend)
- Return 7-day forward predictions with:
  - Confidence interval (± std dev of residuals)
  - Plain-language explanation: "Tomato prices in Nashik expected to rise 8% over next week due to seasonal supply reduction"
- Model trained at app startup, cached in memory

**`GET /admin/dashboard`**
- Query volume by district (last 7 days)
- Active farmers count
- Price trends by crop
- Scheme uptake (eligible vs checked)
- Alert activity (active subscriptions count)

**Alert Engine Stub**:
- `POST /alert/subscribe` → persist to `alert_subscriptions`
- Background task (FastAPI BackgroundTasks): check prices vs thresholds on each price update

**Hard Deliverable**: Admin dashboard with real data, /predict endpoint live

---

### Sprint 6 (3:30–4:00) — Polish + Deployment + README

**Deployment**:
- `Procfile` / `railway.toml` for FastAPI backend on Railway
- `vercel.json` for React frontend on Vercel
- Environment variables: `DATABASE_URL`, `GEMINI_API_KEY`, `REDIS_URL`

**README.md**:
- Architecture diagram (text-based)
- All API endpoints documented with example curl commands
- Seed command: `python scripts/seed.py`
- Live URLs: Railway backend + Vercel frontend
- Team structure

**Final checks**:
- All judge test scenarios: curl each endpoint
- Screen recording setup
- `git tag v1.0.0-hackathon`

---

## Directory Structure

```
mandibuddy/
├── backend/
│   ├── main.py                  # FastAPI app
│   ├── database.py              # DB connection
│   ├── models.py                # SQLAlchemy models
│   ├── config.py                # Settings (env vars)
│   ├── routers/
│   │   ├── farmers.py           # POST /farmer/register
│   │   ├── prices.py            # GET /price/:crop/:district
│   │   ├── weather.py           # GET /weather/:district
│   │   ├── predict.py           # GET /predict/:crop/:district
│   │   ├── eligibility.py       # GET /eligibility/:farmer_id
│   │   ├── fpo.py               # GET /fpo/:district
│   │   ├── alerts.py            # POST /alert/subscribe
│   │   ├── query.py             # POST /query (intent router)
│   │   └── admin.py             # GET /admin/dashboard
│   ├── services/
│   │   ├── adapters/
│   │   │   ├── agmarknet_adapter.py  # data.gov.in Agmarknet API
│   │   │   └── openmeteo_adapter.py  # Open-Meteo weather API
│   │   ├── nlu_service.py       # Gemini intent classification
│   │   ├── price_service.py     # Price lookup + MSP calc
│   │   ├── weather_service.py   # Open-Meteo + risk rules
│   │   ├── eligibility_service.py # Rule engine
│   │   ├── fpo_service.py       # Haversine nearest FPO
│   │   ├── predict_service.py   # scikit-learn model
│   │   └── response_composer.py # Multilingual bundle builder
│   ├── scripts/
│   │   ├── seed.py              # Full DB seed (one command)
│   │   └── schema.sql           # DDL with indexes + FK
│   ├── data/
│   │   ├── districts.json            # 15 districts with lat/lon
│   │   ├── crops.json                # 10 crops multilingual names
│   │   ├── msp_2024_25.json          # CACP MSP table (25 crops)
│   │   ├── fpos.json                 # NABARD FPO seed data
│   │   └── mandi_prices_seed.csv     # 30-day price history (fallback)
│   ├── requirements.txt
│   ├── Procfile
│   └── railway.toml
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   ├── styles/
│   │   │   └── index.css
│   │   ├── components/
│   │   │   ├── ChatInterface.tsx
│   │   │   ├── AdvisoryCard.tsx
│   │   │   ├── FarmerRegistration.tsx
│   │   │   ├── AlertSubscription.tsx
│   │   │   └── AdminDashboard.tsx
│   │   ├── hooks/
│   │   │   └── useChat.ts
│   │   └── api/
│   │       └── client.ts
│   ├── package.json
│   └── vercel.json
└── README.md
```

---

## Seed Data Plan

| Dataset | Rows | Source |
|---------|------|--------|
| Districts | 15 | Hand-curated (Maharashtra ×6, Punjab ×3, AP ×3, UP ×2, MP ×1) |
| Crops | 10 | Tomato, Wheat, Rice, Tur Dal, Onion, Potato, Cotton, Soybean, Maize, Sugarcane |
| Mandi Prices | 3,000 | 30 days × 10 crops × 10 districts, generated with realistic seasonal variance |
| MSP Table | 25 | CACP 2024–25 Kharif + Rabi published list |
| FPOs | 15 | NABARD structure, 1–2 per district cluster |
| Sample Farmers | 5 | For demo eligibility checks |

---

## Data Sources — Live API Adapter Pattern

Each data source is a swappable module in `backend/services/`. The system tries the live API first, falls back to seeded data transparently.

### 1. Mandi Prices — Agmarknet / data.gov.in

| | |
|---|---|
| **Base URL** | `https://api.data.gov.in/resource/9ef84268-d588-465a-a308-a864a43d0070` |
| **Auth** | `api-key` query param — free registration at data.gov.in |
| **Key Params** | `filters[commodity]=Tomato&filters[state]=Maharashtra&limit=50` |
| **TTL** | 15 minutes (cached in Aiven Redis as `price:{crop}:{district}`) |
| **Fallback** | `backend/data/mandi_prices_seed.csv` — 30 days × 10 crops × 10 districts |

```python
# backend/services/adapters/agmarknet_adapter.py
async def get_price(crop: str, district: str) -> PriceData:
    cache_key = f"price:{crop}:{district}"
    cached = await redis.get(cache_key)             # Try Aiven Redis first
    if cached: return PriceData(**json.loads(cached))
    
    try:
        data = await fetch_agmarknet(crop, district)  # Try live API
    except Exception:
        data = load_from_seed(crop, district)          # Fall back to seed CSV
    
    await redis.setex(cache_key, 900, data.json())   # Cache 15 min
    return data
```

### 2. Weather — Open-Meteo (always live, no key)

| | |
|---|---|
| **Base URL** | `https://api.open-meteo.com/v1/forecast` |
| **Auth** | None — completely free, no registration |
| **Key Params** | `latitude=19.99&longitude=73.78&daily=temperature_2m_max,precipitation_sum,relative_humidity_2m_max&forecast_days=7` |
| **TTL** | 1 hour (cached in Aiven Redis as `weather:{district_id}`) |
| **Fallback** | Static 3-day mock advisory (last resort only) |

```python
# backend/services/adapters/openmeteo_adapter.py  
async def get_forecast(district: District) -> WeatherForecast:
    cache_key = f"weather:{district.id}"
    cached = await redis.get(cache_key)
    if cached: return WeatherForecast(**json.loads(cached))
    
    url = f"https://api.open-meteo.com/v1/forecast"
    params = {"latitude": district.lat, "longitude": district.lon,
              "daily": "temperature_2m_max,precipitation_sum,relative_humidity_2m_max",
              "forecast_days": 7}
    resp = await httpx.get(url, params=params)
    forecast = parse_and_apply_crop_risks(resp.json())
    await redis.setex(cache_key, 3600, forecast.json())  # Cache 1 hr
    return forecast
```

### 3. MSP Data — CACP 2024–25 (seeded static JSON)

| | |
|---|---|
| **Source** | `backend/data/msp_2024_25.json` — hand-curated from CACP publication |
| **Crops** | 25 major Kharif + Rabi crops |
| **Update Cycle** | Once per year in production |
| **Lookup** | `msp_lookup[crop_name]` → ₹/quintal |

### 4. FPO Directory — NABARD (seeded, Haversine query)

| | |
|---|---|
| **Source** | `backend/data/fpos.json` — 15 FPOs across seeded districts |
| **Distance** | Haversine formula on district lat/lon centroids |
| **Return** | 3 nearest FPOs with name, contact, commodity focus |
| **Post-hackathon** | Swap to live NABARD API without touching query logic |

---

## Risk Mitigation

| Risk | Mitigation |
|------|-----------|
| Agmarknet API down / rate-limited | Auto-fallback to `mandi_prices_seed.csv` — zero code change |
| Gemini API unavailable / slow | Regex intent parser fallback, deterministic responses |
| Railway deploy issues | localhost + ngrok for live URL demo |
| SQLite → Postgres migration | Same SQLAlchemy models, just change `DATABASE_URL` |
| Open-Meteo rate limit | Not applicable — no rate limits, 1-hr cache still used |
| Aiven Redis unavailable | Cache module falls back to in-memory Python dict silently |
| Time overrun | Frontend is last priority — backend + real data is what judges test |

---

## Judging Criteria Alignment

| Criterion | How We Address It |
|-----------|-----------------|
| Clean DB schema | Normalized, indexed, FK constraints, schema.sql provided |
| Real seeded data | 3,000 price rows, proper MSP, FPOs, districts |
| Working API endpoints | All 9 endpoints live, curl-testable |
| Intelligence quality | Gemini NLU + rule engine + real calculations |
| Frontend quality | WhatsApp-style chat + advisory cards + admin dashboard |
| Code commits | Modular structure, all 5 team members commit (if team) |
| Live URLs | Railway + Vercel deployment |

---

## Verification Plan

### Automated
```bash
# Seed and verify DB
cd backend && python scripts/seed.py

# Health check
curl https://<railway-url>/health

# Price endpoint
curl https://<railway-url>/price/tomato/nashik

# Weather endpoint  
curl https://<railway-url>/weather/nashik

# NLU query
curl -X POST https://<railway-url>/query \
  -H "Content-Type: application/json" \
  -d '{"message": "nashik tomato price", "language": "en"}'

# Admin dashboard
curl https://<railway-url>/admin/dashboard
```

### Manual
- Browser demo: register farmer → type query → receive advisory card
- Admin dashboard shows real chart data (not hardcoded)
- Hindi query returns Hindi response
