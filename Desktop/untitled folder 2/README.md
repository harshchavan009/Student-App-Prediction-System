# Student Performance Prediction System

A Flask-based web application that predicts student performance using machine learning.

## Features

- Train a Linear Regression model on student data
- Predict student performance based on:
  - Previous Grades (0-100)
  - Attendance (0-100)
  - Study Hours (0-20)
- Server-side input validation
- Clean, responsive web interface

## Installation

1. Clone the repository:
```bash
git clone https://github.com/harshchavan009/Student-App-Prediction-System.git
cd Student-App-Prediction-System
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Run the application:
```bash
python app.py
```

2. Open your browser and navigate to:
```
http://127.0.0.1:5001
```

3. Enter the student data and click "Predict Performance" to get predictions

## How It Works

- The model is trained on 1000 randomly generated data points
- Model is saved as `model.pkl` for reuse
- The app uses scikit-learn's Linear Regression algorithm
- Predictions are clamped between 0-100

## Technologies Used

- Flask - Web framework
- scikit-learn - Machine learning library
- pandas - Data manipulation
- numpy - Numerical computing

## License

MIT
