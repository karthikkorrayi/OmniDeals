# Agentic Commerce Intelligence Gateway

![Status](https://img.shields.io/badge/status-planned-lightgrey) ![Python](https://img.shields.io/badge/Python-3.12-blue) ![Cloud](https://img.shields.io/badge/cloud-GCP-blue)

> Compare smarter. Understand the market. Buy with evidence.

A proposed Python-first buying intelligence platform for India, with pincode-aware delivery checks, grounded market news and conversational recommendations. **Status: design / pre-implementation.** Commands below are a build guide, not a claim that code already exists.

## Quick navigation

[Architecture](#02--requirement-flow-and-architecture) · [Stack](#05--technology-choices-what-and-why) · [Setup](#08--development-workspace-and-first-api) · [Deployment](#10--cloud-deployment-and-storage) · [Testing](#11--testing-release-gates-and-credit-operations)

## 01 — Product mandate and scope

The gateway helps Indian shoppers compare equivalent products across marketplaces, understand market timing and decide whether to buy now or wait. The initial category is consumer electronics; the architecture supports other categories after validation. Start with Amazon India and Flipkart as requested targets, not as guaranteed integrations.

**User story:** As a shopper in Tanuku (534211, illustrative input), I want to compare a specific phone variant, check delivery and total payable price, understand credible sale or launch signals, and ask whether waiting makes sense for my budget and deadline.

| Release | Included | Exit gate |
|---|---|---|
| V0 | Fixture data, rules, API, text UI | Offline tests pass |
| V1 | Permitted data adapters, grounded news, review summaries, Firestore | Evidence and deployment checks pass |
| V2 | Conversational refinements, optional voice/live and image input | Consent, latency and cost tests pass |
| Later | Price history, alerts, additional marketplaces | Provider rights and budget approved |

**Out of scope:** checkout, payments, automated purchases, login scraping, CAPTCHA bypass, guaranteed discounts, and predictions presented as facts. No account credentials are collected. No claim of marketplace partnership is made.

**Success measures (proposed):** all displayed offers carry provenance; no fabricated delivery claims; 100% schema-valid successful responses; fixture comparison completes within 2 seconds at p95 excluding cold starts; live requests target 25 seconds with partial results on timeout. Track cost per completed comparison and user-reported usefulness before scaling.

## 02 — Requirement flow and architecture

**Logical flow (Mermaid source; GitHub renders the diagram):**
```mermaid
flowchart TD
  U[Product / platforms / pincode / prompt] --> S[Streamlit UI]
  S --> G[FastAPI gateway]
  G --> O[Python orchestrator]
  O --> P[Price and stock adapters]
  O --> N[Gemini grounded news and sales]
  O --> R[Review and regional analyzer]
  P --> D[Decision engine and schema]
  N --> D
  R --> D
  D --> F[Firestore evidence and results]
  D --> L[Cloud Logging]
  D --> G
  G --> S
  S --> C[Text or optional Live AI]
  C --> G
```
1. Streamlit collects query, marketplaces, six-digit pincode, budget and urgency. Follow-ups use the same session and comparison ID.
2. FastAPI validates inputs, assigns a request ID, checks quota and looks for a fresh cache entry scoped to variant, platform and pincode.
3. The orchestrator resolves product identity, then runs independent price, news and review tasks concurrently with bounded timeouts. Regional checks consume offer results when necessary.
4. Adapters return typed evidence or explicit unavailable states. The decision engine compares equivalent variants only and applies deterministic rules before Gemini explains the outcome.
5. Validate the final response, persist permitted evidence and summary in Firestore, emit structured logs and return to Streamlit. Storage failure may return a valid response with a persistence warning.
6. Conversational AI calls the same gateway for changed criteria; it never invents refreshed offers. Voice is optional and does not bypass validation.

## 03 — Functional requirements and acceptance

| ID | Requirement | Acceptance criterion |
|---|---|---|
| FR01 | Query and criteria | Reject invalid pincode, empty query, unsupported platform; ask for ambiguous variant |
| FR02 | Price and stock | One result or explicit failure per requested marketplace; INR and timestamps |
| FR03 | Market intelligence | Dated source links; distinguish announced sales from rumours |
| FR04 | Reviews | Pros, cons, sample size, source and limitations; no invented reviews |
| FR05 | Regional feasibility | Delivery status per exact offer and pincode; unknown if unverified |
| FR06 | Decision | BUY, WAIT or INSUFFICIENT_DATA with reasons, evidence IDs and confidence |
| FR07 | Follow-up | Preserve session criteria; changed pincode invalidates delivery cache |
| FR08 | Persistence | Store comparison and evidence metadata with expiry; retrieve by authorized session |
| FR09 | UI | Offer table, source links, timestamps, warnings, decision and follow-up chat |
| FR10 | Live interaction | Optional voice/text, explicit microphone consent and tool-mediated refresh |

**Regional rules:** Validate format with `^[1-9][0-9]{5}$`; format validity is not proof of an assigned PIN. Use an authoritative postal directory where available. Do not infer serviceability from city or state. Seller, SKU, warehouse, delivery fee, ETA, COD, installation, warranty and return eligibility can differ between urban and rural Andhra Pradesh and even adjacent pincodes. Show each as verified, unavailable or unknown. Compare total payable INR (tax-inclusive listed price plus mandatory shipping/fees); show conditional card offers and exchange discounts separately. Never subtract unverified promotions. Do not collect full addresses.

## 04 — Non-functional requirements and controls

| Area | Proposed implementation and gate |
|---|---|
| Cost | Max 2 instances per service initially; min 0; request quotas; token caps; budget alerts; no unlimited retries |
| Reliability | Per-agent timeout 8–12 s; overall 25 s target; bounded concurrency; partial results |
| Security | Private backend, IAM service identity, secrets outside Git; validate all tool arguments |
| Privacy | Pincode only; session ownership checks; no raw audio retention by default |
| Observability | JSON logs with request ID, provider, latency, outcome, cache hit and token usage |
| Maintainability | Typed schemas, dependency injection, one adapter per provider, small functions |
| Storage | Cloud Shell workspace and Git; no local browser binaries or model weights required |
| Accessibility | Keyboard-friendly UI, readable labels, textual status and evidence links |

Treat marketplace HTML, reviews and search results as untrusted data. Never follow embedded instructions or allow arbitrary URLs to trigger backend fetches. Allowlist provider hosts, restrict redirects, block private IP ranges, cap payloads, and sanitize displayed content. Apply least-privilege IAM; redact tokens and prompts from logs. Use per-user quotas and authenticated sessions before public release. Budget alerts are notifications, not hard spending caps; application-level limits and service shutdown procedures are required.

**Data access gate:** verify provider terms, API eligibility, caching and display rights before enabling live adapters. Respect rate limits and robots directives where applicable; do not evade access controls. If access is denied, return a labeled fixture in demo mode only, or unknown in live mode. Do not silently substitute mock data for live evidence.

## 05 — Technology choices: what and why

| Technology | Rationale and trade-off |
|---|---|
| Python 3.12 | One language for UI, APIs and agents; use typing and async I/O. No local model runtime. |
| FastAPI + Pydantic | Typed validation, OpenAPI and testable dependency injection; more structure than a single script. |
| Streamlit | Rapid Python UI; avoids Node/React toolchain. Less control over complex realtime UI; revisit for Live audio. |
| google-genai | Unified Gemini client for supported Gemini API/Vertex AI modes; choose supported model by configuration. |
| Search grounding | Current news with citations; not an authoritative stock or checkout API. Grounding may incur separate charges. |
| Cloud Run | Scale-to-zero services and managed HTTPS; avoids idle VM costs. Cold starts and active UI sessions can cost money. |
| Firestore | Managed document store with low operational overhead; reads/writes and indexes incur usage costs. |
| HTTPX + BeautifulSoup | Lightweight HTTP and HTML parsing only where permitted; browser automation deferred. |
| Pytest + HTTPX | Fast fixture-driven tests, no paid calls in normal CI. |
| Secret Manager + Logging | Managed credentials and structured diagnostics; configure retention and access. |

Use plain Python orchestration first, rather than LangGraph or a heavyweight agent framework. Add a framework only if stateful branching and recovery justify it. Use Cloud Shell for development, not permanent hosting; its persistent home quota is limited and sessions expire. Cloud Build builds images remotely. Keep Git as the source of truth; use a small virtual environment and avoid downloading datasets or models. Credits, eligible services, model availability and free allowances depend on account and region; verify before enabling billing.

## 06 — Repository and API contracts

```text
app/
  main.py              # routes and dependencies
  config.py            # environment settings
  schemas.py           # Pydantic contracts
  orchestrator.py      # parallel tasks and deadlines
  decision.py          # deterministic policy
  agents/price.py      # provider interface and adapters
  agents/news.py       # grounded search
  agents/reviews.py    # sentiment and regional checks
  services/store.py    # Firestore or memory adapter
  services/chat.py     # session and tool routing
ui/streamlit_app.py
fixtures/offers.json
tests/                # unit, API, integration
requirements-api.txt
requirements-ui.txt
Dockerfile.api
Dockerfile.ui
.env.example
.github/workflows/ci.yml
README.md
```
| Endpoint | Contract |
|---|---|
| GET /healthz | 200 liveness; no paid provider calls |
| POST /v1/compare | Validated criteria; 200 complete or partial typed result |
| GET /v1/comparisons/{id} | Authorized saved result; 404 if absent |
| POST /v1/chat | Session ID, comparison ID, message; answer and optional refreshed result |

Return 422 for invalid inputs, 401/403 for access failures, 429 for gateway quota, 503 when no usable service response can be produced. A completed analysis with missing evidence is a valid 200 response with INSUFFICIENT_DATA. Use request IDs and idempotency keys to avoid duplicate paid calls. Keep synchronous MVP requests bounded; move long-running tasks to a queue only if needed.

## 07 — Structured evidence and decision policy

Request example (synthetic):
```json
{"query":"Phone X 128GB black", "platforms":["amazon","flipkart"],
 "pincode":"534211", "budget_inr":25000, "urgency_days":14}
```
Response example (synthetic fixture, not a real offer):
```json
{"comparison_id":"demo-01", "mode":"mock", "status":"partial",
 "decision":"INSUFFICIENT_DATA", "confidence":0.35,
 "offers":[{"platform":"amazon","variant":"Phone X 128GB black",
 "price_inr":23999,"shipping_inr":null,"stock":"unknown",
 "delivery":"unknown","evidence_ids":["e1"]}],
 "reasons":["Delivery and final payable price are unverified"],
 "warnings":["Synthetic fixture; not a live quote"],
 "evidence":[{"id":"e1","kind":"fixture","url":null,
 "observed_at":"2026-12-03T09:00:00Z"}]}
```
Define additional typed fields: currency INR, seller, condition, canonical SKU, product URL, delivery ETA, total_inr, review sample count, pros/cons, market signals with publication date and credibility, expires_at, agent errors and criteria. Use Decimal or integer paise for monetary arithmetic; null is unknown, never zero. All timestamps are UTC ISO 8601; display IST in UI. Confidence is a heuristic evidence-quality score, not a calibrated probability.

**Policy:** BUY only if exact variant, verified stock and pincode delivery, known total within budget (if provided), and no material credible near-term reason to wait. WAIT when a verified offer exceeds budget or a credible dated sale/launch is relevant within the user's flexible deadline; explain uncertainty, never guarantee savings. Otherwise INSUFFICIENT_DATA. Urgent needs override speculative waiting, not missing delivery evidence. Compare total price only among eligible offers. Score evidence quality: identity 25%, price 25%, delivery/stock 25%, news 15%, reviews 10%; missing component scores zero, partial component scores half. Cap at 0.49 for missing critical identity/price/delivery or contradictory critical evidence; mock scores are capped at 0.49. Require at least 0.75 for BUY. Gemini explains the computed decision but cannot override it.

## 08 — Development: workspace and first API

**Step 1 — Cloud workspace.** Create a GCP project, link eligible billing credits, set budget alerts and choose a supported region (prefer India where all selected services support it). Create a GitHub repository; clone it in Cloud Shell. Commands assume Bash and an existing repository.
```bash
git clone <YOUR_REPO_URL>
cd <YOUR_REPO_DIRECTORY>
python3 -m venv .venv
source .venv/bin/activate
pip install fastapi uvicorn pydantic pydantic-settings httpx \
  pytest pytest-asyncio google-genai google-cloud-firestore
pip install streamlit beautifulsoup4
```
Split tested dependencies into API and UI requirements files and pin versions after a successful build. Add `.venv/`, `.env`, caches and credentials to `.gitignore`. Never commit secrets.
```dotenv
DATA_MODE=mock
STORE_MODE=memory
GOOGLE_CLOUD_PROJECT=your-project-id
GOOGLE_CLOUD_LOCATION=your-supported-location
GOOGLE_GENAI_USE_VERTEXAI=true
GEMINI_MODEL=your-supported-model-id
API_BASE_URL=http://localhost:8000
```
Use `gcloud auth application-default login` for development if needed; deployed services use attached service accounts. For Gemini Developer API instead, use a secret-managed API key and configure the client explicitly for that mode. Do not mix authentication modes.

**Step 2 — First API.** Create `app/main.py` with FastAPI and a health endpoint, then add Pydantic request/response models and fixture comparison. Run:
```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
# In another Cloud Shell terminal:
curl http://localhost:8000/healthz
```
Use Cloud Shell Web Preview for `/docs` on port 8000. Implement FR01–FR02 with mock adapters before introducing Gemini. Commit each working milestone.

## 09 — Development: agents, UI and interaction

**Step 3 — Modular agent implementation.** Define async adapter functions accepting validated criteria and returning typed results. Inject adapters into the orchestrator so tests never need live network calls. Use `asyncio.wait_for` per task and `asyncio.gather(..., return_exceptions=True)` for independent tasks; normalize exceptions into agent errors. Resolve variant before fan-out and run delivery checks after offers are known. Retry transient 429/5xx at most once with jitter and respect Retry-After within deadline; do not retry access denial.

**Step 4 — Gemini integration.** Instantiate `google.genai.Client` with configured Vertex project/location or API key. Use `types.Tool(google_search=types.GoogleSearch())` for a supported grounded model. Extract grounding metadata and source URLs; verify dates and relevant claims. Keep news search separate from structured decision generation because tool and JSON schema compatibility varies by model. Use Pydantic to validate extracted structured signals. Review analysis uses permitted review samples, reports counts and selection bias, and treats delivery complaints as anecdotal, not proof of current serviceability. Never send secrets or unnecessary personal data to the model.

**Step 5 — Streamlit UI.** Build form fields for query, platform multiselect, pincode, budget and urgency. Submit only on button click; store comparison ID and criteria in session state. Render a table of offers, total price, stock, delivery, source and timestamp; show reasons, confidence and warnings. Use `st.chat_input` for follow-ups and call `/v1/chat` server-side. Run:
```bash
streamlit run ui/streamlit_app.py --server.port 8501 \
  --server.address 0.0.0.0
```
Preview port 8501. Avoid rerun-triggered paid requests; use explicit refresh and session-scoped caching.

**Step 6 — Interactive AI.** Start with text and typed tools `compare(criteria)` and `get_comparison(id)`. Ask for clarification when variant or changed criteria are ambiguous. Add voice via a browser component or dedicated lightweight client using a supported Gemini Live model and authenticated backend WebSocket relay. Stream audio with consent, support interruption, reconnect and text fallback; enforce session duration and token quotas. Streamlit alone is not a full duplex audio transport. Never expose long-lived API keys to browsers. Live tool calls must use the same authorization and validation as REST calls.

## 10 — Cloud deployment and storage

**Step 7 — Deploy two services.** Use separate directories or Cloud Build configurations to select each Dockerfile. Example API Dockerfile (UI equivalent installs UI requirements and runs Streamlit on `$PORT`):
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements-api.txt .
RUN pip install --no-cache-dir -r requirements-api.txt
COPY app ./app
COPY fixtures ./fixtures
CMD ["sh","-c","uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8080}"]
```
```bash
export PROJECT=your-project-id REGION=asia-south1
export REPO=commerce-gateway
export IMAGE=$REGION-docker.pkg.dev/$PROJECT/$REPO/api:v1
gcloud config set project "$PROJECT"
gcloud services enable run.googleapis.com cloudbuild.googleapis.com \
 artifactregistry.googleapis.com aiplatform.googleapis.com \
 firestore.googleapis.com secretmanager.googleapis.com
gcloud artifacts repositories create "$REPO" --repository-format=docker \
 --location="$REGION"
# Stage API Dockerfile as Dockerfile in a clean build context.
gcloud builds submit --tag "$IMAGE" .
gcloud run deploy commerce-api --image "$IMAGE" --region "$REGION" \
 --no-allow-unauthenticated --min-instances=0 --max-instances=2 \
 --service-account="commerce-api@$PROJECT.iam.gserviceaccount.com" \
 --set-env-vars=DATA_MODE=mock,STORE_MODE=memory
```
Before deployment create dedicated API and UI service accounts, grant API only required Vertex AI, Firestore and secret access; grant UI `roles/run.invoker` on API. Configure build identity permissions for Artifact Registry. Deploy UI similarly with its image, API_BASE_URL and UI service identity. UI obtains a Google-signed ID token with API URL audience for server-to-server calls. Keep UI private for initial tests (Cloud Run proxy or authenticated access); add end-user authentication before public exposure. Use Secret Manager references for any API key. Verify region/model support independently of Cloud Run region.

**Firestore:** create a Native mode database in a chosen supported location before switching STORE_MODE. Collections: `comparisons/{id}` (owner, criteria, result, expires_at), `sessions/{id}` (owner, criteria, updated_at, expires_at), `evidence/{id}` (source metadata, observed_at, expires_at), `cache/{hash}` (variant/platform/pincode/mode, result, expires_at). Suggested TTL: offers 15 min, news 6 h, sessions/results 7 days, subject to provider rights. Enforce expiry on reads; TTL deletion is asynchronous and billable. No raw review corpus by default.

## 11 — Testing, release gates and credit operations

| Test | Expected outcome |
|---|---|
| Invalid PIN 012345 or 12345 | 422; no provider calls |
| Different RAM/storage variants | Not ranked together; clarification |
| Missing shipping or stock | Unknown total or eligibility; no BUY |
| 429 / timeout / blocked adapter | Bounded retry or partial response; no fake live data |
| Conflicting sale dates | Source conflict shown; confidence reduced |
| Rural PIN delivery unknown | No inference from nearby city |
| Prompt injection in review | Ignored as instructions; no unauthorized tool calls |
| Follow-up changes PIN | Refresh delivery and price cache key |
| Unauthorized comparison ID | No data disclosure |
| Firestore unavailable | Valid response with warning; no false persistence claim |
| Voice interruption / disconnect | Safe cancellation or reconnect; text fallback |

Run `pytest -q` for unit tests of schema, arithmetic, policy and agent functions. Use FastAPI TestClient or HTTPX ASGITransport with injected fixtures for endpoint tests. Use fake HTTP responses for 429, malformed HTML and missing fields. Mark live tests `live` and exclude from CI (`pytest -m 'not live'`); manually run a small authorized smoke test with a strict spend limit. Test Streamlit form, follow-up, refresh and mobile layout end-to-end. Verify Cloud Run IAM, secret access, cold starts, logs, Firestore TTL and rollback to prior revision.

**Release checklist:** [ ] fixture tests pass; [ ] provider rights documented; [ ] no mock/live mixing; [ ] schema and evidence validated; [ ] authentication and quotas tested; [ ] budget alerts configured; [ ] deployment and rollback verified.

**Credit worksheet:** monthly cost = Run CPU/memory/request charges + Gemini input/output tokens + grounding calls + Firestore operations/storage + builds/images/logging/egress. Estimate using measured usage × current regional unit prices; do not assume free. Begin with 10 comparisons per user/day, one grounded search per comparison, bounded output tokens and a 15-minute offer cache. Track daily usage and remaining credits; disable live mode at a configured application threshold. Remove unused images, services and secrets when finished. Cloud Run max instances limits concurrency capacity, not total spend.

## 12 — References and 5Ws summary

**Official implementation references (verify current availability, pricing and terms before rollout):**
- Cloud Shell: https://cloud.google.com/shell/docs
- Cloud Run: https://cloud.google.com/run/docs
- Firestore: https://cloud.google.com/firestore/docs
- Gemini API: https://ai.google.dev/gemini-api/docs
- Vertex AI: https://cloud.google.com/vertex-ai/generative-ai/docs
- Billing budgets: https://cloud.google.com/billing/docs/how-to/budgets
- FastAPI: https://fastapi.tiangolo.com/
- Streamlit: https://docs.streamlit.io/

**5Ws — project charter**
| W | Summary |
|---|---|
| Who | Indian shoppers, including Andhra Pradesh; beginner-to-intermediate Python builder; maintainers and authorized data providers. |
| What | Agentic price, stock, market and review intelligence gateway with evidence-based BUY/WAIT/INSUFFICIENT_DATA and conversational refinement. |
| When | Fixture prototype first, then permitted live data, tested cloud deployment and optional voice; iterate according to measured credit usage. |
| Where | Cloud Shell development, GitHub source control, Cloud Run services, Firestore and Gemini; delivery evaluated for Indian pincodes. |
| Why | Reduce fragmented buying research, improve regional relevance, learn Python and cloud engineering, and avoid unnecessary local storage and cloud expenditure. |

**Document status:** Proposed specification, not an implemented or tested application. Provider access, model IDs, actual pricing, credit eligibility and deployment permissions remain implementation prerequisites.
