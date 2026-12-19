# Zomato-Capstone-Architecture
# Zomato Order Intelligence Platform

A capstone project exploring how machine learning and APIs can support food-delivery operations.
# Order Delivery, Cancellation Risk & Support Assistant

A FastAPI service backed by machine learning models and a customer-support knowledge base to estimate order delivery times, predict order cancellation risk, and answer common support questions.

## Project Goals

- **Estimate delivery time** from order, item, and delivery features.
- **Predict cancellation risk** so operations or support teams can intervene early.
- **Answer common customer-support questions** via a structured FAQ/knowledge lookup or retrieval endpoint.
- **Expose prediction and support features** through a clean, documented FastAPI service.

## Architecture

```text
Order data (CSV)
      |
      v
Data loading and feature engineering
      |
      +--> Delivery-time model
      |
      +--> Cancellation-risk model
                 |
                 v
        Saved model artifacts
                 |
                 v
          FastAPI application
          /       |         \
   Delivery ETA  Cancel risk  FAQ support
```

## Project Structure

```text
.
├── artifacts/               # Saved model binaries, preprocessors, and metrics
├── data/
│   └── orders.csv           # Source order dataset (CSV)
├── src/
│   ├── data/                # Data loading, cleaning, and feature engineering
│   ├── models/              # Training and evaluation scripts (ETA & cancellation)
│   ├── support/             # Support FAQ matching / retrieval logic
│   └── api/
│       └── main.py          # FastAPI app and endpoint definitions
├── tests/                   # Unit and API integration tests
├── requirements.txt         # Python dependencies
└── README.md
```
## Languages and tools

- **Python** — data processing, model training, and the FastAPI service
- **YAML** — GitHub Actions CI workflow
- **Markdown** — project documentation
- 
## Getting Started

### 1. Clone and install dependencies

```bash
git clone <your-repo-url>
cd <your-repo-name>
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Train models and save artifacts

Place your CSV dataset under `data/` (or update the data path in your config/script) and run the training pipeline to generate saved model artifacts:

```bash
python -m src.models.train_delivery_time
python -m src.models.train_cancellation_risk
```

### 3. Run the FastAPI server

```bash
uvicorn src.api.main:app --reload
```

Once running, open the interactive Swagger UI at **`http://127.0.0.1:8000/docs`** (or ReDoc at `/redoc`).

## API Endpoints

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/health` | Check API health and model artifact readiness |
| `POST` | `/predict/delivery-time` | Estimate delivery time from order and delivery features |
| `POST` | `/predict/cancellation-risk` | Estimate order cancellation probability / risk tier |
| `POST` | `/support/query` | Submit a customer-support question and get an answer |

### Example Requests

#### Health check

```bash
curl -X GET "[http://127.0.0.1:8000/health](http://127.0.0.1:8000/health)"
```

#### Estimate delivery time

```bash
curl -X POST "[http://127.0.0.1:8000/predict/delivery-time](http://127.0.0.1:8000/predict/delivery-time)" \
  -H "Content-Type: application/json" \
  -d '{
    "distance_km": 6.4,
    "item_count": 3,
    "order_hour": 19,
    "is_weekend": false
  }'
```

#### Predict cancellation risk

```bash
curl -X POST "[http://127.0.0.1:8000/predict/cancellation-risk](http://127.0.0.1:8000/predict/cancellation-risk)" \
  -H "Content-Type: application/json" \
  -d '{
    "order_value": 45.0,
    "item_count": 2,
    "payment_method": "card",
    "historical_cancellation_rate": 0.08
  }'
```

#### Query customer support

```bash
curl -X POST "[http://127.0.0.1:8000/support/query](http://127.0.0.1:8000/support/query)" \
  -H "Content-Type: application/json" \
  -d '{
    "question": "How can I cancel or update my delivery address?"
  }'
```

## Testing

```bash
pytest
```
## Environment Variables

Create a `.env` file in the project root (or set variables in your environment) if your scripts read configurable paths:

```env
DATA_PATH=data/orders.csv
DELIVERY_MODEL_PATH=artifacts/delivery_time_model.joblib
CANCEL_MODEL_PATH=artifacts/cancellation_risk_model.joblib
FAQ_DATA_PATH=src/support/faqs.json

## Notes & Next Steps

- Update the request/response schemas in `src/api/main.py` to match the exact feature columns in your `CSV` dataset.
- Add model versioning, logging, and containerization (`Dockerfile`) as you move toward production deployment.
