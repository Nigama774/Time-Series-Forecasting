# Time-Series-Forecasting
Prediction of Google stock prices using LSTM Network
## Features

- Historical stock price forecasting
- Multivariate LSTM Neural Network
- Uses previous 60 trading days as input
- Predicts the next day's Open price
- Data normalization using MinMaxScaler
- Actual vs Predicted stock price comparison
- Model saved in .keras format
  
## Model Architecture

The model consists of:

- LSTM Layer (64 units)
- Dropout (0.2)
- LSTM Layer (64 units)
- Dropout (0.2)
- LSTM Layer (32 units)
- Dropout (0.2)
- Dense Output Layer

Input Shape:

(60, 5)

where

- 60 = Previous 60 trading days
- 5 = Open, High, Low, Close, Volume

Output:

Next day's Open price

## Dataset

The project uses the Google Stock Price dataset containing the following features:

- Date
- Open
- High
- Low
- Close
- Volume

### Training Dataset

- Historical Google stock prices

### Test Dataset

- Next 30 trading days used for forecasting
## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- 
## Results

Evaluation Metrics

| Metric | Value |
|---------|--------|
MAE : 29.967752635002142
RMSE: 31.70248140311097

The model successfully captures the overall trend of Google's stock price while using historical market information.
