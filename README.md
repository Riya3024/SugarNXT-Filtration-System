Project Overview

SugarNXT is an AI-powered monitoring system designed to optimize the sugar filtration process in sugar manufacturing plants.
The system collects filtration process parameters such as turbidity, pressure, flow rate, temperature, clarifier load, and impurity index and analyzes them using machine learning models.

It provides real-time monitoring, predictive clogging detection, sugar recovery prediction, alerts, and optimization recommendations through an interactive SCADA-style dashboard.

Project Overview
SugarNXT is an AI-powered monitoring system designed to optimize the sugar filtration process in sugar manufacturing plants.
The system collects filtration process parameters such as turbidity, pressure, flow rate, temperature, clarifier load, and impurity index and analyzes them using machine learning models.

It provides real-time monitoring, predictive clogging detection, sugar recovery prediction, alerts, and optimization recommendations through an interactive SCADA-style dashboard.
AI-Based Predictive Maintenance

Filter clogging prediction using Random Forest Classifier

Sugar Recovery Prediction

Predicts expected sugar recovery percentage using Random Forest Regressor

⚠ Smart Alert System

Detects abnormal conditions like:

High turbidity

High pressure

Clarifier overload

Filter clogging

AI-Based Predictive Maintenance

Filter clogging prediction using Random Forest Classifier

Sugar Recovery Prediction

Predicts expected sugar recovery percentage using Random Forest Regressor

⚠ Smart Alert System

Detects abnormal conditions like:

High turbidity

High pressure

Clarifier overload

Filter clogging

System Architecture
Dataset / Sensor Simulation
        │
        ▼
FastAPI Backend
        │
        ├── Data Processing
        ├── Predictive Maintenance Model
        ├── Sugar Recovery Model
        ├── Alert Engine
        └── Optimization Engine
        │
        ▼
REST API Endpoints
        │
        ▼
Frontend SCADA Dashboard
(Charts + Gauges + Alerts + Process Flow)

Technologies Used
Technology	Purpose
Python	Backend development
FastAPI	API framework
Pandas	Data processing
Scikit-learn	Machine learning models
Joblib	Model storage
HTML	Frontend structure
CSS	Dashboard styling
JavaScript	Frontend logic
Chart.js	Data visualization
Gauge.js	Sensor gauge display
📂 Project Structure
SugarNXT-Filtration-System
│
├── backend
│   ├── main.py
│   ├── simulation.py
│   ├── predictive_maintenance.py
│   ├── optimization.py
│   ├── fouling_detection.py
│   ├── recovery_prediction.py
│
├── ml_models
│   ├── clog_model.pkl
│   ├── recovery_model.pkl
│
├── frontend
│   ├── index.html
│   ├── style.css
│   ├── dashboard.js
│
├── dataset
│   ├── sugar_filtration_synthetic_dataset.csv
│
└── README.md
⚙ Installation & Setup
1️⃣ Run Backend Server

Navigate to backend folder:

cd backend
uvicorn main:app --reload

Backend will run on:

http://127.0.0.1:8000
4️⃣ Run Frontend

Open the frontend folder and run:

python -m http.server 5500

Then open:

http://localhost:5500

or use Live Server in VS Code.

📊 Dashboard Features

The dashboard shows:

Sensor Gauges

Process Charts

System Status

AI Clog Risk

Optimization Recommendations

Fouling Detection

Predicted Sugar Recovery

Failure Alerts

Plant Process Flow


