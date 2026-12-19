# Election Results Explorer

Election Results Explorer is a Flask application for querying and presenting polling-unit, ward, LGA, and state-level election result data. It uses relational models to connect geographic units, parties, polling locations, and announced scores through a browser-based interface.

## Features

- Polling-unit result views with party scores and entry timestamps
- LGA-level party aggregation
- Relational data model for states, LGAs, wards, polling units, parties, and announced results
- Server-rendered pages using Jinja templates
- SQLite persistence through Flask-SQLAlchemy

## Stack

Python · Flask · Flask-SQLAlchemy · SQLAlchemy 2 · SQLite · Jinja2

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install flask flask-sqlalchemy
flask --app main run --debug
```

Open `http://127.0.0.1:5000`. The application expects its SQLite database at `instance/polls.db`; keep credentials and deployment secrets outside source control.
