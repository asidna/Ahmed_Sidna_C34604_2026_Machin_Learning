# TP Machine Learning – Régression Linéaire et Logistique

## Présentation générale
Ce dépôt GitHub contient la correction du travail pratique de Machine Learning réalisé durant l’année universitaire 2026.  
L’objectif principal est de mettre en œuvre des **algorithmes de Machine Learning Supervisé (MLS)** afin de résoudre des problèmes de **régression** et de **classification**, en suivant une démarche méthodologique rigoureuse.

---

## Organisation du dépôt
Le dépôt est structuré comme suit :

- `notebook.ipynb` : notebook Python contenant l’implémentation complète du TP
- `rapport.pdf` : rapport synthétique présentant les choix méthodologiques et l’analyse des résultats
- `README.md` : description des étapes suivies et des algorithmes utilisés

---

## Méthodologie adoptée

Le travail a été réalisé en suivant les étapes classiques d’un projet de Machine Learning supervisé :

1. Compréhension du problème et des données  
2. Préparation et nettoyage des données  
3. Analyse exploratoire et visualisation  
4. Choix et entraînement des modèles  
5. Évaluation des performances  
6. Interprétation des résultats  

---

## Modèle 1 : Régression Linéaire

### Jeu de données utilisé
Le modèle de régression linéaire est appliqué au jeu de données **Medical Insurance Cost**, qui contient les informations de 1 338 individus assurés aux États-Unis.

Les variables disponibles décrivent des caractéristiques démographiques et médicales (âge, sexe, IMC, tabagisme, etc.), tandis que la variable cible `charges` représente le coût de l’assurance médicale.

---

### Prétraitement des données
- Séparation entre variables explicatives et variable cible
- Encodage des variables catégorielles par One-Hot Encoding
- Vérification de la cohérence des données

---

### Algorithme utilisé
La **régression linéaire** est un algorithme de Machine Learning supervisé permettant de modéliser la relation entre une variable continue et plusieurs variables explicatives.

Le modèle est basé sur l’équation :

\[
y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_n x_n
\]

L’implémentation est réalisée à l’aide de la classe `LinearRegression` de la bibliothèque **scikit-learn**.

---

### Évaluation du modèle
Les performances du modèle sont mesurées à l’aide de :
- l’erreur quadratique moyenne (MSE)
- le coefficient de détermination (R²)

Ces métriques permettent d’évaluer la précision du modèle et sa capacité à expliquer la variabilité des données.

---

## Modèle 2 : Régression Logistique

### Jeu de données utilisé
La régression logistique est appliquée au dataset **Iris**, transformé en un problème de classification binaire.

---

### Objectif
Prédire l’appartenance d’une observation à une classe donnée à partir de ses caractéristiques, en utilisant un modèle probabiliste.

---

### Algorithme utilisé
La **régression logistique** est un algorithme de Machine Learning supervisé utilisé pour les problèmes de classification.

La probabilité d’appartenance à une classe est calculée à l’aide de la fonction sigmoïde :

\[
P(y=1|x) = \frac{1}{1 + e^{-z}}
\]

L’algorithme est implémenté à l’aide de la classe `LogisticRegression` de **scikit-learn**.

---

### Évaluation du modèle
Les performances sont évaluées à l’aide de :
- la matrice de confusion
- l’accuracy
- la précision
- le rappel

---

## Résultats et interprétation
Les résultats obtenus montrent que :
- le modèle de régression linéaire explique correctement les variations du coût de l’assurance médicale ;
- le modèle de régression logistique permet une classification fiable des observations.

Les analyses détaillées et les interprétations sont présentées dans le rapport PDF.

---

## Environnement technique
- Langage : Python 3
- Bibliothèques : Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- Environnement d’exécution : Google Colab

---

## Informations étudiant
- Nom :Ahmed sidna
- Matricule : C34604
- Année universitaire : 2026  
- Module : Machine Learning
