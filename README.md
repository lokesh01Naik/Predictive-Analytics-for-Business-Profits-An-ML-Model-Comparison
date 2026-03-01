 📊 Predictive Analytics for Business Profits: An ML Model Comparison

A machine learning web application that predicts company profit based on R&D, Administration, and Marketing spending. The project benchmarks five regression models to identify the best-performing algorithm, then exposes it via a Flask REST API connected to an interactive frontend.

---

## 🚀 Live Demo

> Frontend connects to the deployed API at: `https://pred-model-9m7m.onrender.com/predict`

---

## 📁 Project Structure

```
├── model.py                  # Model training, evaluation, and export
├── app.py                    # Flask REST API
├── best_model.pkl            # Serialized best-performing model
├── scaler.pkl                # Serialized StandardScaler
├── sample.html               # Frontend UI
├── script.js                 # Frontend logic (API calls)
├── styles.css                # Frontend styling
└── requirements.txt          # Python dependencies
```

---

## 🧠 Models Compared

| Model | Description |
|---|---|
| Linear Regression | Baseline linear model |
| Decision Tree | Depth-limited tree (max_depth=5) |
| Random Forest | Ensemble of 100 decision trees |
| Gradient Boosting | Sequential boosting (lr=0.1, 100 estimators) |
| XGBoost | Optimized gradient boosting framework |

All models are evaluated on **MAE**, **MSE**, and **R² Score**. The model with the highest R² is automatically saved as `best_model.pkl`.

---

## ⚙️ How It Works

1. **Training (`model.py`)**: Loads a dataset of 1,000 companies, trains all five models, evaluates them, and serializes the best one along with the scaler.
2. **API (`app.py`)**: A Flask server loads the saved model and scaler, accepts POST requests with spend values, scales the input, and returns a predicted profit.
3. **Frontend (`sample.html` + `script.js`)**: A clean web form sends user inputs to the API and displays the predicted profit.

---

## 📦 Installation

### Prerequisites
- Python 3.8+
- pip

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/your-username/Predictive-Analytics-for-Business-Profits.git
cd Predictive-Analytics-for-Business-Profits

# 2. Install dependencies
pip install -r requirements.txt

# 3. Train the model (requires dataset)
python model.py

# 4. Start the Flask API
python app.py
```

The API will start at `http://localhost:8080`.

---

## 🔌 API Reference

### `GET /`
Health check — confirms the server is running.

**Response:**
```json
{ "message": "Flask API is running!" }
```

---

### `POST /predict`
Predicts profit based on company spending.

**Request Body:**
```json
{
  "rdSpend": 150000,
  "adminSpend": 120000,
  "marketingSpend": 300000
}
```

**Response:**
```json
{
  "predictedProfit": 182456.73
}
```

---

## 🌐 Frontend Usage

Open `sample.html` in a browser. Enter values for R&D Spend, Administration, and Marketing Spend, then click **Predict Profit** to see the result.

> **Note:** The frontend is pre-configured to call the hosted API. To use a local server, update the fetch URL in `script.js` to `http://localhost:8080/predict`.

---

## 📊 Dataset

The model is trained on a dataset of **1,000 companies** with the following features:

| Feature | Description |
|---|---|
| `R&D Spend` | Research & Development expenditure ($) |
| `Administration` | Administrative overhead ($) |
| `Marketing Spend` | Marketing expenditure ($) |
| `Profit` | Target variable — company profit ($) |

---

## 🛠️ Tech Stack

- **Backend:** Python, Flask, scikit-learn, XGBoost, joblib
- **Frontend:** HTML, CSS, JavaScript (Fetch API)
- **Deployment:** Render

---

## 📋 Requirements

```
Flask
numpy
joblib
gunicorn
flask-cors
scikit-learn
xgboost
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---
