# library-management-system

A database-driven library management system built with Python, Flask and MySQL.

## Project Objectives
- Create a structured database for library management
- Design tables with proper primary and foreign keys
- Store categories, books, members and book issue records
- Run SQL queries for data retrieval and reporting
- Build one Flask web page that displays library dashboard data
- Prepare an ER diagram and normalization explanation

## Tools and Technologies
| Tool | Purpose |
|------|---------|
| VS Code | Development environment |
| Python | Backend programming language |
| Flask | Web application framework |
| MySQL (XAMPP) | Database server |
| SQLAlchemy / mysql-connector | Database access |
| draw.io | ER diagram creation |

## Database Tables
1. Categories
2. Books
3. Members
4. Book Issue Records

## Project Structure
- `database.sql`: database tables and data
- `dashboard.py`: analytics dashboard
- `screenshots/`: query results and dashboard images

## How to Run
1. Install Python and XAMPP, then start MySQL
2. Import the SQL file into phpMyAdmin
3. Run `pip install flask mysql-connector-python`
4. Run `python app.py`
5. Open http://127.0.0.1:5000
