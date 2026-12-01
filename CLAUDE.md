# Project Conventions

> This file is read by every agent in the pipeline before taking any action.
> Fill in every section before running the IT Solution Architect.
> The more specific you are here, the less the agents have to guess.

---

## Project Overview

**Name:** [Project name]
**Description:** [One sentence — what this project does]
**Type:** [API / Web App / CLI tool / Data pipeline / Agent system / Other]
**Deployment Target:** [Local only / GitHub Pages / Railway / Render / AWS / Other]

---

## Tech Stack

| Technology | Role |
|------------|------|
| [Language] | [e.g. Primary language] |
| [Framework] | [e.g. Web framework] |
| [Other tools] | [Role] |

---

## File Structure

```
[project-name]/
├── [describe your intended structure here]
└── [or leave blank and let the Architect define it]
```

---

## Code Conventions

- **Language version:** [e.g. Python 3.11+, Node 20+]
- **Variable naming:** [e.g. snake_case for Python, camelCase for JS]
- **File naming:** [e.g. kebab-case, snake_case]
- **Function naming:** [e.g. snake_case, camelCase]
- **Class/model naming:** [e.g. PascalCase]
- **Error handling:** [e.g. Always use HTTPException with descriptive detail messages]
- **Logging:** [e.g. print() for now / use logging module / no logging in v1]

---

## Environment Variables

- All secrets and API keys MUST use environment variables
- Document all required env vars in `.env.example` with placeholder values
- NEVER hardcode `localhost`, API keys, passwords, or environment-specific URLs
- `.env` is always excluded from git via `.gitignore`

---

## Git Conventions

- **Branch naming:** `feature/[TASK-ID]-[short-description]`
- **Commit format:** `feat([scope]): [description] — [TASK-ID]`
- **No direct pushes to main** — all changes via pull requests

---

## Run & Verify

> The QA Agent reads this section to run your project and check each task the way a user would.
> If it is blank, QA has to ask. The PM will route the question to you.

- **Start command:** [e.g. `npm run dev` / `uvicorn app.main:app --port $PORT` / `python -m http.server $PORT`]
- **QA port:** [A port reserved for QA runs, different from your normal dev port — e.g. 4173]
- **Base URL:** [e.g. `http://localhost:4173`]
- **Ready check:** [URL or output that means the app is up — e.g. `GET /health` returns 200]
- **Test data / test accounts:** [Seed command, fixture files, or test credentials. Test values only — never real secrets]
- **Critical flows (smoke set):** [3-5 user journeys or endpoints that must never break — e.g. "home page loads", "log in", "GET /health returns 200". QA re-checks these on every task as part of regression testing]
- **Viewports:** [UI projects only — default is desktop 1280x800 and mobile 375x812]
- **Visual verification:** [Yes for anything with a browser UI / No for APIs, CLIs, and data pipelines]
- **Functional checks for non-UI projects:** [e.g. `curl` examples for each endpoint, or CLI commands with expected output]

---

## Review Standards

- All tasks must pass QA (runtime behavior and, for UI projects, visual verification against the acceptance criteria)
- All tasks must pass Code Review (acceptance criteria + convention compliance)
- All tasks must pass Security Review (no secrets, no hardcoded env values)
- QA reports are documented in `docs/qa/`; review findings in `docs/reviews/` and `docs/security-reviews/`

---

## Out of Scope (v1)

> List things that are explicitly NOT being built in this iteration.
> This prevents scope creep and keeps agents focused.

- [e.g. No authentication in v1]
- [e.g. No database — in-memory or flat file only]
- [e.g. No deployment — local development only]
