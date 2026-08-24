# DataBloom-Tasks
# Assignment API

This project is a simple Assignment API built using FastAPI.

The API allows users to:

* Create assignments
* View all assignments
* View one assignment
* Delete assignments

Assignments are stored in memory using a Python list. No database is used, so assignments will be lost when the application is stopped.

## Installation

First, clone the repository and move into the project folder.

Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

Install the required packages:

```bash
pip install fastapi uvicorn
```

## Running the API

Start the FastAPI development server using:

```bash
fastapi dev Take-Home_Week2.py
```

The API will run locally at:

```text
http://127.0.0.1:8000
```

FastAPI automatically provides interactive documentation at:

```text
http://127.0.0.1:8000/docs
```

The `/docs` page can be used to test all the Assignment API endpoints.

## API Endpoints

| Method | Endpoint                | Purpose              |
| ------ | ----------------------- | -------------------- |
| POST   | `/api/assignments`      | Create an assignment |
| GET    | `/api/assignments`      | Get all assignments  |
| GET    | `/api/assignments/{id}` | Get one assignment   |
| DELETE | `/api/assignments/{id}` | Delete an assignment |

## Create an Assignment

Send a `POST` request to:

```text
/api/assignments
```

Example request:

```json
{
  "title": "Complete FastAPI exercise",
  "due_date": "2026-08-30",
  "done": false
}
```

The API automatically assigns an ID to the assignment.

Example response:

```json
{
  "id": 1,
  "title": "Complete FastAPI exercise",
  "due_date": "2026-08-30",
  "done": false
}
```

## Get All Assignments

Send a `GET` request to:

```text
/api/assignments
```

Example response:

```json
[
  {
    "id": 1,
    "title": "Complete FastAPI exercise",
    "due_date": "2026-08-30",
    "done": false
  },
  {
    "id": 2,
    "title": "Read Chapter 4",
    "due_date": "2026-09-01",
    "done": true
  }
]
```

## Get One Assignment

Send a `GET` request using the assignment ID:

```text
/api/assignments/1
```

Example response:

```json
{
  "id": 1,
  "title": "Complete FastAPI exercise",
  "due_date": "2026-08-30",
  "done": false
}
```

If the assignment does not exist, the API returns a `404 Not Found` response.

## Delete an Assignment

Send a `DELETE` request using the assignment ID:

```text
/api/assignments/1
```

Example response:

```json
{
  "message": "Assignment deleted successfully"
}
```

If the assignment does not exist, the API returns a `404 Not Found` response.

## Validation

The assignment title has two validation rules:

* The title must contain at least 3 characters.
* The title cannot contain more than 100 characters.

For example, the following request is invalid:

```json
{
  "title": "",
  "due_date": "2026-08-30",
  "done": false
}
```

FastAPI will return a `422 Unprocessable Entity` response because the title does not meet the minimum length requirement.

## Data Storage

Assignments are stored in memory using a Python list:

```python
assignments = []
```

This means the assignments only exist while the application is running. Restarting the API will clear all stored assignments.

## Technologies Used

* Python
* FastAPI
* Pydantic
