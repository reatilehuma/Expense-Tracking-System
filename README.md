# Expense Management System

A simple expense tracker made of a **Streamlit** frontend, a **FastAPI** backend and a **MySQL** database. You can record expenses for any day, then see where your money goes by category and by month.

## Features

- **Add / Update** – pick a date, view that day's expenses and add, edit or remove up to 5 entries (amount, category, notes).
- **Analytics by Category** – choose a date range and see total spend and percentage share per category, as a bar chart and a table.
- **Analytics by Months** – see total spend per month.

Categories: Rent, Food, Shopping, Entertainment, Other.

## Screenshots

| Add / Update | Analytics by Category | Analytics by Months |
|---|---|---|
| ![Add/Update](add_update_ui.png) | ![By category](analytics_by_category_ui.png) | ![By months](analytics_by_months_ui.png) |

## Project Structure

```
my_project_2_expense_management/
├── backend/
│   ├── server.py          # FastAPI app and endpoints
│   ├── db_helper.py       # MySQL queries (fetch, insert, delete, summaries)
│   ├── logging_setup.py   # Logger writing to server.log
│   └── server.log         # Generated log file
├── frontend/
│   ├── app.py                   # Streamlit entry point (3 tabs)
│   ├── add_update_ui.py         # Add/Update tab
│   ├── analytics_by_category.py # Analytics by Category tab
│   └── analytics_by_months.py   # Analytics by Months tab
├── tests/
│   ├── conftest.py        # Adds project root to sys.path
│   └── backend/test_db_helper.py
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.12+
- MySQL server running locally

Python packages (see [requirements.txt](requirements.txt)): streamlit, pandas, pytest, uvicorn, mysql-connector-python, requests, fastapi, pydantic.

## Database Setup

The backend connects to MySQL with the settings in `backend/db_helper.py`:

| Setting  | Value             |
|----------|-------------------|
| host     | `localhost`       |
| user     | `root`            |
| password | `root`            |
| database | `expense_manager` |

Create the database and table (columns inferred from the queries in `db_helper.py`; adjust types as needed):

```sql
CREATE DATABASE expense_manager;
USE expense_manager;

CREATE TABLE expenses (
    id INT AUTO_INCREMENT PRIMARY KEY,
    expense_date DATE NOT NULL,
    amount FLOAT NOT NULL,
    category VARCHAR(255) NOT NULL,
    notes VARCHAR(255)
);
```

> Change the credentials in `db_helper.py` to match your own MySQL setup. Avoid using the `root` account with a simple password outside of local development.

## Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/expense-management-system.git
   cd expense-management-system
   ```
2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the FastAPI server** (from the `backend` folder, since it imports `db_helper` directly)
   ```bash
   cd backend
   uvicorn server:app --reload
   ```
   The API is served at `http://localhost:8000` (interactive docs at `/docs`).
4. **Run the Streamlit app** (in a second terminal, from the project root)
   ```bash
   streamlit run frontend/app.py
   ```

## API Endpoints

| Method | Endpoint                 | Description |
|--------|--------------------------|-------------|
| GET    | `/expenses/{date}`       | Get all expenses for a date (`YYYY-MM-DD`). |
| POST   | `/expenses/{date}`       | Replace all expenses for a date with the list sent in the body. |
| POST   | `/analytics/`            | Total and percentage per category for `{start_date, end_date}`. |
| POST   | `/analytics_by_months/`  | Total amount per month. |

Example body for `POST /expenses/2024-08-01`:

```json
[
  { "amount": 10.0, "category": "Shopping", "notes": "Bought potatoes" },
  { "amount": 25.5, "category": "Food", "notes": "Lunch" }
]
```

Example body for `POST /analytics/`:

```json
{ "start_date": "2024-08-01", "end_date": "2024-08-05" }
```

## Running Tests

```bash
pytest
```

The tests in `tests/backend/test_db_helper.py` query the real `expense_manager` database, so MySQL must be running and contain the expected data (e.g. a "Bought potatoes" expense on 2024-08-15).

## Tech Stack

- [Streamlit](https://streamlit.io/) – frontend UI
- [FastAPI](https://fastapi.tiangolo.com/) + [Uvicorn](https://www.uvicorn.org/) – backend API
- [MySQL](https://www.mysql.com/) via `mysql-connector-python` – storage
- [pandas](https://pandas.pydata.org/) – data shaping for charts and tables
- [pytest](https://pytest.org/) – testing
