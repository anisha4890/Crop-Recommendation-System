# 🌱 Crop Recommendation System

A Machine Learning-based application that recommends suitable crops based on soil nutrients and environmental conditions.

## 📌 Project Overview

This project helps users identify suitable crops using important soil and weather parameters. It includes a Flask-based Web Application, an Android Application, and a Jupyter Notebook for machine learning development.

## ✨ Features

- Crop recommendation using Machine Learning.
- Soil nutrient-based prediction.
- Web-based user interface.
- Android application.
- Machine Learning model and data preprocessing.

## 📊 Input Parameters

- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- Temperature
- Humidity
- Soil pH
- Rainfall

## 🛠️ Technologies Used

- Python
- Machine Learning
- Flask
- NumPy
- Scikit-learn
- HTML
- Android Studio
- Jupyter Notebook

## 📁 Project Structure

```text
Crop-Recommendation-System/
│
├── Web-App/
│   ├── app.py
│   ├── templates/
│   │   └── index.html
│   ├── model.pkl
│   ├── standscaler.pkl
│   ├── minmaxscaler.pkl
│   ├── Crop_Recommendation.csv
│   └── requirements.txt
│
├── Android-App/
│
├── Notebook/
│   └── Crop_Recommendation_System.ipynb
│
└── README.md
```

## 🚀 Run Web Application

1. Clone this repository.
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Run the Flask application:

```bash
python app.py
```

4. Open your browser and visit:

```text
http://127.0.0.1:5000
```

## 🎯 Project Objective

To support better agricultural decision-making by recommending suitable crops based on soil and environmental conditions.

## 👩‍💻 Author

**Anisha Kumari**

GitHub: [anisha4890](https://github.com/anisha4890)
