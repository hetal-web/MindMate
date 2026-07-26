# 🧠 MindMate — Your Mental Wellness Companion

MindMate is a full-stack mental health companion web app built with a React frontend and a Python/Flask backend. It provides AI-powered chat support, mood tracking, journaling, meditation, personality and mental health assessments, and automated wellness reports.

---

## Features

- **AI Chat** — Conversational support powered by a custom chatbot logic layer; detects crisis language and surfaces an emergency help button
- **Mood Tracking** — Log mood scores and visualise them over the last 24 hours on an interactive graph (timestamps displayed in local IST)
- **Journal** — Write and review personal journal entries
- **Meditation** — Guided meditation sessions with ambient sound support
- **Personality Test** — Multi-question personality assessment
- **Mental Health Test** — Structured mental health screening questionnaire
- **Wellness Report** — Auto-generated PDF wellness reports summarising mood, journal, and chat activity
- **Calendar** — Event and appointment tracking
- **Dashboard** — Overview of recent activity and mood trends
- **Emergency Help Button** — Always-visible floating button linking to crisis resources
- **Admin Panel** — User management and data overview for administrators

---

## Tech Stack

**Frontend**
- React (Create React App)
- React Router for client-side routing
- Chart.js / Recharts for mood visualisation
- CSS Modules for component-level styling
- Deployed on **Netlify**

**Backend**
- Python 3 with Flask
- SQLite database (via `database.py`)
- JWT-based authentication (`auth.py`)
- ReportLab for PDF report generation
- Deployed on **Render**

---

## Project Structure

```
MindMate/
├── backend/
│   ├── app.py               # Main Flask app and API routes
│   ├── auth.py              # Register / login / admin endpoints
│   ├── database.py          # SQLite schema and helper functions
│   ├── chatbot_logic.py     # AI chat response logic
│   ├── journal.py           # Journal entry helpers
│   ├── report.py            # Wellness report generation
│   └── requirements.txt     # Python dependencies
│
└── frontend/
    ├── public/
    │   ├── index.html
    │   ├── favicon.png
    │   └── manifest.json
    └── src/
        ├── App.js
        ├── config.js         # API base URL config
        └── components/
            ├── ChatComponent.js
            ├── Dashboard.js
            ├── MoodGraph.js
            ├── Emergency.js
            ├── Journal.js
            ├── Meditation.js
            ├── Calendar.js
            ├── PersonalityTest.js
            ├── MentalHealthTest.js
            ├── Report.js
            ├── Login.js
            ├── Register.js
            └── layout.js
```

---

## Getting Started

### Prerequisites
- Node.js ≥ 16
- Python ≥ 3.9
- pip

### Backend Setup

```bash
cd backend
pip install -r requirements.txt
python app.py
```

The backend runs on `http://localhost:5000` by default.

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

The frontend runs on `http://localhost:3000` and proxies API calls to the backend.

---

## Environment & Configuration

The frontend API base URL is set in `src/config.js`. Update it to point to your backend:

```js
// src/config.js
export const BASE_URL = "https://your-backend.onrender.com";
```

---

## Deployment

| Service | Platform |
|---------|----------|
| Frontend | Netlify (auto-deploys on push to `main`) |
| Backend | Render (free tier — uses ephemeral SQLite storage) |

> **Note:** Render's free tier does not persist the SQLite database across restarts. For production use, migrate to a managed database (Render PostgreSQL, Supabase, etc.).

---

## Known Issues & Roadmap

- [ ] Migrate from SQLite to a persistent database (PostgreSQL / Supabase)
- [ ] Add user notification system for reminders
- [ ] Improve mobile responsiveness
- [ ] Add multi-language support

---

## License

This project is for educational and personal use.