# MarketMind / Marketing Knowledge Assistant

## Project Overview

MarketMind is a full-stack marketing intelligence application for Honeycrumb Bakehouse, a fictional bakery and dessert brand.

It gives marketing employees one place to:

- Ask questions about approved marketing PDFs and receive cited answers.
- Continue chat conversations with follow-up-question context.
- Explore products, customer reviews, sentiment and sales.
- Run an AI analysis of customer demand and seasonal opportunities.
- Check draft marketing copy against brand rules and guidelines.
- Generate campaign copy using verified customer quotations.
- Export filtered customer reviews for further analysis.

The application combines retrieval, hosted AI generation, deterministic analytics and PostgreSQL persistence.

**Technology stack**

| Layer | Technology |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, Lucide React |
| Backend | Python, FastAPI, Pydantic |
| Database | PostgreSQL 16, SQLAlchemy 2, psycopg |
| Retrieval | FAISS, fastembed or deterministic hash embeddings |
| AI | Azure OpenAI / Microsoft Foundry |
| Document processing | PyMuPDF |
| Optional UI | Streamlit |
| Deployment | Docker Compose |

```text
React / Streamlit
       |
       v
FastAPI routes
       |
       +--> FAISS retrieval
       +--> PyMuPDF document index
       +--> Azure OpenAI
       +--> SQLAlchemy
               |
               v
          PostgreSQL
```

---

## 01 React UI — Features and Screens

### Knowledge Chat

Available at `/`.

- Creates and opens persistent chat conversations.
- Sends questions to FastAPI.
- Streams assistant output with newline-delimited JSON events.
- Displays loading, online, offline and stopped-response states.
- Shows indexed source cards with document name, page, section and excerpt.
- Rewrites a follow-up question into a standalone search when Azure OpenAI is configured.
- Stores user and assistant messages and their sources in PostgreSQL.

The chat UI is backed by:

- `POST /qa/ask/stream`
- `POST /qa/ask`
- `GET /qa/documents`
- `GET /conversations`
- `POST /conversations`
- `GET /conversations/{id}`
- `DELETE /conversations/{id}`

### Customer Reviews

Available at `/reviews`.

- Displays the dataset overview, period and AI configuration status.
- Lists 17 catalogue products with category, price and seasonal availability.
- Shows average rating, positive/neutral/negative sentiment and 12-month demand.
- Shows year-over-year growth, seasonality and December sales share.
- Displays a monthly sales chart for each product.
- Filters reviews by product, sentiment, rating, text/customer/city, date and sort order.
- Supports pagination and CSV export of filtered reviews.
- Can simulate new reviews for demonstrations.
- Runs and displays the latest saved AI review report.

The reviews dataset is synthetic or generated from project seed data. It is not a real customer-review export.

### Brand Check

Available at `/brand-check`.

- Checks copy by channel: social, email, website, menu or other.
- Applies deterministic hard rules for:
  - Banned words
  - Social emoji and hashtag limits
  - Email subject length and subject emojis
  - Website headline length
  - Approved colours
  - Approved brand tagline
- Performs an Azure OpenAI review of tone, voice and style.
- Uses all brand-guideline passages plus relevant passages from other marketing documents.
- Removes unsupported citations and quotes.
- Produces a score and severity-ranked issues.
- Generates and re-checks a compliant rewrite.
- Offers the rewrite only if its score improves.

### Campaign Copywriter

Available at `/copywriter`.

- Generates three campaign-copy variants for Instagram, email or menu boards.
- Uses a selected product, catalogue metadata, product statistics and real review quotations.
- Requires and verifies exact review excerpts.
- Drops variants containing unsupported invented quotations.
- Applies hard brand rules to each variant.
- Adds availability information for seasonal products.
- Links each variant to the complete Brand Check screen.

### Shared UI behaviour

- Backend health is polled and represented by online/offline status.
- Loading and working states communicate long-running AI tasks.
- Empty, unavailable and error states do not hide the rest of the application.
- API credentials are never used or displayed in browser code.
- The UI does not expose Azure OpenAI credentials.

---

## 02 FastAPI — APIs and Services

FastAPI is the application and credential boundary. It handles document retrieval, AI calls, business validation, database access and deterministic calculations.

### Health

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Reports API and PostgreSQL status |

The endpoint returns HTTP 503 with database status `unavailable` when PostgreSQL cannot be reached.

### Document Q&A

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/qa/ask` | Returns one complete answer |
| `POST` | `/qa/ask/stream` | Streams sources, text deltas and a final done event |
| `GET` | `/qa/documents` | Lists indexed PDFs and chunk/page counts |

An `AskRequest` contains a question of up to 1,000 characters and an optional conversation UUID.

### Chat History

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/conversations?limit=30` | Lists recent conversations |
| `POST` | `/conversations` | Creates a conversation |
| `GET` | `/conversations/{id}` | Gets a conversation and messages |
| `DELETE` | `/conversations/{id}` | Deletes a conversation and cascade-deleted messages |

Unknown conversation IDs return HTTP 404.

### Reviews

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/reviews/overview` | Dataset totals, period and AI status |
| `POST` | `/reviews/simulate?count=1` | Adds synthetic new reviews |
| `GET` | `/reviews/products` | Product statistics and rankings |
| `GET` | `/reviews` | Filterable, sortable, paginated reviews |
| `GET` | `/reviews/export.csv` | Downloads filtered reviews as CSV |
| `POST` | `/reviews/insights` | Runs or reruns the Review Insights Agent |
| `GET` | `/reviews/insights/latest` | Gets the latest saved report |

Supported review filters are `product_id`, `sentiment`, `rating`, `q`, `date_from`, `date_to`, `sort`, `limit` and `offset`.

### Brand and Copy

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/brand/check` | Checks and rewrites marketing copy |
| `POST` | `/copy/generate` | Generates verified on-brand copy variants |

### Request flow

**Document chat**

1. FastAPI validates the question and conversation.
2. Conversation history supplies context.
3. Azure OpenAI rewrites follow-up questions when AI is available.
4. The retrieval service searches FAISS.
5. Chunks below the relevance threshold are removed.
6. Azure OpenAI generates a grounded answer.
7. Source metadata is returned and the query is recorded.
8. Conversation messages are saved in PostgreSQL.

**Review analysis**

1. New reviews are classified with Azure OpenAI in parallel batches.
2. Sentiment, confidence and 1–3 topics are saved on each review.
3. Python calculates deterministic demand and review statistics.
4. Azure OpenAI generates the report from these values and real quotes.
5. Unsupported products, citations and contradictory bundles are removed.
6. The report and source statistics are saved in PostgreSQL.

**Brand checking**

1. Python runs deterministic hard rules.
2. Azure OpenAI receives every brand-guideline passage and relevant extra passages.
3. Unsupported AI findings and invalid excerpts are removed.
4. A score is calculated from issue severity.
5. When a rewrite is requested, it is checked and offered only if its score improves.

---

## 03 PostgreSQL — Data Model

PostgreSQL is the system of record for documents, chat history, query logs and the reviews dataset. FAISS is the similarity index, not the primary database.

### Document tables

| Table | Purpose |
| --- | --- |
| `documents` | PDF name, title, content hash, page count, chunk count and indexing time |
| `chunks` | Document association, chunk position, FAISS ID, page, section and text |

Documents are synchronized with the FAISS index on startup. A document's chunks are rewritten only when the index is rebuilt.

### Conversation tables

| Table | Purpose |
| --- | --- |
| `conversations` | Chat title and creation/update timestamps |
| `messages` | Role, text, found state, source JSON and creation timestamp |
| `query_logs` | Question, retrieval result, top document/score, latency and embedding model |

Conversations and messages use cascade deletion. Query logs may remain linked to a conversation or use `SET NULL` if it is deleted.

### Reviews tables

| Table | Purpose |
| --- | --- |
| `products` | SKU, name, category, price, availability and description |
| `reviews` | Product, customer, rating, text, channel, city, date and AI labels |
| `product_sales` | Monthly units and revenue for a product |
| `review_insights` | Saved model, source statistics and generated report |

### Core relationships

```text
Document 1 ---> many Chunks
Conversation 1 ---> many Messages
Conversation 1 ---> many QueryLogs (optional)
Product 1 ---> many Reviews
Product 1 ---> many ProductSales
```

### Integrity and timestamps

- SQLAlchemy creates the tables on startup.
- UUID conversation IDs and integer primary keys are used.
- Timestamps use timezone-aware PostgreSQL values where applicable.
- JSON/JSONB stores source cards, review topics and generated insight structures.
- Synthetic reviews and sales are generated deterministically for November 2024 through October 2026.
- A test database is recreated by the test suite, so it must not contain valuable data.

### Example analytics queries

**Most answered document passages**

```sql
SELECT top_document, COUNT(*) AS questions
FROM query_logs
WHERE top_document IS NOT NULL
GROUP BY top_document
ORDER BY questions DESC;
```

**Questions for which retrieval found no answer**

```sql
SELECT question, COUNT(*) AS occurrences
FROM query_logs
WHERE NOT found
GROUP BY question
ORDER BY occurrences DESC;
```

**Review sentiment summary**

```sql
SELECT sentiment, COUNT(*) AS review_count
FROM reviews
WHERE sentiment IS NOT NULL
GROUP BY sentiment
ORDER BY sentiment;
```

**Monthly product demand**

```sql
SELECT p.name, ps.month, ps.units, ps.revenue
FROM product_sales ps
JOIN products p ON p.id = ps.product_id
ORDER BY ps.month, ps.units DESC;
```

---

## 04 AI and Knowledge Retrieval

### Knowledge documents

The startup process loads PDFs from `data/policies/`:

| Document | Role |
| --- | --- |
| `BrandGuidelines.pdf` | Approved voice, tone, colours, emoji, hashtag and subject-line rules |
| `CampaignPlaybook.pdf` | Campaign planning and promotion guidance |
| `ProductMarketingGuide.pdf` | Product catalogue and product positioning |
| `MarketingStrategy2026.pdf` | 2026 marketing priorities and seasonal strategy |
| `MarketingFAQ.pdf` | Common answers about ordering, delivery and product information |

The sample document set describes Honeycrumb Bakehouse. It is fictional and intended for demonstration.

### PDF ingestion

PyMuPDF reads page layout and preserves headings, paragraphs, bullets and table rows.

The chunker:

- Detects headings from font size and weight.
- Drops repeated running headers and footers.
- Packs complete paragraphs into chunks of up to 700 characters.
- Never crosses a section heading.
- Keeps FAQ questions and answers together.
- Rejoins paragraphs split by page breaks.
- Prefixes chunks with their section path.

### Embedding providers

| Provider | Behaviour |
| --- | --- |
| `auto` | Uses fastembed when installed; otherwise falls back to hash embeddings |
| `fastembed` | Requires fastembed and the configured local ONNX model |
| `hash` | Deterministic token-hash vectors; shared words work best |
| `azure` | Uses an Azure OpenAI embedding deployment |

Default fastembed model:

```text
BAAI/bge-small-en-v1.5
```

FAISS stores vectors and a document store. PostgreSQL stores matching document/chunk metadata. The index is rebuilt only when embedding model, chunk settings or document content change.

### Retrieval rules

- Chat retrieval combines the standalone question with holiday/topic synonym searches.
- Up to six chat passages may be returned.
- Matches more than 0.10 below the best similarity are removed.
- Fastembed passages default to a 0.60 cosine threshold.
- Hash passages default to a 0.10 cosine threshold.
- `RETRIEVAL_MIN_SCORE` overrides the configured threshold.

### Answer generation

Azure OpenAI receives:

- The rewritten or original question.
- The top retrieved passages.
- The latest six conversation messages.

It must cite sources using `[n]` markers in the order shown in the React UI. If no source is retrieved, the application does not invent facts.

If Azure OpenAI is not configured or its call fails:

- The answer is the top retrieved excerpt.
- The model field is `null`.
- The not-found message is returned when no relevant passage is available.
- The query is still logged.

### Review intelligence

The Review Insights Agent:

- Labels pending reviews as positive, neutral or negative.
- Assigns a confidence value and 1–3 topics.
- Computes average ratings and sentiment percentages.
- Calculates 12-month demand and revenue.
- Compares current 12-month demand with the prior 12 months.
- Detects seasonal and Christmas demand.
- Builds ranked lists for quality, demand, growth and seasonality.
- Writes a report containing:
  - Summary
  - Best-reviewed products
  - Most in-demand products
  - Seasonal products
  - Products needing attention
  - Christmas plan
  - Prioritized recommendations

Deterministic statistics are never written by the model. Report entries and quotes are cleaned against the database.

### Copy intelligence

The copywriter:

- Uses real 4–5-star or positive reviews.
- Supplies the model with review IDs.
- Requires exact review words.
- Verifies every quote against its named review.
- Drops invented or unverifiable variants.
- Checks surviving variants against deterministic brand rules.

---

## 05 Hosted AI and Configuration

### Azure OpenAI setup

Create an Azure OpenAI / Microsoft Foundry deployment and set:

```env
AZURE_OPENAI_ENDPOINT=https://<resource>.openai.azure.com
AZURE_OPENAI_API_KEY=<key>
AZURE_OPENAI_CHAT_DEPLOYMENT=<deployment-name>
AZURE_OPENAI_EMBEDDING_DEPLOYMENT=<embedding-deployment-name>
LLM_PROVIDER=auto
EMBEDDING_PROVIDER=auto
```

Provider behaviour:

| `LLM_PROVIDER` | Behaviour |
| --- | --- |
| `auto` | Uses Azure when all chat settings are present; otherwise answers without generation |
| `azure` | Missing chat settings are a startup-time configuration error |
| `none` | Disables AI generation |

`AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_API_KEY` and `AZURE_OPENAI_CHAT_DEPLOYMENT` are loaded on the FastAPI server. They must never be placed in React or `VITE_*` variables.

The embedding deployment is used only when `EMBEDDING_PROVIDER=azure`.

### Environment template

```env
OPENAI_API_KEY=
EMBEDDING_PROVIDER=auto
FASTEMBED_MODEL=BAAI/bge-small-en-v1.5
RETRIEVAL_MIN_SCORE=

DATABASE_URL=postgresql+psycopg://postgres:<password>@localhost:5432/knowledge_assistant
TEST_DATABASE_URL=postgresql+psycopg://postgres:<password>@localhost:5432/knowledge_assistant_test

AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_API_KEY=
AZURE_OPENAI_CHAT_DEPLOYMENT=
AZURE_OPENAI_EMBEDDING_DEPLOYMENT=
LLM_PROVIDER=auto

AGENT_TIMEOUT=120
LOG_LEVEL=INFO
REVIEW_FEED_SECONDS=0
```

Keep populated values in `.env`, never in source control.

### AI resilience

- Chat and follow-up rewrite failures fall back to retrieval or the original question.
- Review Insights Agent calls use a configurable timeout.
- Provider exceptions are mapped to HTTP 503 or 502 responses where appropriate.
- Brand checking still runs deterministic rules when Azure OpenAI is unavailable.
- Copy generation requires Azure OpenAI and returns HTTP 503 if it is unavailable.
- AI output is cleaned and validated against known database values.

### Telemetry and logging

The current implementation records:

- Document retrieval matches and relevance scores.
- Query latency and embedding model in `query_logs`.
- Answer found state and source metadata.
- Backend health and database availability.
- Request and provider failure log records.

Application logs use Python logging with a configurable `LOG_LEVEL`. The system should add JSON structured logs and AI trace IDs before claiming full observability parity with the PDF assessment.

---

## 06 Validation, Setup and Operations

### Windows setup

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Create PostgreSQL databases:

```powershell
& "C:\Program Files\PostgreSQL\16\bin\createdb.exe" -U postgres knowledge_assistant
& "C:\Program Files\PostgreSQL\16\bin\createdb.exe" -U postgres knowledge_assistant_test
```

Configure `.env`, then start the API:

```powershell
uvicorn backend.main:app --reload
```

Start the React frontend:

```powershell
cd frontend-react
npm install
npm run dev
```

Open `http://localhost:5173`.

Optional Streamlit UI:

```powershell
streamlit run frontend/app.py
```

### Docker setup

```powershell
docker compose up --build
```

Docker Compose starts PostgreSQL on port 5432, FastAPI on port 8000 and the React development server on port 5173.

For a production frontend build:

```powershell
cd frontend-react
npm run build
```

Serve `frontend-react/dist/` with a static host or web server.

### Seed documents and review data

Generate or replace the marketing PDFs as needed:

```powershell
python scripts/generate_marketing_docs.py
```

Reset the generated review dataset:

```powershell
python scripts/seed_reviews.py --reset
```

This also removes review sentiment labels before the next AI run.

### Test suite

Run all tests:

```powershell
python -m unittest discover tests -v
```

The suite covers:

| Test area | Example coverage |
| --- | --- |
| API | Health, Q&A, source metadata, logging, conversations |
| Azure OpenAI | Mocked answer and follow-up behaviour |
| Retrieval | Chunking, indexing, relevance and PDF extraction |
| Reviews | Dataset, filtering, statistics and insight generation |
| Brand and copy | Hard rules, citation integrity and quote verification |

PostgreSQL test tables are dropped and recreated. Never set `TEST_DATABASE_URL` to a database containing important data.

Build the frontend:

```powershell
cd frontend-react
npm run build
```

### End-to-end demo

1. Start PostgreSQL and the FastAPI backend.
2. Confirm `/health` reports PostgreSQL as `ok`.
3. Open the React chat and ask a Honeycrumb brand or campaign question.
4. Verify that the answer includes `[n]` citations and source cards.
5. Open a follow-up and verify conversation context.
6. Open Customer Reviews and inspect product, sentiment and sales statistics.
7. Run AI analysis and inspect the saved report.
8. Filter reviews and export CSV.
9. Open Brand Check, submit copy containing a banned term and verify the issue.
10. Open Copywriter and generate variants for a product and channel.
11. Disable or misconfigure Azure OpenAI and verify the retrieval fallback.
12. Restart the application and verify PostgreSQL-backed data persists.

### Security

- Store all provider credentials in server-side environment variables.
- Do not commit `.env`.
- Never accept or return the Azure API key through React.
- Restrict database credentials to configured environments.
- Keep the test database separate from the demo database.
- Validate all API request bodies with Pydantic.
- Remove unsupported AI product names and review citations.
- Prefer the top retrieved passage or a not-found answer rather than fabricating facts.
- Synthetic customer reviews and sales figures must remain clearly identified as generated sample data.

### Current scope and limitations

- The application is an internal marketing demonstration, not a production moderation system.
- Customer reviews and sales figures are generated sample data.
- FAISS and PostgreSQL must both be available for complete startup and retrieval.
- Azure OpenAI is optional for chat but required for campaign copy and full AI review features.
- The chat can answer broad conversational questions only when the model is configured.
- Trace IDs and an external observability backend are not currently implemented.
- Authentication and role management are not currently implemented.
- The project does not use live market data, live customer exports or broker integrations.
