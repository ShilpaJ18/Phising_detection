# Phishing Website Detection Using Machine Learning

## Project Overview

Phishing websites are fraudulent websites designed to steal sensitive user information such as usernames, passwords, banking details, and personal information. This project uses Machine Learning techniques to detect whether a website is legitimate or phishing based on various URL and website-related features.

The system analyzes website characteristics and predicts whether the given website is safe or malicious, helping users avoid phishing attacks and improve cybersecurity awareness.

---

## Objectives

* Detect phishing websites using Machine Learning algorithms.
* Extract important URL and website features.
* Train and evaluate classification models.
* Improve cybersecurity by identifying malicious websites.
* Provide accurate predictions for unknown websites.

---

## Features

* Data preprocessing and cleaning
* Feature extraction from URLs
* Exploratory Data Analysis (EDA)
* Machine Learning model training
* Model evaluation and comparison
* Phishing website prediction
* Visualization of results
* Accuracy, Precision, Recall, and F1-Score analysis

---

## Dataset Information

The dataset contains website-related features such as:

* URL Length
* Presence of IP Address
* Use of HTTPS
* Prefix/Suffix in URL
* DNS Record
* Domain Registration Length
* Web Traffic
* Page Rank
* Google Index
* Statistical Reports

Target Variable:

* Legitimate Website (0)
* Phishing Website (1)

---

## Technologies Used

### Programming Language

* Python

### Libraries

* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

### Machine Learning Algorithms

* Logistic Regression
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)
* K-Nearest Neighbors (KNN)

### Development Environment

* Jupyter Notebook
* VS Code

---

## Project Workflow

```text
Dataset Collection
        ↓
Data Preprocessing
        ↓
Feature Engineering
        ↓
Exploratory Data Analysis
        ↓
Train-Test Split
        ↓
Model Training
        ↓
Model Evaluation
        ↓
Phishing Prediction
```

---

## Machine Learning Pipeline

### Data Preprocessing

* Handle missing values
* Remove duplicates
* Feature scaling
* Encode categorical features

### Exploratory Data Analysis

* Data visualization
* Correlation analysis
* Distribution analysis

### Model Training

* Split dataset into training and testing sets
* Train classification models
* Tune model parameters

### Model Evaluation

Metrics used:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

## Installation

### Clone Repository

```bash
git clone https://github.com/your-username/phishing-website-detection.git
cd phishing-website-detection
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

Windows:

```bash
venv\Scripts\activate
```

Linux/Mac:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run Project

```bash
jupyter notebook
```

Open:

```text
phishing_detection.ipynb
```

Run all cells to train the model and generate predictions.

---

## Results

The machine learning model successfully classifies websites as phishing or legitimate based on URL and website features.

Performance Metrics:

* Accuracy
* Precision
* Recall
* F1-Score

are used to compare model performance and select the best classifier.

---

## Applications

* Cybersecurity systems
* Browser security extensions
* Enterprise security monitoring
* Email phishing protection
* Fraud detection systems

---

## Future Enhancements

* Real-time URL scanning
* Browser extension integration
* Deep Learning-based phishing detection
* Hybrid Machine Learning models
* Explainable AI for prediction interpretation
* Real-time threat intelligence integration

---

## Conclusion

This project demonstrates how Machine Learning can be applied to cybersecurity problems by detecting phishing websites. By analyzing URL and website features, the system can identify malicious websites with high accuracy and help users avoid phishing attacks and online fraud.
