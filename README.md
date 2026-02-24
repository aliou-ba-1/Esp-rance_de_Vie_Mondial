# 🌍 Analyse Complète de l'Espérance de Vie Mondiale
### WHO Life Expectancy Data — 193 pays | 2000–2015

**Auteur :** Aliou BA — Master IA, Université Clermont Auvergne  
**Dataset :** [Life Expectancy Data (OMS/WHO) — Kaggle](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who)

---

## 📋 Présentation

Ce projet analyse les **déterminants de l'espérance de vie** à l'échelle mondiale à partir des données de l'Organisation Mondiale de la Santé (OMS). Il couvre 193 pays sur la période 2000–2015, et combine statistiques descriptives, tests d'hypothèses, régressions et réduction dimensionnelle pour identifier les facteurs clés du développement humain.

**Questions clés explorées :**
- Quels facteurs (éducation, économie, santé) influencent le plus l'espérance de vie ?
- Existe-t-il des différences significatives entre pays développés et en développement ?
- Peut-on prédire l'espérance de vie à partir de ces indicateurs ?

---

## 🗂️ Structure du Projet

```
├── analyse-complete-esperance-de-vie-mondial.ipynb   # Notebook principal
├── requirements.txt                                   # Dépendances Python
└── README.md                                          # Documentation
```

---

## 🔍 Contenu de l'Analyse

### 1. Préparation des Données
- Chargement et exploration initiale (2938 lignes × 22 colonnes)
- Nettoyage : gestion des valeurs manquantes, imputation par médiane
- Classification des variables (quantitatives / qualitatives)

### 2. Analyse Univariée
- Statistiques de position (moyenne, médiane, quartiles, déciles)
- Statistiques de dispersion (écart-type, variance, IQR, CV)
- Statistiques de forme (skewness, kurtosis)
- Visualisations : histogrammes, boxplots, Q-Q plots

### 3. Analyse Bivariée
- Matrice de corrélation (Pearson & Spearman)
- Nuages de points avec droites de régression
- Tests statistiques : test t, ANOVA, chi-2, test de Levene

### 4. Analyse Multivariée (ACP)
- Réduction dimensionnelle avec PCA (scikit-learn)
- Visualisation des individus et variables dans le plan factoriel
- Interprétation des composantes principales

### 5. Modélisation Prédictive
- Régression linéaire simple et multiple (statsmodels OLS)
- Modèles régularisés : Ridge, Lasso
- Random Forest & Gradient Boosting Regressor
- Évaluation : R², RMSE, MAE, cross-validation

---

## 📊 Principaux Résultats

| Facteur | Corrélation avec l'espérance de vie |
|---|---|
| Scolarité (Schooling) | Forte positive ↗️ |
| PIB par habitant (GDP) | Forte positive ↗️ |
| Mortalité adulte | Forte négative ↘️ |
| VIH/SIDA | Forte négative ↘️ |
| Indice de composition des revenus | Très forte positive ↗️ |

---

## 🛠️ Stack Technique

| Librairie | Usage |
|---|---|
| `pandas` / `numpy` | Manipulation et nettoyage des données |
| `matplotlib` / `seaborn` | Visualisation |
| `scipy.stats` | Tests statistiques |
| `statsmodels` | Régression OLS |
| `scikit-learn` | PCA, ML, évaluation des modèles |

---

## ⚙️ Installation & Utilisation

### 1. Cloner le dépôt
```bash
git clone https://github.com/aliou-ba-1/analyse-esperance-de-vie.git
cd analyse-esperance-de-vie
```

### 2. Installer les dépendances
```bash
pip install -r requirements.txt
```

### 3. Télécharger le dataset
Télécharger le fichier `Life Expectancy Data.csv` depuis [Kaggle](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who) et le placer dans le dossier du projet.

### 4. Lancer le notebook
```bash
jupyter notebook analyse-complete-esperance-de-vie-mondial.ipynb
```

---

## 📜 Certifications associées

Ce projet mobilise des compétences acquises lors des formations DataCamp suivantes :
- 📘 [Data Analyst in Python](https://www.datacamp.com/tracks/data-analyst-with-python) — Mai 2025
- 📗 [Statistics Fundamentals in Python](https://www.datacamp.com/tracks/statistics-fundamentals-with-python) — Mai 2025
- 📙 [Supervised Learning with scikit-learn](https://www.datacamp.com/courses/supervised-learning-with-scikit-learn) — Janvier 2026

---

## 📬 Contact

**Aliou BA** — Master IA, Université Clermont Auvergne  
[LinkedIn](https://www.linkedin.com/in/aliou-ba-81439a188) · [GitHub](https://github.com/aliou-ba-1)
