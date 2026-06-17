The Problem You Are Solving
India's 140 million smallholder farmers sell their produce at 20 to 40 percent below market price — not
because they grow less, but because they know less. Middlemen capture up to 60 percent of the value
chain through a single structural advantage: information. Farmers lack real-time mandi prices, MSP
awareness, weather-linked advisories, and knowledge of government scheme eligibility.
The data exists. The connectivity exists. The gap is integration — and that is what you are building.
A farmer in Vidarbha growing tur dal doesn't know that the same crop is trading 22% higher in a mandi
80 kilometres away. That gap is not geography. It is a missing platform.
Three structural failures drive this gap:
• Price opacity — Farmers have no access to real-time mandi prices or MSP benchmarks at the
point of sale decisions.
• Scheme ignorance — Over 80% of farmers eligible for PM-Kisan, PMFBY crop insurance, or
KCC credit either don't know they qualify or can't navigate eligibility.
• Weather blindness — Without crop-specific, district-level advisories, farmers cannot make
basic decisions about pest treatment, irrigation, or harvest timing.
The government has built much of the infrastructure to solve this — Agmarknet publishes daily mandi
prices for 200+ commodities across 3,000+ mandis, CACP publishes MSP tables, Open-Meteo
Build Blitz 2026 | MandiBuddy Problem Statement | Internal — Confidential
MandiBuddy — Participant Problem Statement | Build Blitz 2026 | Codebenders AI | June 17, 2026
provides district-level weather forecasts. None of it reaches the farmer in a usable, integrated form. You
are building that integration layer.
What You Are Building
MandiBuddy is a full-stack farm market intelligence platform. This is an engineering-heavy build — you
are expected to write a proper frontend, a structured backend with clean APIs, a well-designed
relational database, an analytics layer, and a modular data pipeline. Every layer should be production-
quality in structure, even if scope is limited by time.
The architecture must be modular. Data sources are plug-and-play — the system works with
seeded/mock data today and slots in live APIs tomorrow without rewiring the core.
Core Platform Capabilities
• Mandi Price Intelligence — Query today's modal price for any crop + district combination.
Show MSP gap as a percentage. Flag if price is below MSP.
• Weather Advisory — 3-day forecast with crop-specific risk alerts (frost for wheat, fungal for
rice, drought stress for pulses) for the farmer's district.
• Price Prediction — 7-day forward price trend with a plain-language explanation — uses
historical data patterns, not a black box.
• Government Scheme Eligibility — PM-Kisan and PMFBY eligibility check based on farmer
profile (land holding, crop, district). Return eligibility status and application guidance.
• FPO Directory — Surface the 3 nearest Farmer Producer Organisations for cooperative selling,
with contact info.
• Proactive Alerts — Subscription engine: when a crop's price moves beyond a configured
threshold, trigger an outbound notification to subscribed farmers.
• Admin Dashboard — Facility for mandi administrators or platform operators to view query logs,
active farmers, price trends by district, and scheme uptake analytics.
Farmer Interaction — Flexible by Design
The original design used WhatsApp API for farmer interaction. Given API access constraints in a
hackathon environment, this layer is intentionally open. Pick the approach that lets you build the best
product in 4 hours:
Option A — Web Chat
Build a WhatsApp-style web chat UI in React. Farmer types a query
Interface (Recommended)
(e.g. 'tomato price Nashik'), the system parses intent, queries the
backend, and responds in under 3 seconds — in the correct language.
This is the cleanest demo path and requires no external API
dependencies.
Option B — SMS /
Integrate Twilio SMS or a messaging API if the team is confident with
Messaging API
webhook setup. Farmer texts a number, system responds via SMS.
Fallback to web chat if API registration takes too long.
Build Blitz 2026 | MandiBuddy Problem Statement | Internal — Confidential
MandiBuddy — Participant Problem Statement | Build Blitz 2026 | Codebenders AI | June 17, 2026
Option C — WhatsApp
Use Meta's WhatsApp Cloud API sandbox if the team has pre-
Cloud API
registered a test number. Most powerful demo — but do not let API
setup consume sprint time. Have Option A ready as a fallback.
Option D — Simulated
If external APIs are unavailable, build the full platform backend and
Channel Demo
demonstrate via a controlled web UI that simulates the farmer
messaging experience. A polished simulation with real data flowing
through a clean architecture is far stronger than a broken WhatsApp
integration.
The messaging channel is a delivery layer — not the product. Judges are evaluating
the intelligence engine, the data architecture, and the quality of the response — not
whether it arrived via WhatsApp or a browser.
A well-built web interface with real mandi data, accurate eligibility logic, and clean code will
score higher than a broken WhatsApp integration with mocked data.
Data Sources — Plug-and-Play Architecture
Real-time government APIs can be slow, rate-limited, or unavailable during a hackathon. Build your
data layer with an adapter pattern — each data source is a swappable module. Start with seeded data,
plug in live APIs when ready.
Mandi Prices (Primary) data.gov.in Agmarknet API — free, no key required. Seed 5 crops × 10
districts as a JSON fixture for Sprint 1. Swap to live API fetch in Sprint 3
once the adapter is wired.
Mandi Prices (Fallback) Include a CSV/JSON seed file of 30 days of historical mandi data for 10
crops and 15 districts. This is your guaranteed data source — always
works, always fast.
Weather Data Open-Meteo API — completely free, no API key, no rate limits at
hackathon scale. GET request with lat/lon returns full 7-day forecast. No
excuse not to use the live API.
MSP Data Seed as a static JSON table from CACP's published annual MSP list. 25
major crops. Update once a year in production.
Scheme Eligibility Rule-based engine — no external API needed. Define eligibility criteria
for PM-Kisan and PMFBY as structured business rules in the backend.
Deterministic, testable, fast.
FPO Directory Seed NABARD's FPO list as a PostGIS-queryable table. Nearest-FPO
query uses Haversine distance on district centroids. Swap to live
NABARD API post-hackathon.
Price Prediction scikit-learn linear regression or ARIMA on the seeded 30-day historical
dataset. Train on app start. No external ML API needed — runs entirely
in your backend container.
Required Engineering Architecture
Build Blitz 2026 | MandiBuddy Problem Statement | Internal — Confidential
MandiBuddy — Participant Problem Statement | Build Blitz 2026 | Codebenders AI | June 17, 2026
This is an engineering-heavy problem. You are expected to build all layers properly. A frontend without
a real backend, or a backend without a real database schema, will not score well regardless of how
good the demo looks.
System Architecture — All Layers Required
Layer Technology Responsibility Fallback / Stub
Frontend React + TypeScript Farmer chat UI, admin
Web chat is the primary
dashboard, analytics charts,
demo surface — build it
responsive layout
well
API Gateway FastAPI (Python) or
RESTful endpoints for all
All routes documented in
Express
queries, auth, subscriptions,
README — judges will
admin operations
test endpoints directly
Intelligence Google Gemini Flash Intent classification from
Gemini free tier: 1M
farmer query, multilingual
tokens/day — no cost
response generation,
concerns
eligibility reasoning
Data Pipeline Python / Node.js scripts Agmarknet scraper/adapter,
Seed scripts must be in
MSP seeder, FPO seeder,
/scripts — one command
price normaliser, cache
to seed the full DB
manager
Prediction scikit-learn / statsmodels 7-day price trend model
Linear regression is fine
trained on seeded historical
— explainability matters
data, prediction API endpoint
more than accuracy
Cache Layer Upstash Redis or in-
Price data (15-min TTL),
In-memory dict cache
memory
weather data (1-hr TTL),
acceptable if Redis setup
session state, alert
takes too long
subscriptions
Database PostgreSQL via Supabase Farmer profiles, crop-district
Schema must be clean,
price history, FPO directory,
normalised, and seeded
query logs, alert config
with real-structure data
Analytics Layer SQL views + Chart.js Query volume by district,
Admin dashboard must
price trend visualisation,
show real data — not
scheme uptake dashboard,
hardcoded charts
alert activity log
Deployment Railway + Vercel Backend on Railway,
Live URLs required —
frontend on Vercel,
localhost only is not
Supabase for managed DB
accepted for submission
Database Schema — What We Expect
Your database must be properly normalised with clear table relationships. Here is the minimum
expected schema — extend it as needed:
farmers id, name, phone, district_id, land_hectares, language, created_at
crops id, name_en, name_hi, name_mr, name_te, name_pa, category
districts id, name, state, lat, lon
Build Blitz 2026 | MandiBuddy Problem Statement | Internal — Confidential
MandiBuddy — Participant Problem Statement | Build Blitz 2026 | Codebenders AI | June 17, 2026
mandi_prices id, crop_id, district_id, modal_price, min_price, max_price, msp, date,
source
weather_cache id, district_id, forecast_json, fetched_at, expires_at
fpos id, name, district_id, lat, lon, contact, commodity_focus
alert_subscriptions id, farmer_id, crop_id, threshold_pct, direction (above/below), active
query_logs id, farmer_id, raw_query, intent, crop_id, district_id, response_ms,
channel, created_at
scheme_eligibility id, farmer_id, scheme (pm_kisan/pmfby), eligible, checked_at, reason
Judges will review your schema. Clean normalisation, proper foreign keys, indexed
query columns, and a seeded dataset are all expected.
Include a schema.sql or migration file and a seed.py / seed.js script. One command should
recreate and seed the entire database from scratch.
API Endpoints — Minimum Required
All endpoints must be live on your Railway deployment and tested. Document them in your README.
POST /farmer/register Create farmer profile with district, land holding, language preference
GET /price/:crop/:district Return today's modal price, MSP, MSP gap %, 3-day trend
GET /weather/:district Return 3-day forecast with crop-specific risk alerts
GET
Return 7-day price prediction with confidence and explanation
/predict/:crop/:district
GET /eligibility/:farmer_id Return PM-Kisan and PMFBY eligibility with reason and guidance
GET /fpo/:district Return 3 nearest FPOs with contact and commodity info
POST /alert/subscribe Subscribe farmer to price threshold alerts for a crop
POST /query Main intent router — parse natural language query, return full advisory
bundle
GET /admin/dashboard Query logs, active farmers, price trends, scheme uptake — all real
data
Hackathon Structure & Sprint Plan
Event Parameters
Teams 5 members per team. All 5 must commit code — no passenger seats.
Build Blitz 2026 | MandiBuddy Problem Statement | Internal — Confidential
MandiBuddy — Participant Problem Statement | Build Blitz 2026 | Codebenders AI | June 17, 2026
Duration 4 hours. 3:00 PM – 7:00 PM. Hard stop enforced.
Token Budget 1,000,000 tokens per participant. No top-ups — prompt efficiently.
IDE Constraint Codebenders ambient engineering IDE only. No VS Code, Cursor,
Copilot, or external AI tools.
Repository One shared GitHub / GitLab repo. All 5 members work in parallel.
Submission Screen-recorded video of the running application + GitHub repo link —
due 7:30 PM.
Evaluation Next day. Shortlisted teams may be asked to present in person.
Team Role Assignments — Lock Before 3:00 PM
E1 — Backend Lead FastAPI/Express scaffold, intent router, all core API endpoints, query log,
response composer, middleware (auth, rate limit)
E2 — Data &
Database schema, seed scripts (mandi prices, MSP, FPO, districts),
Intelligence
Agmarknet adapter, price normaliser, Gemini NLU integration, eligibility
rule engine
E3 — Frontend
React + TypeScript — farmer chat UI, language selector, advisory
Engineer
response cards, alert subscription UI, routing and state management
E4 — Analytics &
Price prediction model (scikit-learn/ARIMA), admin dashboard (Chart.js),
Prediction
query log analytics, scheme uptake visualisation, CO₂ / savings tracker
E5 — Integrations &
Weather API integration (Open-Meteo), messaging layer (web chat /
DevOps
SMS / WhatsApp — chosen approach), Redis/cache layer, Railway +
Vercel CI/CD, end-to-end test, README
4-Hour Sprint Plan
Each sprint has one hard deliverable. Do not start the next sprint until the current deliverable is working
and committed to your repo.
Sprint Window Engineering Focus Hard Deliverable
S1 3:00–3:30 Repo scaffold + DB schema live.
Railway URL live. psql connects. All tables
Supabase tables created, seed
seeded. GET /health returns 200.
scripts written and run (mandi
prices × 30 days × 10 districts,
MSP table, FPO directory,
districts). FastAPI/Express
skeleton deployed to Railway.
S2 3:30–4:15 Core intelligence APIs live. Price
GET /price/tomato/nashik returns real modal
lookup, MSP gap calc, Open-
price + MSP gap. GET /weather/nashik
Meteo weather integration,
returns 3-day crop-specific advisory. GET
eligibility rule engine, FPO
/eligibility/:id returns scheme status.
nearest-3 query. All endpoints
Build Blitz 2026 | MandiBuddy Problem Statement | Internal — Confidential
MandiBuddy — Participant Problem Statement | Build Blitz 2026 | Codebenders AI | June 17, 2026
Sprint Window Engineering Focus Hard Deliverable
tested via curl / Postman. Query
log writing to DB.
S3 4:15–5:00 Gemini NLU layer + intent
POST /query with a Hindi or Marathi natural-
router. POST /query accepts
language input returns correct, language-
'tomato price Nashik in Marathi'
matched advisory bundle in under 3
→ classifies intent → calls
seconds.
correct service → returns
bundled multilingual advisory.
Farmer registration flow
complete.
S4 5:00–5:45 Frontend complete. React
End-to-end browser flow: register farmer →
farmer chat UI consuming POST
type 'tomato price Nashik' → receive full
/query. Language selector.
multilingual advisory on screen. Demo-ready.
Advisory response cards (price,
weather, MSP, eligibility, FPO).
Alert subscription UI. Farmer
registration flow in UI.
S5 5:45–6:30 Price prediction model (train on
Admin dashboard live on Vercel with real
seeded 30-day data, expose
data. GET /predict/:crop/:district returns 7-
GET /predict endpoint). Admin
day trend with explanation. Alert
dashboard (Chart.js: query
subscriptions persist in DB.
volume, price trends, scheme
uptake, alert activity). Proactive
alert engine stub with
subscription persistence.
S6 6:30–7:00 Polish, end-to-end test of all
All judge test scenarios pass on live URL.
flows. README with
Screen recording ready. GitHub repo clean
architecture diagram (text-based
with README, seed scripts, and tagged
ok), API docs, setup
commit. Video uploaded by 7:30 PM.
instructions, live URLs. Screen
recording setup tested. Repo
tagged v1.0.0-hackathon.
Judging Panel & Evaluation Criteria