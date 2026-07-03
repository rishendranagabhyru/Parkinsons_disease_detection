# Parkinson's Disease Detection System

A full-stack Machine Learning web application that predicts the likelihood of Parkinson's Disease using vocal biomarkers. The application integrates multiple machine learning models with a Flask-based REST API and a responsive web interface for real-time predictions.

---

## Overview

This project analyzes voice-based biomedical features to determine whether a person is likely to have Parkinson's Disease. It provides an end-to-end workflow including data preprocessing, model training, hyperparameter optimization, and real-time prediction through an intuitive web application.

---

## Key Features

### Machine Learning

- Trains and evaluates multiple classification algorithms:
  - Logistic Regression
  - Decision Tree
  - Naive Bayes
  - K-Nearest Neighbors (KNN)
  - Support Vector Machine (SVM)
  - Random Forest
- Automatically downloads the Parkinson's dataset from the UCI Machine Learning Repository.
- Performs feature normalization using **StandardScaler**.
- Optimizes the KNN model using **GridSearchCV** with 5-fold cross-validation.
- Saves trained models for faster future execution.

### Backend

- Flask-based REST API for model training and prediction.
- Supports dynamic model selection.
- Provides real-time prediction with confidence scores.
- Loads previously trained models to reduce startup time.

### Frontend

- Responsive and modern user interface.
- Dark and light mode with persistent user preference.
- Sample data loading for quick testing.
- File upload support for CSV, JSON, and TXT files.
- Displays prediction probabilities and confidence metrics.

---

## Technologies Used

### Programming Languages
- Python
- HTML
- CSS
- JavaScript

### Frameworks & Libraries
- Flask
- Scikit-learn
- Pandas
- NumPy
- Requests

### Machine Learning Techniques
- StandardScaler
- GridSearchCV
- Cross Validation
- Classification Algorithms

---

## Model Information

### Input Features

The model analyzes **22 vocal biomarkers**, including:

- Fundamental frequency measures
- Jitter metrics
- Shimmer metrics
- Noise-to-Harmonics Ratio (NHR)
- Harmonics-to-Noise Ratio (HNR)
- RPDE
- DFA
- Spread1
- Spread2
- D2
- PPE

### Best Performing Model

| Parameter | Value |
|-----------|-------|
| Algorithm | K-Nearest Neighbors (KNN) |
| Accuracy | Approximately 85–90% |
| n_neighbors | 11 |
| weights | distance |
| metric | manhattan |

---

## Project Structure

```text
parkinsons-detection/
│
├── app.py                     # Flask application and ML pipeline
├── requirements.txt           # Project dependencies
├── AI_MODEL_INFO.md           # Technical documentation
├── SetupInstructions.md       # Setup guide
├── parkinsons_models.pkl      # Saved trained models
│
├── templates/
│   └── index.html             # Frontend interface
│
└── README.md
```

---

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd parkinsons-detection
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Application

Start the Flask server:

```bash
python app.py
```

During the first execution, the application will:

- Download the dataset
- Train all machine learning models
- Optimize the KNN classifier
- Save the trained models

Subsequent runs will load the saved models automatically for faster startup.

Open your browser and navigate to:

```
http://localhost:5000
```

---

## Usage

1. Launch the application.
2. Select one or more machine learning models for training.
3. Train the selected models.
4. Load sample data or upload your own dataset.
5. Choose a trained model.
6. Generate predictions and review confidence scores.

---

## Dataset

**Source:** UCI Machine Learning Repository

**Dataset:** Parkinson's Disease Dataset

The application automatically downloads the dataset during the initial setup.

---

## Future Enhancements

- Deep Learning model integration
- Explainable AI (SHAP/LIME) visualizations
- User authentication
- Cloud deployment using Docker and AWS
- Model performance dashboard
- Batch prediction support

---

## License

This project is intended for research purposes.
