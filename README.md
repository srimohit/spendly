# Spendly

A personal expense tracker built with Flask and SQLite. Amounts are in rupees (₹).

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
