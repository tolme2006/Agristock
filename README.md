Members: Andrei Antonio G. Silpao, Nathaniel Torres, Mark Anthony Puno (BSIT 3B)

Documents: [AgriStock_Concept_Paper_Scope_and_Limitations_Formatted (1).docx](./AgriStock_Concept_Paper_Scope_and_Limitations_Formatted%20(1).docx)



# AgriStock

A locally run, web-based Django livestock and farm management system for organizing animal profiles, tracking animal health records, and referencing livestock valuation data.

## Features
* **Livestock Inventory Management:** Add, view, update, delete, search, filter, and paginate animal profiles (tag ID, species, breed, sex, birth date, weight, status, location, acquisition cost, market price per kg, owner, and notes).
* **Animal Health Monitoring:** Record sickness types, medicine intake, treatment costs, quarantine start dates, and mortality details (cause and date of death).
* **Livestock Valuation Reference:** Browse standard weight ranges, price ranges per kilogram, valuation basis, and confidence indicators, with one-click JSON dataset export (`livestock_dataset.json`).
* **User Authentication & Administration:** Account registration and login (`apps/users`), plus superuser user-management tools.
* **General Information Records:** Manage farm announcements and general records with active/inactive status toggles (`apps/info`).

## Built With
* **Backend:** Python & Django (`mysite`, `apps/core`, `apps/livestock`, `apps/info`, `apps/users`)
* **Database:** MySQL / SQLite (`db.sqlite3`)
* **Frontend:** HTML, CSS, JavaScript, Tabler UI, ApexCharts, and Hotwire Turbo

## Getting Started

1. **Clone the repository and open the project folder:**
   ```bash
   git clone https://github.com
   cd Agristock/pro-v2
   ```

2. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1   # Windows PowerShell
   pip install django mysqlclient pytest
   ```

3. **Apply migrations and run the local server:**
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```
   *(Windows users can also double-click `run.bat` inside `pro-v2` to launch the server, or run `python manage.py seed_health_data` to load sample health records).*

4. **Open in browser:** Visit `http://127.0.0` and register an account.

## Running Tests
Run the included test suite using `pytest`:
```bash
pytest
```
