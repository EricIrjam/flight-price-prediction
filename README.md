

L'objectif de ce projet est de prédire le prix des billets d'avion en fonction de diverses caractéristiques telles que la date de réservation, la durée du vol, le nombre d'escales, etc. Nous allons effectuer une analyse exploratoire des données (EDA) pour comprendre les relations entre les différentes variables et le prix des billets. Ensuite, nous construirons un modèle prédictif pour estimer le prix des billets en fonction des caractéristiques disponibles.

Le dataset `Clean_Dataset.csv` provient de Kaggle, et est disponible [ICI](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction).

<br>

<div align="center">

<img src="https://github.com/user-attachments/assets/4f74dcb8-b636-48c9-b1fd-8dcd3b8c84fb" alt="Logo" height="120">

# ✈️ Prédiction du prix des billets d'avion

### Machine Learning Regression Project

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Matplotlib](https://img.shields.io/badge/EDA-Visualization-yellow)
![Status](https://img.shields.io/badge/Status-Completed-success)

</div>

---

## 📌 Objectif du projet

Ce projet vise à prédire le prix des billets d'avion à partir de variables telles que :

- Date de réservation
- Durée du vol
- Nombre d’escales
- Compagnie aérienne
- Ville de départ / arrivée

L’objectif est de construire un modèle de régression capable d’estimer le prix avec précision afin d’optimiser la prise de décision tarifaire.

---

## 📊 Dataset

- Source : Kaggle  
- Nom : `Clean_Dataset.csv`  
- Lien : [Flight Price Prediction Dataset](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction)

---

## 🔍 Analyse Exploratoire (EDA)

- Analyse de corrélation
- Distribution des prix
- Impact du nombre d’escales
- Influence de la durée du vol
- Effet des compagnies aériennes

---

## 🧠 Modélisation

### 🔹 Modèles testés

- Linear Regression
- Random Forest Regressor
- Gradient Boosting
- XGBoost

### 🔹 Pipeline utilisé

- Preprocessing (encoding, scaling)
- Feature Engineering
- Cross-validation
- GridSearchCV

---

## 📈 Résultats

Les modèles ont été évalués par **validation croisée (Cross-Validation)** à l’aide des métriques suivantes :

- **MAE** (Mean Absolute Error)
- **RMSE** (Root Mean Squared Error)
- **R²** (Coefficient de détermination)

| Modèle | RMSE (CV) | MAE (CV) | R² (CV) |
|--------|------------|------------|------------|
| Linear Regression | 6809 | 4526 | 0.91 |
| Ridge Regression | 6809 | 4526 | 0.91 |
| Random Forest | **2791** | **1119** | **0.98** |
| Dummy Regressor | 22696 | 19757 | ~0.00 |

> 🎯 **Le RandomForestRegressor offre les meilleures performances**, avec un R² ≈ 0.98 et une MAE significativement plus faible que les modèles linéaires.

---

### 🔍 Analyse des résultats

- Les modèles linéaires (**Linear Regression** et **Ridge**) présentent des performances similaires.
- Le **DummyRegressor** confirme que le problème n’est pas trivial et que les modèles apprennent une structure réelle dans les données.
- Le **Random Forest** capture efficacement les relations non linéaires et les interactions entre variables, ce qui explique son gain de performance significatif.

---

### 🏆 Modèle retenu

Le **RandomForestRegressor** a été retenu comme modèle final du projet pour la prédiction des prix des billets d’avion.


---

## 📸 Aperçu du projet

<p align="center">
  <img src="assets/Prediction_prix_billets_avions.png" alt="Aperçu du modèle" width="85%">
</p>

---

## ⚙️ Technologies utilisées

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib / Seaborn
- Jupyter Notebook

---

## 📂 Structure du projet

```
project_flight_price/
│
├── data/
│   └── Clean_Dataset.csv
│
├── assets/
│   └── Prediction_prix_billets_avions.png
│
├── flight-price.ipynb
├── README.md
```


---

## 🚀 Améliorations futures

- Déploiement via Streamlit
- API FastAPI
- Monitoring des performances
- Optimisation des hyperparamètres via Bayesian Optimization

---

## 👤 Auteur

Eric Majri  
Data Scientist | Machine Learning | MLOps  

🔗 [LinkedIn](https://www.linkedin.com/in/eric-majri)  
🔗 [GitHub](https://github.com/EricIrjam)


---
