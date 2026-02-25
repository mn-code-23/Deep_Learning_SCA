# Projet DL_SCA

C'est un projet d'attaque par canal auxiliaire utilisant l'apprentissage profond, en particulier des réseaux de neurones convolutionnels (CNN), pour analyser des données de side-channel.

L’objectif de ce projet est de concevoir et d’implémenter une attaque par canal auxiliaire
(Side-Channel Attack ) basée sur des techniques de Deep Learning, appliquées à
une implémentation cryptographique AES.

## Contenu

- `DL_SCA_CNN.ipynb` : Notebook principal contenant l'exploration des données, la définition du modèle CNN, l'entraînement et l'évaluation.
- `sca_cnn_model.keras` : Modèle Keras entraîné sauvegardé.

## Prérequis

- Python 3.8 ou supérieur

## Installation

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/mn-code-23/Deep_Learning_SCA.git
   cd Projet_DL_SCA
   ```
2. Créer un environnement virtuel :
   ```bash
   python -m venv venv
   source venv/bin/activate   # ou venv\Scripts\activate sur Windows
   ```
3. Installer les dépendances 

## Utilisation

- Ouvrir `DL_SCA_CNN.ipynb` dans Jupyter Notebook ou JupyterLab.
- Exécuter les cellules pour charger les données, entraîner le modèle et visualiser les résultats.

## Modèle

Le modèle `sca_cnn_model.keras` est un réseau de neurones convolutionnel entraîné sur des traces de side-channel pour prédire des paramètres sensibles.

## Résultats

Les performances du modèle (accuracy, loss, etc.) sont présentées dans le notebook.

## Auteurs

- Mouhamadou Niang (Etudiant en Master 1 Sécurité des Systémes Embarqués)
