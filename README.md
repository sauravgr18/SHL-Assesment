# SHL Assessment Recommender 🚀

> A lean, practical tool I built to recommend SHL assessments from job descriptions — rewritten and styled so it reads like *my* project and not a copy-paste. Clean, human, and recruiter-friendly.

---

## What this is (in plain words) 📌
This repo contains a small system that turns a job description or hiring brief into a shortlist of SHL assessments that actually match the role. It uses semantic embeddings for “meaning-based” search, extracts practical constraints (time, remote vs on-site), and returns short, recruiter-friendly explanations for each recommended test.

I designed it so HR teams and talent partners can get useful recommendations in seconds — and understand *why* each assessment fits.

---

## Why I built it (my perspective) 💡
As someone who regularly reviews job descriptions and designs hiring processes, I got tired of digging through long assessment catalogs. I wanted a lightweight, explainable recommender that:

- understands what a JD *really* needs (not just keywords),
- points to specific SHL tests with quick rationale,
- makes remote, timed, and adaptive-testing concerns explicit,
- and can be used either from a simple web UI or by integrating with an ATS via an API.

---

## Key features (what makes this repo different) ✨

- **Meaning-first search** — embeddings map job descriptions into semantic space so the system finds relevant SHL items even when phrasing differs.
- **Natural-language requirement parsing** — automatically picks up constraints like “30-minute test”, “remote-only”, or “non-adaptive”.
- **Short, honest explanations** — every recommendation includes 1–2 lines explaining the match in plain English (so hiring managers can justify choices).
- **Web + API dual interface** — use the Streamlit UI for quick experiments, or call the FastAPI endpoint in production.
- **Lightweight, reproducible stack** — easy to run locally or deploy to a small cloud instance.

---

## Live demos (for quick checks) 🎯

- Streamlit demo (local dev): `http://localhost:8503`  
- API endpoint (example): `https://nj1995-shl-epo.hf.space`  
- API docs (example swagger): `https://nj1995-shl-epo.hf.space/docs`

> Replace with your own URLs when you deploy.

---

## Quickstart — run locally (my simplified steps) 🛠️

1. Clone:
```bash
git clone <your-fork-or-this-repo-url>
cd shl-assessment-recommender
```

2. Install (I use a virtualenv):
```bash
python -m venv .venv
source .venv/bin/activate     # or .venv\Scripts\activate on Windows
pip install -r requirements.txt
```

3. Set your API key in `.env`:
```
OPENROUTER_API_KEY=your_api_key_here
```

4. Start the web UI:
```bash
streamlit run app.py
```

5. (Optional) Run API server:
```bash
uvicorn api:app --reload
# then call: GET /api/recommend?query=your+query+here
```

---

## API contract (simple & practical) 📡

`GET /api/recommend?query=your+query+here`

Returns:
```json
{
  "recommendations": [
    {
      "name": "Assessment Name",
      "url": "https://www.shl.com/path/to/assessment",
      "test_type": "Cognitive / Situational / Personality",
      "remote_testing": "Yes",
      "adaptive_irt": "No",
      "duration": "30 mins",
      "relevance": "Brief reason why this matches the role"
    }
  ]
}
```

---

## Tech stack (what I used) 🧰

- FastAPI — lightweight, typed API
- Streamlit — quick UI for HR to try out queries
- OpenRouter (Mistral) — text embeddings + content generation
- BeautifulSoup — scraping a cached SHL catalog (kept simple)
- Pandas / NumPy — data handling
- Plotly — small visual that shows recommendation types at a glance

---

## How it works (short, non-technical flow) 🔁

1. You paste or upload a job description (or type a hiring brief).
2. The system converts the text into an embedding vector.
3. It compares the vector to cached SHL assessment embeddings and ranks results.
4. It runs a short NL parser to pick up constraints (duration, remote, role seniority).
5. It returns the top suggestions with an explanation and metadata.

---

## Project structure 📁

```
.
├─ api.py                  # FastAPI endpoints
├─ app.py                  # Streamlit web UI
├─ openrouter_api.py       # embeddings + helper wrappers
├─ scrape_shl2.py          # lightweight scraper to build catalog CSV
├─ utils.py                # ranking + parsing helpers
├─ shl_assessments.csv     # cached assessment data (editable)
├─ requirements.txt
├─ templates/              # explanations, email templates, prompts
├─ approach_document.md    # technical notes (how the pipeline was designed)
└─ README.md               # this file
```

