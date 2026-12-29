# 🧠 RecallForge

Turn a topic, pasted text or a PDF into study notes, flashcards and a self-marking quiz.

## Features
- Three inputs: topic, text, PDF
- English, Tamil or Hindi
- Flashcards and a scored quiz with explanations
- Download notes as Markdown

## Run locally (Python 3.10+)
1. `pip install -r requirements.txt`
2. Get an API key from Google AI Studio.
3. Copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and add the key.
4. `streamlit run app.py`

## Deploy
On Streamlit Community Cloud, create an app from this repo with `app.py` as the main file,
and add `GEMINI_API_KEY` under Secrets. Everyone using the app shares your key's quota.

## Built with
Python, Streamlit, Gemini API, pypdf
