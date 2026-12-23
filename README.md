# once-again
# 📚 AI Study Buddy

Streamlit + Gemini study app.

- **YouTube:** summary plus a two-voice debate (audio and transcript).
- **PDF:** answers restricted to your document, with supporting quotes.
- **Study material:** MCQs, a scored quiz and flashcards from either source.

## Run locally
Needs Python 3.10+ and a key from https://aistudio.google.com/apikey

    python -m venv .venv
    source .venv/bin/activate        # Windows: .venv\Scripts\activate
    pip install -r requirements.txt
    streamlit run app.py

Paste the key in the sidebar, or create `.streamlit/secrets.toml`:

    GEMINI_API_KEY = "your-key"

**Never commit this file.**

## Models
Defaults: `gemini-3.8-flash` and `gemini-3.8-flash-tts`. Override them with the
`GEMINI_TEXT_MODEL` and `GEMINI_TTS_MODEL` environment variables.

## Push to GitHub
Create an empty repository on github.com (no README), then in the project folder:

    echo ".streamlit/secrets.toml" > .gitignore
    echo ".venv/" >> .gitignore
    git init
    git add app.py README.md requirements.txt .gitignore
    git commit -m "Add AI Study Buddy"
    git branch -M main
    git remote add origin https://github.com/YOUR_USERNAME/ai-study-buddy.git
    git push -u origin main

## Deploy on Streamlit Community Cloud
1. Sign in at https://share.streamlit.io with GitHub.
2. Click **Create app** and choose your repository, branch `main`, file `app.py`.
3. Open **Advanced settings**, pick Python 3.12 and add to **Secrets**:
   `GEMINI_API_KEY = "your-key"`
4. Click **Deploy**. Later pushes to `main` update the app.

With your key in Secrets, anyone who can open the app uses your quota. For a
public app, leave Secrets empty so each user enters their own key.

## Limitations
- Only public YouTube videos work; long videos are slower and may hit limits.
- PDF answers are constrained by instructions, not guaranteed. Check the quotes.
- PDFs are limited to 15 MB and are sent to Google's API.
- AI-generated questions can contain mistakes.
