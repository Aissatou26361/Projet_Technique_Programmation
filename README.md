# Projet SIEF Technique Programmation — Aide à la Décision Stratégique (Analyse de CA)

## Contexte & Objectif
Une entreprise de e-commerce/retail fait face à une baisse de son chiffre d'affaires (CA). En tant que consultants data, notre mission est d'analyser les bases de données internes afin d'identifier les causes profondes de cette régression et de proposer des leviers d'action stratégiques à la Direction Générale.

## Équipe
* **Ynes Desclaux** 
* **Aissatou Niassy** 

## Structure du dépôt
* `notebooks/` : Notebooks Jupyter d'exploration, nettoyage, jointures et analyse finale.
* `figures/` : Graphiques majeurs (Plotly / Seaborn) orientés aide à la décision.
* `rapport/` : Rapport écrit (3 à 5 pages) et support de soutenance (slides).
* `data/` : *(Non versionné sur GitHub pour des raisons de poids)* — Contient les 5 fichiers sources (`clients.csv`, `produits.csv`, `magasins.csv`, `vendeurs.csv`, `ventes.csv`).

## Installation & Exécution
1. Placer les 5 fichiers CSV dans un dossier `data/` à la racine du projet.
2. Installer les dépendances Python :
   ```bash
   pip install pandas numpy matplotlib seaborn plotly jupyter
