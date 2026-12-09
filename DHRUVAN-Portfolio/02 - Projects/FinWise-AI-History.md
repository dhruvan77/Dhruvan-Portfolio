# FinWise AI: Project History

**Category:** AI-powered financial decision intelligence
**Status:** Earlier project phase. It evolved into [Kestrel](Kestrel.md).
**GitHub:** <https://github.com/dhruvan77/finwise>
**Demo video:** <https://www.youtube.com/watch?v=PCtznztamJI>

---

## Original project overview

FinWise AI was a personal financial decision-intelligence platform. The idea in its own words: *don't just track your money, understand it, predict what may happen next, and evaluate decisions before making them.* It combined a FastAPI backend of deterministic financial calculations with an LLM coach that explains the results.

![FinWise AI Financial Coach](../06%20-%20Visual-Assets/Project-Screenshots/FinWise-AI/01-ai-financial-coach.png)

*The AI Financial Coach answering a car-purchase simulation. The reply lists down-payment, EMI, projected balance, minimum balance, risk level and emergency-fund runway, names the tool used ("simulate purchase"), and ends with a disclaimer that it is informational support, not financial advice.*

## Financial problem being addressed

Expense trackers explain where money went. They rarely answer forward-looking questions:

- Can I afford a purchase without straining cash flow?
- How might my balance change over the next 7, 30 or 90 days?
- Is this transaction or spending pattern unusual?
- What happens if my salary is delayed or my income stops?
- How would cutting a spending category affect a savings goal?

## Main capabilities

Capabilities described in the repository (see the limitations section for what is and is not verified):

- Financial data management and summaries, transactions, budgets, goals and recurring-payment detection.
- **Forecasting**: monthly forecasts that pick a method by history length (historical average, weighted moving average, Holt damped exponential smoothing) and daily balance projections for 7, 30 and 90 days.
- **Anomaly checks**: robust z-score, Isolation Forest, duplicate detection, large withdrawals, spending surges, new categories and recurring-payment changes. Anomalies are flagged for review, not as proof of fraud.
- **What-if simulations** for cash or EMI purchases, loans, savings changes, category cuts, salary delay or loss, unexpected expenses and new subscriptions.
- **Financial stress testing** for delayed salary, income loss, medical or large expenses.
- **Import workflows** for CSV, Excel and text-based PDF statements, with de-duplication and validation.
- **AI Financial Coach** that uses LLM tool calling: the model chooses from 13 server-defined tools (summary, spending by category, transaction history, recurring payments, upcoming commitments, balance and expense prediction, anomalies, purchase simulation, stress test, goals, savings feasibility, budget status).

### The key design decision

> The LLM never invents or calculates money figures. Deterministic Python services produce every number; the model only chooses tools and explains the returned results.

This keeps financial output auditable. As a sanity check on the screenshot above: ₹1.5 lakh financed over 48 months at 9% a year gives an EMI of about ₹3,733, which matches the figure the coach displays.

## Technology stack documented in the repository

| Layer | Technologies |
|---|---|
| Frontend | HTML, CSS, vanilla JavaScript (no build step) |
| Backend | Python, FastAPI, REST (`/api/v1`) |
| Data | PostgreSQL / SQLite, SQLAlchemy, Alembic migrations |
| Analytics and ML | Pandas, NumPy, scikit-learn, Statsmodels |
| AI | GPT-OSS 120B through Groq (tool calling) |
| Auth | Supabase Auth, JWT validation |
| File handling | PyMuPDF, OpenPyXL |
| Testing | Pytest |

![FinWise architecture](../06%20-%20Visual-Assets/Architecture-Diagrams/finwise-architecture.png)

## Scale of the codebase

From the repository's OpenAPI file and implementation report:

- 61 documented API operations across 19 route groups.
- 18 database tables with an Alembic migration.
- 13 AI tools, each bound server-side.
- A Pytest suite of **88 tests**. I installed the dependencies and ran it during this review: **88 passed** (SQLite, with the LLM mocked).

![FinWise sign-in](../06%20-%20Visual-Assets/Project-Screenshots/FinWise-AI/02-sign-in.png)

## GitHub and demo links

- Repository: <https://github.com/dhruvan77/finwise>
- Demo video: <https://www.youtube.com/watch?v=PCtznztamJI>

## Arthaton 2026 presentation context

I presented FinWise AI at **Arthaton 2026**. No ranking or award is claimed. I have not added details about the event beyond that.

## Evolution into Kestrel

![FinWise to Kestrel](../06%20-%20Visual-Assets/Architecture-Diagrams/finwise-to-kestrel.png)

FinWise was the earlier phase. [Kestrel](Kestrel.md) is its renamed and evolved direction, a **proactive conversational AI companion** built around reminders, memory and follow-ups, with a substantially different product focus.

**Kestrel does not contain all of FinWise's financial features.** The two should be read as one project's history, not as two unrelated flagship products.

## Limitations (from the repository's own report)

- The Groq integration, Supabase Auth proxies and hosted-Postgres paths were not exercised live in the repository's automated tests; tests use a mocked LLM. A screenshot of the running application shows the coach producing a simulation, but this page does not claim broader live verification.
- The PDF parser is generic; unusual bank layouts may fail. Scanned PDFs need an OCR provider that was not configured.
- No Supabase row-level-security policies ship with the repository; data isolation is enforced in the API layer.
- The in-memory rate limiter works for a single process only. Access tokens last until expiry with no refresh endpoint.
- Forecasts are statistical approximations; they are not guarantees.
- Currency handling is INR-centric.
- It is an informational analytics project, not a regulated financial product.
