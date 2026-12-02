# AI-Powered Software Testing Assistant

An LLM-powered backend that analyzes uploaded source code and generates quality
reports, test cases, security audits and documentation.

**Live demo:** https://ai-testing-assistant-frontend.onrender.com
**Demo login:** `bob@gmail.com` / `bob123`
*(The free server sleeps when idle, so the first load can take 30-60 seconds.)*

## Features
- Code quality and complexity assessment with plain-English explanations
- Test case generation: positive, negative, boundary and edge cases
- Security vulnerability report with severity scoring
- Auto-generated documentation
- AI chat assistant with conversation memory
- Pasted code, single-file upload and multi-file ZIP upload
- JWT authentication with per-user project ownership
- Downloadable PDF and JSON reports

## Tech Stack
FastAPI, PostgreSQL, SQLAlchemy, Groq API (LLM), JWT, HTML/CSS/JavaScript, deployed on Render.

## How It Works
1. User registers and logs in and receives a JWT.
2. User submits code (paste, file or ZIP).
3. Backend sends structured prompts to the LLM through the Groq API.
4. The response is parsed and validated, then stored in PostgreSQL.
5. Results are shown in the UI and can be downloaded as a report.



## Run Locally
git clone https://github.com/YashNaik402p/ai-testing-assistant-backend.git
cd [folder]
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env     # then fill in the values
uvicorn app.main:app --reload

### Environment variables
DATABASE_URL=
JWT_SECRET_KEY=
GROQ_API_KEY=

## Limitations and Future Work
- Free-tier hosting, so cold starts
- Not yet containerized (Docker planned)


## Author
Yash Naik | naikyash556@gmail.com
