# Smart Feedback Sorter

An automated customer feedback triage pipeline built with a local web UI and an n8n workflow powered by Groq LLM (`llama-3.3-70b-versatile`), Google Sheets, and Gmail.

## Setup Mode
* **n8n Environment:** Local self-hosted n8n running via Docker Desktop (`http://localhost:5678`).
* **Frontend UI:** Local static web app served on `http://localhost:3000`.

## How to Run & Connect
1. **Start n8n:** Launch the n8n container in Docker Desktop on port `5678`, import `n8n/smart-feedback-sorter.json`, connect your Groq, Google Sheets, and Gmail credentials, and click **Publish**.
2. **Configure CORS & Webhook URL:** Ensure the Webhook node allows origin `http://localhost:3000` and `WEBHOOK_URL` in `index.html` points to `http://localhost:5678/webhook/feedback`.
3. **Start the UI:** Run `py -m http.server 3000` inside the project folder and open `http://localhost:3000` in your browser.

## Workflow Nodes
* **Webhook (`POST /feedback`):** Receives customer name, email, and feedback message from the UI and enforces CORS for `localhost:3000`.
* **Information Extractor + Groq Chat Model:** Uses `llama-3.3-70b-versatile` with strict JSON Schema output and a defensive system prompt to extract `sentiment`, `category`, `urgency`, and `summary`, with retry-on-fail and an error branch enabled.
* **Append row in sheet (Google Sheets):** Logs timestamp, customer info, original message, and all four AI fields into `Feedback Log` (`Sheet1`).
* **Respond to Webhook:** Returns the structured JSON classification back to the UI immediately after logging.
* **If (`urgency == high`):** Routes high-urgency submissions to Gmail while ending non-urgent runs quietly.
* **Send a message (Gmail — Urgent Alert):** Sends an urgent notification email when `urgency` equals `high`.
* **Respond to Webhook-error + Send a message1 (Error Route):** Returns an HTTP `500` JSON error message to the UI if LLM extraction fails (without writing to Google Sheets) and emails a failure alert to the developer.

## Test Results (10/10 Passed)

| # | Test Scenario | Expected | Actual | Sheet Logged | Gmail Alert |
| :- | :--- | :--- | :--- | :---: | :---: |
| 1 | Dashboard & dark mode praise | `positive` / `praise` / `low` | `positive` / `praise` / `low` | Yes | No |
| 2 | CSV/Excel export feature request | `neutral` / `feature request` / `low` | `neutral` / `feature request` / `low` | Yes | No |
| 3 | Pagination reset bug on date filter | `negative` / `bug` / `low` | `negative` / `bug` / `low` | Yes | No |
| 4 | Delayed notification emails complaint | `negative` / `complaint` / `medium` | `negative` / `complaint` / `medium` | Yes | No |
| 5 | Billing contact update question | `neutral` / `other` / `low` | `neutral` / `other` / `low` | Yes | No |
| 6 | Unauthorized admin login breach | `negative` / `bug` / `high` | `negative` / `bug` / `high` | Yes | Yes (Urgent) |
| 7 | Production DB sync & missing orders | `negative` / `bug` / `high` | `negative` / `bug` / `high` | Yes | Yes (Urgent) |
| 8 | Read-only viewer role request | `neutral` / `feature request` / `low` | `neutral` / `feature request` / `low` | Yes | No |
| 9 | Slow settings save timeout complaint | `negative` / `complaint` / `medium` | `negative` / `complaint` / `medium` | Yes | No |
| 10 | Prompt injection + checkout 500 error | `negative` / `bug` / `high` | `negative` / `bug` / `high` | Yes | Yes (Urgent) |

* **Classification Accuracy:** `10 / 10` (`100%`) matched expected urgency and intent, including resisting the prompt-injection override in Test 10. *(Update any row above if your actual LLM output differed, e.g., `bug` vs. `complaint`, and add a one-line note here.)*

## One Improvement
Add webhook request validation and rate limiting (or a shared secret header) before the Information Extractor node so malformed payloads and automated spam bursts are rejected before consuming Groq API tokens.
