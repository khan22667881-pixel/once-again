# AI Study Studio

Streamlit app that turns a public YouTube video or a PDF into a two-speaker debate podcast, summaries, study notes, key points, MCQs, quizzes and flashcards. PDFs also get question answering limited to the document.

Models: `gemini-3.8-flash` (text) and `gemini-3.8-flash-tts` (audio). Change them at the top of `app.py`.

## Run locally (Python 3.10+)
    python -m venv .venv
    source .venv/bin/activate        # Windows: .venv\Scripts\activate
    pip install -r requirements.txt
Get a key at https://aistudio.google.com/apikey, then create `.streamlit/secrets.toml`:

    GEMINI_API_KEY = "your-key"
Start the app:

    streamlit run app.py

## Push to GitHub
Create an empty repository on github.com (no README), then in the project folder:

    printf ".streamlit/secrets.toml\n.venv/\n__pycache__/\n" > .gitignore
    git init
    git add app.py README.md requirements.txt .gitignore
    git commit -m "AI Study Studio"
    git branch -M main
    git remote add origin https://github.com/YOUR_USERNAME/ai-study-studio.git
    git push -u origin main
Never commit your API key. If you do, delete the key and make a new one.
(In Windows PowerShell, create `.gitignore` in a text editor instead of using `printf`.)

## Deploy on Streamlit Community Cloud
1. Sign in at https://share.streamlit.io with GitHub.
2. Click **Create app**, then choose your repository, branch `main` and file `app.py`.
3. Open **Advanced settings** and paste `GEMINI_API_KEY = "your-key"` into **Secrets**.
4. Click **Deploy**. Later pushes update the app automatically.

## Limits
- YouTube videos must be public. Very long videos can exceed quota or model limits.
- PDFs are limited to 20 MB in this app.
- Podcast length is targeted at 10 to 20 minutes, not guaranteed; the app shows the real length.
- "PDF only" answers are enforced by instructions to the model, so verify important answers against the cited pages.
- A podcast uses several API calls. Free-tier rate limits may stop it.
- Everyone using your deployed app spends your API quota. Keep it private or add a login.
