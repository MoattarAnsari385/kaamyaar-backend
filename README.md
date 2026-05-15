# KaamYaar Backend

FastAPI backend for KaamYaar AI Service Orchestrator.

## Structure
- `app/` - Main application package.
  - `routers/` - FastAPI routers (endpoints).
  - `models/` - Pydantic models and database schemas.
  - `services/` - Business logic and orchestrations.
  - `utils/` - Utility functions.
- `tests/` - Pytest test cases.

## Installation

```bash
pip install -r requirements.txt
```

## Running the application

```bash
uvicorn app.main:app --reload
```

## Running tests

```bash
pytest
```
