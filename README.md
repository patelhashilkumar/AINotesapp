<p align="center">
  <img src="docs/assets/banner.svg" alt="AI Notes" width="100%">
</p>

<p align="center">
  <img alt="Python: Flask 3.0" src="https://img.shields.io/badge/Python-Flask%203.0-3776AB?logo=python&logoColor=white">
  <img alt="database: SQLite" src="https://img.shields.io/badge/database-SQLite-003B57?logo=sqlite&logoColor=white">
  <img alt="AI: Gemini 2.0 Flash" src="https://img.shields.io/badge/AI-Gemini%202.0%20Flash-8E75B2?logo=googlegemini&logoColor=white">
  <img alt="frontend: HTML + CSS + JS" src="https://img.shields.io/badge/frontend-HTML%20%2B%20CSS%20%2B%20JS-E34F26?logo=html5&logoColor=white">
</p>

<p align="center"><b>A notes app with AI summaries</b><br>
<i>Sign in, write or dictate a note, and get a short summary written by Google Gemini.</i></p>

<p align="center">
  <a href="#quickstart"><b>Quickstart</b></a> |
  <a href="#features"><b>Features</b></a> |
  <a href="#how-it-works"><b>How it works</b></a>
</p>

<p align="center"><img src="docs/assets/divider.svg" alt="" width="100%"></p>

## Features

| Feature | What it does |
|---|---|
| **Accounts** | Register and sign in; passwords are stored hashed |
| **Notes** | Create, edit, delete and drag to reorder |
| **Categories** | Work, Personal and Ideas |
| **AI summaries** | Gemini summarises each note, and you can ask for a new one |
| **Search** | Find notes by title, content or summary |
| **Voice** | Dictate a note with browser speech recognition |
| **Themes** | Dark and light |

<p align="center"><img src="docs/assets/divider.svg" alt="" width="100%"></p>

## How it works

<p align="center"><img src="docs/assets/flow.svg" alt="Animated diagram of how AI Notes works" width="100%"></p>

<p align="center"><img src="docs/assets/divider.svg" alt="" width="100%"></p>

## Quickstart

```bash
git clone https://github.com/patelhashilkumar/AINotesapp.git
cd AINotesapp
pip install -r requirements.txt
```

Create a `.env` file next to `app.py`:

```ini
SECRET_KEY=any-long-random-text
GEMINI_API_KEY=your-gemini-api-key
```

```bash
python migrate_db.py
python app.py
```

Open **http://127.0.0.1:5000**.

<p align="center"><img src="docs/assets/divider.svg" alt="" width="100%"></p>

## Repository

```text
app.py          Flask app: login, notes, search, summaries
migrate_db.py   database setup
templates/      index · login · register
static/         style.css · app.js
notes_gui.py    a separate desktop (Tkinter) version; needs requirements-gui.txt
notes_app.py    a separate command-line version
render.yaml     deployment on Render
```

<p align="center"><img src="docs/assets/divider.svg" alt="" width="100%"></p>

## License

MIT
