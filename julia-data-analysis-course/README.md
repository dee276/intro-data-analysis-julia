# Intro to Data Analysis Using Julia

Série originale de notebooks inspirée du format court et pratique de Kaggle Learn, adaptée à Julia et prolongée vers l'analyse de données.

## Progression

| # | Notebook | Sujet |
|---:|---|---|
| 0 | `00-course-setup.ipynb` | Kaggle, juliacall et reproductibilité |
| 1 | `01-julia-fundamentals.ipynb` | Variables, vecteurs et broadcasting |
| 2 | `02-functions-types-and-help.ipynb` | Fonctions, types et dispatch multiple |
| 3 | `03-conditionals-and-missing-values.ipynb` | Conditions et données manquantes |
| 4 | `04-collections-loops-and-broadcasting.ipynb` | Collections, boucles et transformations |
| 5 | `05-strings-dictionaries-and-dates.ipynb` | Texte, dictionnaires et dates |
| 6 | `06-dataframes-and-csv.ipynb` | DataFrames.jl et CSV.jl |
| 7 | `07-data-wrangling.ipynb` | Nettoyage et pipelines |
| 8 | `08-groupby-joins-and-reshape.ipynb` | Agrégations, jointures et remodelage |
| 9 | `09-visualization-and-eda.ipynb` | Visualisation et EDA |
| 10 | `10-capstone-montreal-mobility.ipynb` | Projet final de mobilité montréalaise |
| 11 | `11-performance-reproducibility-next-steps.ipynb` | Performance et suite du parcours |

## Utilisation sur Kaggle

1. Créer un nouveau notebook avec le langage Python.
2. Importer le notebook `.ipynb` voulu.
3. Activer Internet au premier lancement.
4. Exécuter les cellules dans l'ordre. La première installation de Julia et des paquets peut prendre plusieurs minutes.

## Utilisation locale

L'approche la plus fidèle à ces fichiers est un kernel Python avec `juliacall`. Pour un projet Julia natif, installez plutôt IJulia et retirez les lignes `%%julia`.

## Philosophie pédagogique

Chaque leçon suit le cycle explication courte → exemple exécutable → exercice → indice → solution → validation. Les jeux de données sont petits ou synthétiques afin que les concepts restent visibles et que les notebooks demeurent reproductibles.
