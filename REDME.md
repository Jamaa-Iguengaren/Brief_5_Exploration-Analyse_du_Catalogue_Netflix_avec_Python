# 📊 Netflix Catalogue Analysis Project

## 🏢 Contexte du projet

Dans le cadre de mon rôle en tant que Data Analyst pour une plateforme de streaming, 
ce projet vise à analyser le catalogue Netflix afin d’identifier :

- 🎬 Les tendances et performances des contenus  
- 🎥 La répartition des Films vs Séries  
- 🌍 Les pays de production  
- 🎭 Les genres dominants  
- 🔞 La classification d’âge des contenus  
- 📈 L’évolution du catalogue dans le temps  

L’objectif final est de produire :
1. Un rapport analytique complet
2. Un futur dashboard interactif sur Power BI

---

## 🎯 Objectifs du projet

- Explorer et analyser le dataset Netflix avec Python et Pandas
- Nettoyer et préparer les données pour l’analyse
- Produire des visualisations pertinentes avec Matplotlib et Seaborn
- Répondre aux questions métier liées au catalogue
- Identifier des insights clés pour la direction
- Préparer les données pour un dashboard Power BI

---

## 🛠️ Technologies utilisées

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook
- Power BI

---

## 🗂️ Étapes du projet

---

### 1️⃣ Exploration des données (EDA)

Objectif : comprendre la structure et la qualité du dataset.

Actions réalisées :

- Analyse de la structure (`info()`, `describe()`)
- Identification des valeurs manquantes (director, country, rating…)
- Analyse des distributions (films vs séries, genres, pays)
- Détection des doublons
- Visualisations exploratoires (histogrammes, countplots, boxplots)

---

### 2️⃣ Nettoyage et préparation des données

Objectif : rendre les données exploitables pour l’analyse et le dashboard.

Actions réalisées :

- Gestion des valeurs manquantes
- Suppression des doublons
- Transformation des colonnes multi-valeurs (country, listed_in)
- Création de colonnes dérivées :
  - Année d’ajout
  - Mois d’ajout
  - Durée en minutes
- Harmonisation des formats (dates, durée, type)

---

### 3️⃣ Analyse métier & Visualisations

Questions analysées :

- 📊 Répartition des contenus par classification d’âge
- 🎬 Proportion Films vs Séries
- 📅 Nombre de contenus ajoutés par année
- 📈 Évolution du catalogue dans le temps
- 🌍 Productions par pays
- 🎭 Analyse des genres dominants
- 📌 Nombre de séries entre 2011 et 2021

Visualisations utilisées :

- Bar Charts
- Pie Charts
- Line Charts
- Count Plots
- Heatmaps

---

### 4️⃣ Insights clés

- Identification des genres les plus dominants
- Analyse des pays les plus producteurs
- Évolution croissante du catalogue après 2015
- Domination des films par rapport aux séries
- Corrélation entre pays et classification d’âge

Un résumé analytique est produit pour faciliter la prise de décision stratégique.

---

### 5️⃣ Dashboard Power BI (Phase suivante)

Objectif : création d’un dashboard interactif avec :

- Filtres dynamiques (type, pays, genre, année)
- KPIs clés
- Graphiques dynamiques
- Vue synthétique pour la direction

Les transformations Power BI restent cohérentes avec celles effectuées en Python.


---

## 🚀 Résultat attendu

Un rapport analytique complet + un dashboard interactif permettant :

- Une meilleure compréhension du catalogue
- Une aide à la décision stratégique
- Une vision claire des tendances du contenu

---



