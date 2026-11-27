# CROPMITRA-1

A FastAPI-based web application for crop recommendation, weather lookup, water requirement guidance, and prediction tracking.

## Project Structure
- `main.py` — FastAPI backend and routes
- `db.py` — Database connection and logging
- `crop_model.pkl` & `scaler.pkl` — Trained machine learning model and feature scaler
- `Crop_recommendation.csv` — Dataset used for training/reference
- `index.html`, `prediction.html`, `dashboard.html` — Frontend pages
- `style.css`, `script.js`, `golden.jpg` — Styling, client logic, and hero image
- `project.ipynb` — Model exploration and training notebook

## Setup & Run Locally
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Set any required environment variables (such as API keys or database credentials) in your local environment.
3. Start the server:
   ```bash
   uvicorn main:app --reload
   ```
4. Open `http://127.0.0.1:8000` in your browser.
