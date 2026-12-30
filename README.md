# Expense Tracker App

A lightweight desktop Expense Tracker built with **Python**, **PyQt6**, and **SQLite** for logging, viewing, and managing daily expenses.

## Features
* **Add Expenses:** Log expenses with a date picker, category dropdown (`Food`, `Rent`, `Bills`, `Entertainment`, `Shopping`, `Other`), numeric amount validation, and description.
* **Persistent Local Storage:** Automatically creates and saves records to a local SQLite database (`expense.db`).
* **Delete Records:** Select any row in the table and delete it with a confirmation prompt.
* **Clean Desktop UI:** Styled with Qt Style Sheets (QSS) and auto-stretching table columns.

## Project Structure
```text
expense-tracker/
├── main.py        # Application entry point and database initialization
├── app.py         # PyQt6 GUI layout, QSS styling, and event handlers
├── db.py          # SQLite database setup and CRUD queries
├── .gitignore     # Excludes virtual environments, cache, and local .db files
└── README.md      # Project documentation
```

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/sammy-yayy/expense-tracker.git
   cd expense-tracker
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv .venv
   # On Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   # On macOS/Linux:
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install PyQt6
   ```

4. **Run the application**
   ```bash
   python main.py
   ```
