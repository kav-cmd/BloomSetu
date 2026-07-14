# BloomSetu 🌸

**🔗 Live app:** https://bloomsetu.streamlit.app/

An AI-powered educational assessment platform for the Indian curriculum (CBSE, ICSE, State Boards). Teachers upload study materials and get auto-generated question papers mapped to **Bloom's Taxonomy**; students take the assessments and receive automated, semantically-evaluated feedback — not just keyword matching.

## How it works

**Teacher flow:** upload study material (PDF / DOCX / images) → text and images are extracted → Gemini generates questions across Bloom's levels (Remember → Understand → Apply → Analyze → Evaluate → Create) with model answers and marking points.

**Student flow:** take the generated assessment → answers are evaluated by a hybrid pipeline:

- **Semantic similarity** — SBERT sentence embeddings + cosine similarity between the student's answer and the model answer (threshold 0.6), so a correct answer in *different words* still scores
- **Point-wise coverage** — each marking point is embedded and matched individually, producing per-point feedback on what was covered and what was missed
- **LLM feedback** — Gemini generates a detailed explanation of strengths and gaps

## Engineering details

- Rate limiting and request cooldowns to stay within API quotas, with a demo mode fallback when no API key is configured
- Content-length optimization (chunking to ~1,500 chars) for efficient Gemini calls
- Image compression before OCR/vision calls (≤200 KB)
- Robust JSON parsing with retry for imperfect LLM output

Full write-ups: [`METHODOLOGY.md`](METHODOLOGY.md) · [`ML_METHODOLOGY.md`](ML_METHODOLOGY.md)

## Tech stack

Python · Streamlit · Gemini API · sentence-transformers (SBERT) · scikit-learn · PyPDF2 · python-docx · Pillow

## Run locally

```bash
pip install -r requirements.txt
echo "GEMINI_API_KEY=your_key_here" > .env
streamlit run app.py
```

## Project structure

```
app.py                 # Streamlit entry point
question_generator.py  # Bloom's-level question generation
evaluate.py            # SBERT + cosine-similarity answer evaluation
extract.py             # PDF/DOCX/image text extraction
curriculum.py          # CBSE/ICSE/State Board mappings
ncert_references.py    # NCERT alignment
auth.py / config.py / shared_state.py
docs/                  # optimization & fix notes
```
