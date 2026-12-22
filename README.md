# Spendly — Personal Finance Tracker *(In Progress)*

> **Status:** Active Work in Progress — Authentication, session management, user profile pages, and **automated Pytest CI (passing on GitHub Actions)** are complete. Expense CRUD routes (`/expenses/add`, `/edit`, `/delete`) are currently stubbed for upcoming steps.

## Implemented Features
- User registration, login, logout, session handling, and password hashing (`Werkzeug`)
- User profile view, profile update, and password-change workflows
- Terms & Privacy templates and responsive dashboard CSS
- **Automated Testing & CI:** `pytest` suites (`tests/test_auth.py`, `tests/test_profile.py`) verified via GitHub Actions (`.github/workflows/ci.yml`, Python `3.13`, `py_compile` + `pytest -v` — **5/5 passing runs**)

## Tech Stack
Python, Flask `3.1.3`, SQLite3, Werkzeug `3.1.6`, HTML/CSS/JS, Pytest `8.3.5`, GitHub Actions

## Local Setup & Tests
```bash
git clone https://github.com/YogeshKshirsagar-2512/Spendly.git
cd Spendly
python -m venv .venv
pip install -r requirements.txt
pytest -v
python app.py   # Runs on http://127.0.0.1:5001 (dev debug mode — set FLASK_DEBUG=0 outside dev)
```

## Roadmap
- Complete expense CRUD routes (Steps 7–9) + category analytics charts
- Replace dev-only `debug=True` in `app.py` with environment-controlled configuration

## Author
**Yogesh Kshirsagar** — [GitHub](https://github.com/YogeshKshirsagar-2512)
