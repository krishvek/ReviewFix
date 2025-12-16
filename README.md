# ReviewFix

# ReviewFix AI – Consolidated Product & Execution Plan

## 1. Product Idea

**Product Name (Working):** ReviewFix AI
**Category:** AI-powered reputation & feedback management for small businesses

### One-line Pitch

Turn customer reviews into clear actions, smart replies, and follow-ups that improve ratings and revenue.

### Target Customers (v1)

* Salons & beauty parlours (primary)
* Gyms / yoga studios
* Cafés & small restaurants
* Local service businesses (cleaning, auto repair)

### Core Problem

Small business owners receive reviews across platforms but:

* Don’t analyze them systematically
* Don’t know what to fix first
* Don’t reply consistently
* Never follow up after fixing issues

Result: declining ratings, lost trust, lost revenue.

### Solution

An AI agent that:

1. Analyzes reviews
2. Identifies recurring issues
3. Prioritizes what hurts ratings most
4. Suggests concrete fixes
5. Generates professional replies
6. Sends follow-up replies when issues are fixed

---

## 2. Key Features (MVP)

### Core Features

* Review ingestion (CSV / copy-paste)
* Sentiment analysis (positive / neutral / negative)
* Issue extraction & clustering
* Issue impact scoring
* Action recommendations ("What to fix this week")
* Reply generation for new negative reviews

### Differentiator Feature

**Closed-loop follow-up replies**

* Track issues as Open → Fixed
* Identify past reviews related to fixed issues
* Generate polite follow-up replies
* Owner approval before posting

---

## 3. Technical Requirements & Stack

### Programming Language

* Python 3.10+

### Backend

* FastAPI (API & orchestration)

### Frontend

* Streamlit (fast MVP UI)

### AI / NLP (Cost-Optimized)

**Local / Open Source (Free):**

* Sentiment analysis: DistilBERT (SST-2)
* Embeddings: sentence-transformers
* Clustering: scikit-learn
* Keyword extraction: KeyBERT

**LLM API (Low Usage):**

* OpenAI or Claude
* Used only for:

  * Action recommendations
  * Review replies
  * Follow-up replies

### Database

* SQLite (v1)

### Reporting

* PDF generation (reportlab / weasyprint)

### Hosting

* Render (free tier) or Railway (~$5/month)

### Payments (Later)

* Stripe subscriptions

### Estimated Monthly Cost

* $4–$16/month total

---

## 4. System Architecture

User Uploads Reviews → Local NLP Analysis → Issue Scoring Engine → LLM (Text Generation) → Database → UI / PDF Output

No microservices, no DevOps overhead.

---

## 5. 30-Day Execution Plan

### Week 1 – Foundations

* Lock niche (salons)
* Setup repo & environment
* Collect 200–300 real reviews
* Build sentiment analysis
* Implement issue extraction

### Week 2 – Intelligence

* Cluster issues
* Rank by impact
* Validate outputs manually
* Create issue → review mapping

### Week 3 – Action & Follow-Up

* Generate action plans via LLM
* Generate replies for new reviews
* Implement issue tracking (open/fixed)
* Generate follow-up replies for fixed issues

### Week 4 – Delivery & Validation

* Build Streamlit UI
* Generate PDF reports
* Create demo report
* Polish language & UX
* Prepare outreach message

End of Day 30: fully demoable, sellable MVP.

---

## 6. Step-by-Step User Flow

1. Business uploads reviews
2. System analyzes sentiment & issues
3. Dashboard shows top problems
4. Owner receives weekly action plan
5. Owner approves replies
6. Owner marks issue as fixed
7. AI generates follow-up replies

---

## 7. Business Model

### Pricing (Indicative)

* Starter: $29/month (monthly report + replies)
* Pro: $49–$79/month (weekly insights + follow-ups)

### Go-To-Market

* Direct outreach (Google Maps salons)
* Offer free review audit
* Convert to monthly subscription

### Early Revenue Strategy

* Manual + AI hybrid
* 5–10 customers = validation
* Automate progressively

---

## 8. Competitive Advantages

* Very clear ROI (ratings → revenue)
* Closed-loop follow-up (rare in SMB tools)
* Low cost to run
* Simple, understandable outputs
* Human-in-the-loop safety

---

## 9. Disadvantages & Risks

### Technical

* Depends on review data quality
* LLM cost control needed

### Business

* Requires education for some owners
* Manual outreach initially

### Product

* No auto-posting initially (by design)
* Limited platforms in v1

---

## 10. Why This Is a Strong Solo Project

* Solves a real, boring, painful problem
* Can be built alone in 30 days
* Earns before scaling
* Teaches AI + product + business
* Expandable to other channels later

---

## 11. Future Extensions (Optional)

* Google Business auto-replies (with approval)
* WhatsApp / Instagram integration
* Competitor review benchmarking
* Brand tone personalization
* Multi-location dashboards

---

**Status:** Ready to execute



Steps :

Here is the end‑to‑end flow of ReviewFix AI:
	1.	Business owner uploads reviews (CSV / copy‑paste) into the app.
	2.	FastAPI ingests the data and stores raw reviews in SQLite.
	3.	Local NLP runs: sentiment analysis, embeddings, and keyword extraction on each review.
	4.	Issue detection & clustering groups related complaints/praises into issues.
	5.	Impact scoring ranks issues by how strongly they affect ratings and recency.
	6.	LLM generates an action plan for the top issues and suggested replies for new reviews.
	7.	All issues, replies, and statuses are stored in SQLite and surfaced in the Streamlit dashboard.
	8.	Dashboard shows: top issues & impact, recommended actions, suggested replies & follow‑ups.
	9.	Owner approves/edits replies and manually posts them to Google / other platforms.
	10.	Owner marks issues as fixed in the dashboard, which triggers LLM follow‑up suggestions for past related reviews.
	11.	Follow‑up suggestions re‑appear in the dashboard, closing the loop and updating issue statuses.