# Topic 4: Long Short-Term Memory (LSTM)

This folder contains a complete assignment on building, training, and deploying a Long Short-Term Memory (LSTM) model for time-series forecasting of airline passengers.

## 📊 Dataset
*   **Source**: Seaborn's `flights` dataset (monthly international airline passenger numbers from 1949 to 1960).
*   **Task**: Forecast passenger numbers for a future horizon based on past sequences.

## 🧠 Model Architecture
*   **Framework**: TensorFlow/Keras
*   **Layers**:
    *   `LSTM` Layer (32 units, tanh/sigmoid activation)
    *   `Dense` Output Layer (1 unit)
*   **Optimizer**: Adam
*   **Loss**: Mean Squared Error (MSE)
*   **Sequence Length**: 12 months.

## 📂 Directory Files
*   `lstm.ipynb`: Jupyter notebook showcasing dataset preprocessing, LSTM sequence generation, training, and forecasting evaluation.
*   `lstm_model.keras`: Saved Keras model file containing the trained weights.
*   `app.py`: Streamlit application displaying forecasts on interactive charts.
*   `requirements.txt`: Python package requirements.

## 🚀 How to Run

1.  Navigate to this directory:
    ```bash
    cd "c:\Users\bsais\OneDrive\Desktop\aiml-ds\week 21\assignment\04_lstm"
    ```
2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Run the Streamlit application:
    ```bash
    streamlit run app.py
    ```
