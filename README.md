# Prédiction du Churn des Clients avec Machine Learning
Projet réalisé dans le cadre du cours de Machine Learning Pr. Fahd Kalloubi - Licence ISI S6 2026

## Présentation du Projet

Ce projet a pour objectif de prédire le churn des clients en utilisant différentes techniques de ML.
Le churn correspond aux clients qui quittent les services de l’entreprise.

L’objectif principal est d’analyser le comportement des clients et de construire des modèles capables de prédire si un client risque de quitter l’entreprise ou non.

Le projet comprend :

* L’analyse et la visualisation des données
* Le prétraitement des données
* Les modèles de classification
* Les techniques de clustering
* L’évaluation et la comparaison des modèles
* L’optimisation des hyperparamètres
* L’analyse ROC Curve et AUC

---

# Dataset

Dataset utilisé : **Telco Customer Churn Dataset**

Source : Kaggle

Le dataset contient plusieurs informations concernant les clients d’une entreprise de télécommunication, telles que :

* Le genre
* Le type de contrat
* Le service Internet
* Les charges mensuelles
* Les charges totales
* L’ancienneté du client
* Les méthodes de paiement
* Le statut du churn

Taille du dataset :

* 7043 lignes
* 21 colonnes

Variable cible :

* `Churn`
## Churn Distribution
![Churn Distribution](images/churn_distribution.png)

---

# Technologies Utilisées

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Jupyter Notebook

---

# Workflow du Projet

## 1. Analyse Exploratoire des Données (EDA)

Une analyse exploratoire des données a été réalisée afin de comprendre la structure du dataset et le comportement des clients.

Les opérations effectuées :

* Inspection du dataset
* Vérification des valeurs manquantes
* Analyse statistique
* Analyse des corrélations
* Visualisation des données

Les visualisations réalisées :

* Distribution du churn
* Contrat vs Churn
* Distribution des charges mensuelles
* Analyse de l’ancienneté des clients
* Heatmap des corrélations

---

## 2. Prétraitement des Données

Plusieurs techniques de prétraitement ont été appliquées avant l’entraînement des modèles :

* Suppression des colonnes inutiles (`customerID`)
* Conversion de `TotalCharges` en valeurs numériques
* Traitement des valeurs manquantes
* Encodage des variables catégorielles avec Label Encoding
* Standardisation des données avec StandardScaler

---

## 3. Modèles de ML

Les modèles de classification suivants ont été utilisés :

### Régression Logistique

Utilisée comme modèle de classification linéaire de base.

### Arbre de Décision

Utilisé pour analyser la classification basée sur des règles de décision.

### Random Forest

Utilisé comme méthode d’apprentissage par ensemble afin d’améliorer les performances.

---

# Évaluation des Modèles

Les modèles ont été évalués à l’aide des métriques suivantes :

* Accuracy Score
* Matrice de confusion
* Classification Report
* ROC Curve et Score AUC

## Résultats

| Modèle              | Accuracy |
| ------------------- | -------- |
| Logistic Regression | 0.815    |
| Decision Tree       | 0.724    |
| Random Forest       | 0.790    |

## Model Comparison
![Model Comparison](images/model_comparison.png)

La Régression Logistique a obtenu les meilleures performances sur ce dataset.

---

# Analyse ROC Curve

La courbe ROC ainsi que le score AUC ont été utilisés afin d’évaluer la capacité du modèle à distinguer les clients qui quittent l’entreprise de ceux qui restent.

## ROC Curve
![ROC Curve](images/roc_curve.png)

Le modèle a obtenu de bonnes performances de classification.

---

# Optimisation des Hyperparamètres

La méthode GridSearchCV a été utilisée afin d’optimiser le modèle Random Forest en ajustant plusieurs hyperparamètres :

* Le nombre d’arbres
* La profondeur maximale
* Le nombre minimal d’échantillons pour effectuer une séparation

Cette étape a permis d’améliorer l’optimisation globale du modèle.

---

# Clustering

La méthode K-Means a été appliquée pour effectuer une segmentation des clients.

## Clustering Results
![Clustering](images/kmeans_clustering.png)

Le clustering a permis d’identifier différents groupes de clients ayant des comportements similaires.

---

# Conclusion

Ce projet présente un workflow complet de ML appliqué à la prédiction du churn des clients.

Principaux résultats :

* La Régression Logistique a obtenu la meilleure performance avec une accuracy de 81.5%.
* Les clients ayant des contrats courts et des charges mensuelles élevées présentent un risque plus important de churn.
* Le prétraitement des données et la standardisation ont amélioré les performances des modèles.
* Le clustering a permis de segmenter les clients selon leurs comportements.