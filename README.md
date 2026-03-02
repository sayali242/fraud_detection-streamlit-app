# Fraud Detection App

A Streamlit web app that predicts whether a financial transaction is likely fraudulent using a machine learning model (Logistic Regression pipeline).

## Project Structure

```
fraud detection/
├── fraud_detection.py      # Streamlit prediction app
├── Analysis_model.ipynb    # Jupyter notebook - EDA & model training
├── AIML Dataset.csv        # Training dataset
├── Fraud_detection_pipeline.pkl   # Trained model (generate via notebook)
├── requirements.txt
└── README.md
```

## Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/fraud-detection.git
   cd fraud-detection
   ```

2. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Generate the model** (if not included)
   - Open `Analysis_model.ipynb` in Jupyter
   - Run all cells to train and save `Fraud_detection_pipeline.pkl`

## Run the App

```bash
python -m streamlit run fraud_detection.py
```

Open the URL shown (default: http://localhost:8501) in your browser.

## How It Works

- Enter transaction details: type (PAYMENT, TRANSFER, CASH_OUT), amount, and sender/receiver balances
- Click **Predict** to get a fraud (1) or non-fraud (0) prediction
- The model uses a scikit-learn pipeline with preprocessing and Logistic Regression

## License

MIT
