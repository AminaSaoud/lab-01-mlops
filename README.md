
# MLOps Lab

## Installation

1. Créer et activer un environnement virtuel Python.
2. Installer les dépendances du projet :

```bash
pip install -r requirements.txt
```

## Génération des données

```bash
python src/generate_data.py
```

Cette commande génère le fichier `data/raw.csv`.

## Exécution

Les scripts de préparation, d'entraînement et d'évaluation sont disponibles dans le dossier `src/`.

Le pipeline MLOps est géré avec DVC.


## CI/CD Experiment

Testing GitHub Actions workflow on a feature branch.
