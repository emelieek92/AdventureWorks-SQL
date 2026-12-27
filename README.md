
# AdventureWorks SQL Analysis

## Project Overview

This project analyzes sales data from the AdventureWorks2025
database using SQL Server, Python and Jupyter Notebook.

The purpose is to investigate sales performance across
product categories, time periods and sales territories.

## Analyses

1. Sales by Product Category
2. Monthly Sales
3. Sales by Territory

The project also includes database relationships, data
validation, control calculations and a discussion of
indexing and query performance.

## Analysis Period

May 30, 2022 – June 29, 2025.

## Technologies

- Microsoft SQL Server 2025
- SQL Server Management Studio (SSMS)
- Python 3.14
- Jupyter Notebook
- Visual Studio Code
- Pandas
- Matplotlib
- SQLAlchemy
- PyODBC

## Project Files

- `AdventureWorks_Analysis.ipynb` – Main analysis and report.
- `requirements.txt` – Python dependencies.
- `.gitignore` – Files excluded from version control.
- `README.md` – Project documentation.

## Setup and Usage

1. Restore the AdventureWorks2025 database in SQL Server.
2. Ensure that Microsoft ODBC Driver 18 for SQL Server is installed.
3. Create and activate a Python virtual environment.
4. Install the required Python packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Open `AdventureWorks_Analysis.ipynb`.
6. Select the Python virtual environment as the notebook kernel.
7. Configure the database connection in the connection cell.
8. Run all notebook cells from top to bottom.

## Database Connection

The project uses a local SQL Server instance with Windows
Authentication.

Connection settings may need to be adjusted depending on
the user's environment.

No database passwords or database backup files are included
in the repository.

## Educational Purpose

This project was developed as part of the Data Scientist
program at EC Utbildning.
