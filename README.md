# Expense Tracker

 Overview
This is a minimal full-stack Expense Tracker application that allows users to:
- Add expenses
- View expenses
- Filter by category
- Sort by date (newest first)
- See total expenses

The system is designed to handle real-world conditions such as retries, duplicate submissions, and page refreshes.

## Tech Stack
- FastAPI
- SQLite
- HTML + JS

## Features
- Create expense
- Filter & sort
- Idempotent API
- Total calculation

## Run Backend
cd backend
pip install -r requirements.txt
uvicorn main:app --reload

## Open Frontend
Open frontend/index.html

