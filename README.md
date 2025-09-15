# Online Booking Portal - Forecasting Component

Starter forecasting microservice for predicting daily ticket sales.

## Quick start (local)
1. Create venv and install:
   ```bash
   python -m venv venv
   source venv/bin/activate   # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Train models (example):
   ```bash
   python models/train_model.py --data data/sales.csv --out artifacts
   ```
3. Run API:
   ```bash
   uvicorn app.main:app --reload --port 8000
   ```
4. Example request:
   ```bash
   curl -X POST "http://localhost:8000/predict" -H "Content-Type: application/json" -d '{"start_date":"2025-09-20","periods":7}'
   ```
