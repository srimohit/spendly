<img src="assets/banner.svg" alt="Spendly, a personal expense tracker in rupees" width="100%">

# Spendly

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3B6E8F?style=flat-square&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

A personal expense tracker built with Flask and SQLite. Amounts are in rupees (₹).

<img src="assets/landing.png" alt="Spendly landing page" width="100%">

<sub>The landing page. The figures in its preview are examples.</sub>

Spendly is being built in steps, so some features are still to come.

| Feature | Status |
|---|---|
| Landing, terms and privacy pages | Done |
| SQLite database with sample data | Done |
| Login and logout with hashed passwords | Done |
| Registration | Page only, the form is not processed yet |
| Profile page | Planned |
| Add, edit and delete expenses | Planned |

## Tech stack

Python, Flask, SQLite (standard `sqlite3` module, no ORM), Jinja2, plain CSS and JavaScript, pytest.

## Run it locally

```bash
git clone https://github.com/srimohit/spendly.git
cd spendly
python3 -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open http://localhost:5001. The first run creates `expense_tracker.db` with a demo user:

- Email: `demo@spendly.com`
- Password: `demo123`

This setup is for local use only: debug mode is on and the demo login is public. Set the `SECRET_KEY` environment variable to replace the default session key.

## Tests

```bash
pytest
```

The tests cover the database layer: tables, constraints, sample data and password hashing.

## Project layout

```
app.py          all routes
database/db.py  tables, sample data and queries (all SQL lives here)
templates/      Jinja2 pages, based on base.html
static/         CSS and JavaScript
tests/          pytest tests
.claude/        feature specs and Claude Code commands used to build the app
```
