Dispute Triage: First Response Within SLA

Scenario: The bank has a dispute resolution system in place for the customer transaction disputes pertaining to UPI and Cards.

Solution :

Dispute Priority Engine + SLA Bot + Automated Ingest System

A complete end-to-end automated dispute triage system built using FastAPI, APScheduler, pandas, and a browser-based dashboard.

This system ingests Excel files, computes priority scores, updates SLA automatically per day, clusters similar disputes, and displays everything in a live dashboard

HOW TO RUN:

Create a virtual env
python -m venv venv

Install dependencies
pip install -r requirements.txt

Start the server
uvicorn main:app --reload

Viewing the Dashboard
Visit: http://127.0.0.1:8000/dashboard
