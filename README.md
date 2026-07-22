# FastAPI Tasks Project

This is a complete FastAPI backend project using Python and SQLite for managing tasks.

## Why SQLite?
SQLite was chosen for this project because:
- **Zero-config**: It requires no separate server process or setup.
- **Single file**: The entire database is stored in a single cross-platform file on disk.
- **Persistent**: Data remains available across application restarts.

## Database Location
The database is located in the root of the project directory and is named `tasks.db`.

## How to Start the Project
1. Activate the existing virtual environment:
   ```powershell
   ..\myenv\Scripts\Activate.ps1
   ```
2. Run the FastAPI development server:
   ```powershell
   uvicorn main:app --reload
   ```
3. Open [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) in your browser to interact with the API endpoints.

## Example SQL Query
This API provides a `/stats` endpoint to compute statistics directly via SQL. The following SQL query is run to get the total task count:

```sql
SELECT COUNT(*) FROM tasks;
```

## Database Screenshot
![DB Browser](./db_screenshot.png)
