# 📦 InvTrack — Inventory & Cost Management System

A lightweight, easy-to-deploy Python inventory system built with Streamlit.

## Features
- **Dashboard** — KPI metrics, low-stock alerts, department cost chart
- **Inventory** — Add goods/services with variants, search/filter, adjust stock
- **Vendor Bills** — Create/track vendor bills, mark as paid, manage vendors
- **Consumption** — Record departmental consumption (auto-deducts stock)
- **Cost Notes** — Generate cost notes grouped by Department, Item, Month, or Vendor with CSV export

## Quick Start

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Run the app
```bash
streamlit run app.py
```

### 3. Open in browser
The app opens automatically at `http://localhost:8501`

## Deployment Options

### Streamlit Community Cloud (Free)
1. Push code to a GitHub repository
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Connect your repo and deploy in one click

### Docker
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 8501
CMD ["streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0"]
```

### Heroku / Railway / Render
Add a `Procfile`:
```
web: streamlit run app.py --server.port=$PORT --server.address=0.0.0.0
```

## Data Storage
- All data is stored in `inventory_data.json` (auto-created on first run)
- For production, replace the JSON file with a database (SQLite, PostgreSQL, etc.)

## Currency
Default currency is **NPR (Nepalese Rupee)**. Change `fmt_npr()` in `app.py` to use another currency.
