# PROJECT 09 / FULL-STACK AI CAPSTONE

# AI-Powered Wealth & Asset Management: Observability

Build a synthetic investment-portfolio portal where every AI insight can be traced, measured, audited and reviewed.

## Repository Status

The attached Project 09 assessment specifies an AI-powered wealth and asset-management portal. The current repository implements a separate **MarketMind Marketing Knowledge Assistant** with document Q&A and customer-review insights. The sections below preserve the assessment's required Project 09 structure and clearly separate the **required wealth-portal features** from **features already present in this repository**.

```text
React + TypeScript  -->  FastAPI + Pydantic  -->  PostgreSQL
                         |
                         +--> Hosted AI API (Azure OpenAI)
```

**Primary users**

- **Portfolio analyst:** maintain fictional holdings and transactions, view allocation charts, and generate and review AI explanation drafts.
- **Operations / model reviewer:** inspect trace IDs, failed or slow model calls, metrics, alerts, feedback and audit history.

**Safety boundary**

All prices and holdings are synthetic. AI outputs are educational drafts, never live investment instructions. The system must not suggest personalized trades, guaranteed returns or portfolio changes, and it must not provide broker, bank or regulated-advice integration.

## 01 React UI — Portfolio & Observability

| Screen | Required functionality | Visible outcome |
| --- | --- | --- |
| Portfolio overview | Show total fictional portfolio value, holdings, asset-class allocation and concentration by asset. | Charts are calculated from saved holdings and supplied reference prices. |
| Holdings & transactions | Create, edit and remove holdings; record synthetic buy/sell transactions. | Transactions persist, holdings update and negative holdings are blocked. |
| AI insights workspace | Select a portfolio and generate a factual allocation explanation. | Drafts show a run ID, trace ID, source snapshot and review status. |
| Observability dashboard | Show AI run totals, success/error counts, error rate, p95 latency and feedback trends. | Filters for model, status and time update metrics and run lists. |
| Trace & log explorer | Inspect a request by trace ID across API receipt, SQL retrieval, calculation, model inference and validation. | Stage timings, outcomes and safe error details are visible. |
| Reviewer feedback | Record helpful/not helpful, correction notes and whether re-generation is required. | Feedback is linked to the exact AI run. |

### Required end-to-end journeys

**Analyst**

1. Create a synthetic portfolio.
2. Update holdings or record buy/sell transactions.
3. Request an allocation explanation.
4. Inspect the grounded draft and source snapshot.

**Reviewer**

1. Open a run from the observability dashboard.
2. Inspect its trace stages.
3. Record helpful/not helpful feedback and an optional correction.

**Operator**

1. Simulate an AI timeout or quota failure.
2. Verify that a failed run and safe error log are retained.
3. Verify that portfolio CRUD remains available.

### UI acceptance checks

- Clearly display loading, success, model-unavailable and empty-data states.
- Never expose provider credentials or secrets in browser code.
- Link every AI insight to its trace detail.
- Link an error metric to a filtered run list.
- State that results are educational drafts based on test data.
- The UI must expose trace ID, model name, duration, status and reviewer rating for each generated insight.

### Current repository UI

The React application currently provides:

- A document knowledge-chat page with persistent conversations.
- Streaming answers with document, page, section and excerpt citations.
- Conversation creation, loading and deletion.
- Backend health polling and loading/error states.
- A Customer Reviews page with product statistics, sales charts, filters, pagination and CSV export.
- An AI review-insights report for sentiment, demand, seasonality and marketing opportunities.
- Brand checking and copywriter screens.

## 02 FastAPI — Business APIs & Telemetry

FastAPI is the only application layer permitted to call the hosted model, perform financial calculations and handle credentials.

### Required portfolio routes

| Method and route | Required behavior |
| --- | --- |
| `GET /portfolios` | List fictional portfolios. |
| `POST /portfolios` | Create and validate a fictional portfolio. |
| `GET /portfolios/{id}/holdings` | Return holdings, allocated values and asset weights. |
| `POST /portfolios/{id}/transactions` | Record a simulated transaction and update persisted holdings. |
| `POST /portfolios/{id}/insights` | Retrieve the portfolio snapshot, call hosted AI, validate the result and store an AI run. |
| `GET /insights/{run_id}` | Return the draft, source timestamp, status and trace ID. |
| `POST /insights/{run_id}/feedback` | Save a reviewer rating and optional correction note. |
| `GET /observability/runs` | List AI runs with model, status, duration, timestamp and trace ID. |
| `GET /observability/metrics` | Return totals, failures, error rate and p95 latency. |
| `GET /observability/runs/{run_id}` | Return safe stage-level events for one correlated request. |

All request and response bodies use Pydantic models. Portfolio arithmetic is server-side and cannot be delegated to the model.

### Mandatory observability instrumentation

- Generate or propagate a trace ID for every insight request.
- Create spans for HTTP/API validation, SQL retrieval, deterministic calculation, AI inference and Pydantic output validation.
- Use the same trace ID for the HTTP request, AI run record and trace events.
- Write timestamped JSON structured logs containing request/run ID, stage, status, duration and a safe error category.
- Never log API keys, raw personal identifiers or complete sensitive prompts.
- Calculate total calls, success/failure rate, p95 latency and feedback counts from persisted run records.
- Preserve failed runs for investigation.
- Isolate provider timeout, quota, malformed-output and database errors so an AI failure cannot corrupt portfolio data.

### Current repository API

The FastAPI application currently exposes:

- `GET /health`
- `POST /qa/ask`
- `POST /qa/ask/stream`
- `GET /qa/documents`
- Conversation list, create, get and delete routes.
- Reviews overview, products, filtering, CSV export and live-review simulation routes.
- Review insight generate/latest routes.
- Brand-check and copywriter routes.

Azure OpenAI credentials are read from server-side environment variables. The React application never receives provider credentials.

## 03 PostgreSQL — Portfolio & Audit Data

### Required normalized tables

| Table | Minimum required columns and relationships |
| --- | --- |
| `portfolios` | `portfolio_id`, `owner_code`, `portfolio_name`, `base_currency`, `created_at` |
| `assets` | `asset_id`, `symbol`, `asset_name`, `asset_class`, `synthetic_reference_price` |
| `holdings` | `holding_id`, `portfolio_id` FK, `asset_id` FK, `units`, `updated_at` |
| `transactions` | `txn_id`, `portfolio_id` FK, `asset_id` FK, `txn_type`, `units`, `unit_price`, `occurred_at` |
| `ai_runs` | `run_id`, `portfolio_id` FK, `trace_id`, `model_id`, `prompt_version`, `status`, `latency_ms`, `error_type`, `created_at` |
| `trace_events` | `event_id`, `run_id` FK, `span_name`, `started_at`, `duration_ms`, `status` |
| `ai_feedback` | `feedback_id`, `run_id` FK, `helpful`, `reviewer_comment`, `reviewed_at` |
| `audit_events` | `audit_id`, `actor_code`, `entity_type`, `entity_id`, `action`, `created_at` |

### Integrity and data rules

- Use primary and foreign keys.
- Constrain transaction types to buy/sell.
- Block negative holdings after a simulated sale.
- Keep portfolio, AI-run, trace and feedback records separate.
- Preserve failed AI runs.
- Store consistent timezone-aware timestamps.
- Use one trace ID to correlate execution metadata and trace events.
- Do not store API keys or regulated-account identifiers.

### Demonstration SQL

**Portfolio allocation JOIN and aggregation**

```sql
SELECT
    a.asset_class,
    SUM(h.units * a.synthetic_reference_price) AS allocated_value
FROM holdings h
JOIN assets a ON a.asset_id = h.asset_id
WHERE h.portfolio_id = :portfolio_id
GROUP BY a.asset_class
ORDER BY allocated_value DESC;
```

**Error-rate and latency aggregation**

```sql
SELECT
    model_id,
    status,
    COUNT(*) AS run_count,
    AVG(latency_ms) AS average_latency_ms,
    PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY latency_ms)
        AS p95_latency_ms
FROM ai_runs
GROUP BY model_id, status
ORDER BY model_id, status;
```

**Trace and feedback JOIN**

```sql
SELECT
    r.run_id,
    r.trace_id,
    r.status,
    r.latency_ms,
    r.error_type,
    f.helpful,
    f.reviewer_comment
FROM ai_runs r
LEFT JOIN ai_feedback f ON f.run_id = r.run_id
ORDER BY r.created_at DESC;
```

### Seed data

The assessment demo should contain at least:

- 2 fictional portfolios
- 10 synthetic assets
- 16 transactions
- 15 AI runs, including failures
- 5 feedback entries

Seed telemetry may be used while the dashboard is first demonstrated.

### Current repository database

The existing PostgreSQL models include:

- `documents`, `chunks`
- `conversations`, `messages`, `query_logs`
- `products`, `reviews`, `product_sales`, `review_insights`

SQLAlchemy is the ORM and PostgreSQL is the system of record. FAISS holds retrievable document embeddings; PostgreSQL stores document metadata, chunks, chat history and the reviews dataset.

## 04 AI Intelligence — Explainable, Measurable

### Required AI workflow

1. **Retrieve:** read only the selected synthetic portfolio, holdings and saved reference prices.
2. **Calculate:** deterministically calculate total value, asset-class weights and largest holding.
3. **Generate:** ask the hosted LLM to explain allocation and concentration in neutral, educational language.
4. **Validate:** check structured fields with Pydantic and fail unsupported or empty outputs.
5. **Observe:** record model, trace ID, timings, status, error category and token usage when exposed.
6. **Review:** save helpful/not helpful feedback and corrections without changing portfolio positions.

### Minimum structured output

```json
{
  "portfolio_summary": "Two to four factual sentences about the computed holdings and allocations.",
  "largest_exposures": ["Concentration supported by the supplied snapshot"],
  "data_limitations": ["Absence or staleness of available synthetic information"],
  "review_status": "DRAFT"
}
```

`review_status` is set to `DRAFT`; only a human review workflow may mark an insight reviewed or approved.

### Prompt grounding

- The model explains only values supplied by PostgreSQL and calculated server-side.
- It must identify stale or missing price information.
- It must not invent live prices or unsupported holdings.
- It must not use account numbers or other real customer data.
- Output citations or source snapshot references must correspond to the selected portfolio snapshot.

### Observability targets

- Create one top-level insight span and child spans for database read, computation, model inference and output validation.
- Return p95 latency, run count, error rate and the latest ten runs.
- Capture token totals only when the provider exposes them.
- Raise a warning when 3 of the last 10 calls fail or when a call exceeds 5 seconds.
- Compare low-rated runs with trace details and record a concrete improvement from evidence.

### Current repository AI behaviour

The existing application:

- Retrieves relevant passages from FAISS and recent conversation history.
- Sends retrieved passages to Azure OpenAI for grounded chat answers.
- Returns `[n]` citations linked to document, page, section and excerpt.
- Falls back to the top retrieved passage or a not-found response when Azure OpenAI is unavailable.
- Rewrites follow-up questions into standalone searches.
- Classifies customer reviews with Azure OpenAI.
- Computes deterministic product, sentiment, demand, growth and seasonality statistics in Python.
- Validates generated marketing insight content against stored product names and evidence.
- Saves generated review insights in PostgreSQL.

## 05 AI Connection & Observability Setup

Choose exactly one hosted-model option for a submitted Project 09 implementation.

### Option A — Free-tier hosted AI API

Examples include a Gemini Developer API or Groq model, subject to current entitlement and quota.

Requirements:

- Store the provider key only on FastAPI.
- Send only synthetic portfolio data.
- Document provider and model names.
- Record timeout, quota and malformed-response failures while retaining the trace ID.
- Use provider SDK or direct HTTP integration.

### Option B — Existing Azure OpenAI or Microsoft Foundry deployment

Requirements:

- Configure the real inference endpoint.
- Use the exact deployment name.
- Load the permitted key or authentication on FastAPI only.
- Map provider-specific timeout, quota and response errors to common trace/error fields.
- Do not create a paid deployment unnecessarily.

### Observability setup

- Use OpenTelemetry tracing for API and AI spans.
- Export traces to a local console or a permitted hosted observability view.
- Write JSONL or equivalent structured logs.
- Persist AI run summaries, trace events and feedback in PostgreSQL.
- LangChain may be used for prompt templates, chains or callbacks when it adds value.
- Direct hosted-model SDK calls are acceptable if stage coverage is complete.
- Provide `.env.example` only.
- Redact secrets and source holdings from logs.

### Current repository setup

The existing project uses Azure OpenAI through `backend/services/azure_openai.py`. It supports server-side chat and embedding deployments, a local FAISS index and PostgreSQL persistence.

```env
DATABASE_URL=postgresql+psycopg://postgres:<password>@localhost:5432/knowledge_assistant
TEST_DATABASE_URL=postgresql+psycopg://postgres:<password>@localhost:5432/knowledge_assistant_test
AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_API_KEY=
AZURE_OPENAI_CHAT_DEPLOYMENT=
AZURE_OPENAI_EMBEDDING_DEPLOYMENT=
LLM_PROVIDER=auto
EMBEDDING_PROVIDER=auto
LOG_LEVEL=INFO
```

Use `.env.example` as the template. Never commit a populated `.env` file or provider key.

## 06 Validation, Submission & Evaluation

### Required validation scenarios

| Scenario | Expected evidence |
| --- | --- |
| Portfolio CRUD | React creates and edits a fictional portfolio and holdings; the chart updates from PostgreSQL. |
| Correct arithmetic | Asset weights from Python/SQL reconcile with stored test values. |
| Successful AI explanation | Draft contains source-grounded facts, model name, run ID and trace ID. |
| Trace drilldown | API, DB, calculation, AI inference and validation stages appear for one request. |
| Slow model call | Latency metric rises and the slow-call warning appears. |
| Provider failure | Failed run, safe error log and alert remain visible. |
| Metrics dashboard | Run totals, error rate and p95 latency reconcile with stored records. |
| Feedback loop | Reviewer rating is linked to the original run and visible in the dashboard. |
| Security and persistence | No credentials in UI or logs; data survives restart. |

### Submission deliverables

- React and FastAPI source code
- `.env.example`
- Setup instructions
- Documented API routes
- PostgreSQL migrations or schema
- Synthetic seed data
- SQL query demonstrations
- One hosted-AI configuration
- LangChain or direct-SDK usage details
- OpenTelemetry trace evidence
- Structured log samples
- Observability dashboard screenshots
- Reviewer feedback records
- README architecture diagram
- pytest results
- Live end-to-end demo, including one provider failure

### Evaluation emphasis

| Assessment area | Weight |
| --- | ---: |
| Observability: traces, logs, metrics, alerts and feedback loop | 40% |
| Three-layer application: React, FastAPI and PostgreSQL | 30% |
| Grounded hosted-AI explanation and structured output | 15% |
| Security, human oversight, tests and documentation | 15% |

Scope control: use static synthetic prices and fictional portfolios. Do not add live market feeds, broker execution, bank connectivity, algorithmic trading or production monitoring infrastructure.
