# SustainAI 🌿
### *Carbon-Conscious Air Quality Forecasting System*

![Status](https://img.shields.io/badge/Status-Research_Prototype-success)
![Stack](https://img.shields.io/badge/Stack-React_|_Flask_|_XGBoost-blue)
![XAI](https://img.shields.io/badge/Explainability-SHAP-orange)
![Sustainability](https://img.shields.io/badge/Emissions_Tracking-CodeCarbon-green)

## 📖 Overview
**SustainAI** is an advanced environmental monitoring system designed to predict PM2.5 air quality levels with high precision. Unlike traditional weather apps, SustainAI features a **Dual-Model Architecture** (Nowcasting & Forecasting) and prioritizes **Explainable AI** using SHAP Analysis, allowing users to understand exactly *which* pollutants and weather conditions are driving poor air quality.

Crucially, the project adheres to **Green AI** principles by tracking and optimizing the carbon footprint of its own machine learning training cycles using CodeCarbon.

## 📸 Interface

### 1. ML Prediction Hub
*Interactive playground to test the model with custom environmental parameters.*
![ML Prediction Interface](aiprediction.png)

### 2. Air Quality Analysis
*Real-time monitoring and pattern analysis of global air quality data.*
![Air Quality Analysis](airquality.png)

### 3. Explainability (XAI)
*SHAP analysis revealing how factors like $SO_2$ and Traffic ($NO_2$) impact pollution in specific cities.*
![SHAP Analysis](shap-sustainai.png)

### 4. Sustainability Dashboard
*Real-time tracking of the energy consumed and CO2 emitted by our model training pipelines.*
![Carbon Footprint](codecarbon-sustainai.png)

## ✨ Key Features
### 🌍 Dual-Model Prediction
* **Nowcast Model (R^2 > 0.85):** Uses an ensemble of **XGBoost & LightGBM** regressors to estimate current PM2.5 levels based on real-time sensor data.
* **Forecast Model (R^2 = ~ 0.60):** Predicts future air quality trends (t+1 hour) to help users plan outdoor activities.

### 🧠 Explainable AI (XAI)
Integrates **SHAP (SHapley Additive exPlanations)** to break down "Black Box" predictions.
* **Global Analysis:** Identifies that Carbon Monoxide and Latitude are the dominant predictors globally.
* **Local Explanations:** Shows why a specific city (e.g., Delhi) is experiencing a spike (e.g., high NO_2 from traffic vs. meteorological conditions).

### 🌱 Carbon-Conscious Computing
We track the ecological cost of our intelligence.
* **Library:** CodeCarbon
* **Metrics:** Tracks Energy (kWh), CO2 Emissions (kg), and Training Duration.
* **Goal:** To balance model accuracy with computational efficiency.

## 🛠️ Technical Architecture
* **Frontend:** React.js (Tailwind CSS) for a responsive, interactive dashboard.
* **Backend:** Flask (Python) serving REST APIs.
* **Machine Learning:**
    * **Ensemble:** Optimized XGBoost and LightGBM regressors.
    * **Training:** RandomizedSearchCV for hyperparameter tuning.
    * **Imputation:** SimpleImputer (Median strategy) for handling missing sensor data.
* **Data Source:** Global Weather Repository (Real-time meteorological data).

## 📊 Model Performance
*Metrics evaluated on a hold-out test set:*

| Model Type | Metric (R^2) | Best Performing Model and Description                 |
| :--- |:-------------|:------------------------------------------------------|
| **Nowcast** | **> 0.85**   | XGB, High-precision estimation of current conditions. |
| **Forecast** | **~ 0.60**   | XGB, Predictive modeling of future trends (t+1).      |

## 🚀 Installation & Usage

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/okaybhanusharma-afk/sustainai.git]
    cd sustainai
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Train the model (Optional):**
    *Retrains the classifier and generates new carbon footprint logs.*
    ```bash
    python train_model.py
    ```

4.  **Run the Web App:**
    ```bash
    python app.py
    ```
    Open your browser at `http://localhost:8000`.


5. **Configure and Run the Frontend npm:**
     ```bash
     python app.py
     ```
   


---
*Created by Bhanu Sharma*