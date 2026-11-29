# CivicLens



CivicLens makes local government hearings easier to follow. It syncs hearing videos and transcripts from YouTube, uses an LLM to summarize each hearing, groups public comments by theme, and generates accountability summaries. Residents can see what was discussed and what the public said without watching hours of video.

> **Team project.** CivicLens was built by a 5-person team of UTRGV computer science students at the UTRGV ML/AI Hackathon 2026, where it won 1st place.

---

## Features

- **Hearing sync:** pulls hearing transcripts with the YouTube Transcript API, kept in sync with the video timeline
- **AI summaries:** summarizes hearings and public comments using Groq (LLaMA 3.3 70B)
- **Comment clustering:** groups public comments by theme, shown in an interactive Cytoscape.js visualization
- **Accountability scoring:** compares government decisions against public comments and labels each one as aligned, partial, or diverged
- **User roles:** Admin, Citizen, and Guest accounts with authentication
- **Deployment:** Dockerized Flask + PostgreSQL, live on Render with CI/CD

## Tech Stack

| Layer | Tools |
|---|---|
| Backend | Python, Flask, SQLAlchemy, Gunicorn |
| Database | PostgreSQL 16 |
| AI | Groq API (LLaMA 3.3 70B) |
| Data source | YouTube Transcript API |
| Frontend visualization | Cytoscape.js |
| DevOps | Docker, Docker Compose, GitHub Actions, Render |

## Run It Locally (Docker)

1. Install and start [Docker Desktop](https://www.docker.com/products/docker-desktop/).
2. Clone the repo:
   ```bash
   git clone https://github.com/Jwizzlee/CivicLens.git
   cd CivicLens
   ```
3. Create a `.env` file in the project root:
   ```env
   SECRET_KEY=your-secret-key
   GROQ_API_KEY=your-groq-api-key
   YOUTUBE_API_KEY=your-youtube-api-key
   ```
4. Build and start the containers:
   ```bash
   docker compose up --build
   ```
   This starts two containers:
   - `web`: the Flask app (Gunicorn) at **http://localhost:5001**
   - `db`: PostgreSQL 16 with a persistent volume
5. (Optional) Create an admin user:
   ```bash
   docker compose exec web flask seed-admin
   ```
6. Stop everything:
   ```bash
   docker compose down
   ```

## CI/CD

- **CI:** a GitHub Actions workflow (`.github/workflows/ci.yml`) runs on every push. It installs dependencies, checks that all Python files compile, and runs flake8 for critical errors.
- **CD:** Render auto-deploys on every push to the main branch. The app runs on Render's free tier, so it sleeps when inactive and takes a moment to wake up.

## Project Structure

```
CivicLens/
├── .github/workflows/   # CI pipeline
├── app/                 # Flask app: models, routes, templates, AI + YouTube services
├── config.py            # App configuration
├── run.py               # Entry point
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

## Team

Built at the UTRGV ML/AI Hackathon 2026 by:

- Gabriel Quiroga
- Luis Garcia
- Josue Torres
- Ryan Martinez
- Emiliano Prado

---

*Josue Torres · CS @ UTRGV · [josuetorresz9804@gmail.com](mailto:josuetorresz9804@gmail.com)*
