# 🚀 Complete ML Project Lifecycle: MLFlow, DagsHub, and BentoML

Welcome to the **Complete Machine Learning Project Lifecycle** directory! This folder is **Module 25** of the [Complete Data Science With Machine Learning And NLP 2024](https://github.com/krishnaik06/Complete-Data-Science-With-Machine-Learning-And-NLP-2024) repository by Krish Naik. 

This section focuses on bridging the gap between training a model and productionizing it. It demonstrates how to seamlessly integrate **Experiment Tracking**, **Model Registry**, and **Model Serving** using industry-standard MLOps tools.

---

## 🎯 Project Overview

In a real-world scenario, building a machine learning model is only 20% of the work. The remaining 80% involves tracking experiments, managing different model versions, and deploying the model robustly. 

This project demonstrates an **End-to-End MLOps Pipeline** where we:
1. Train a Machine Learning model.
2. Track hyperparameters, metrics, and artifacts using **MLflow**.
3. Host our MLflow tracking server remotely using **DagsHub**.
4. Package, containerize, and serve the model as a production-ready API using **BentoML**.

---

## 🛠️ Technologies & Tools Used

*   **Python 3.8+**: The core programming language.
*   **Scikit-Learn / Pandas / NumPy**: For data processing and model training.
*   **MLflow**: An open-source platform to manage the ML lifecycle, including experimentation, reproducibility, deployment, and a central model registry.
*   **DagsHub**: A GitHub-like platform built specifically for Machine Learning. It provides a free, remote MLflow Tracking Server to log experiments in the cloud.
*   **BentoML**: A unified model serving framework to easily package and deploy machine learning models as REST APIs or microservices.

---

## 🔄 The Architecture Lifecycle

1. **Data Ingestion & Preprocessing:** Raw data is cleaned and prepared for training.
2. **Model Training & Experimentation:** Multiple models are trained with different algorithms and hyperparameters.
3. **Tracking (MLflow + DagsHub):** Every run logs parameters (e.g., `alpha`, `l1_ratio`), metrics (e.g., `RMSE`, `R2 Score`), and the model artifacts to DagsHub's remote MLflow server.
4. **Model Registry:** The best-performing model is registered and transitioned to a "Production" stage.
5. **Model Packaging (BentoML):** The production model is saved into the BentoML local model store.
6. **Model Serving (BentoML):** A `service.py` script is used to expose the model via an API endpoint (a Swagger UI is automatically generated).

---

## 📂 Expected Directory Structure

```text
25-MLFlow Dagshub and BentoML-Complete ML Project Lifecycle/
│
├── data/                   # Raw and processed datasets
├── train.py                # Model training and MLflow tracking script
├── save_model_bento.py     # Script to save the trained model to BentoML
├── service.py              # BentoML API service definition
├── bentofile.yaml          # Configuration for building the Bento
├── requirements.txt        # Project dependencies
└── README.md               # Project documentation (This file)
