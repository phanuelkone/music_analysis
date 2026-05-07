# Analyse de donnees musicales

Projet d'analyse exploratoire de donnees musicales base sur un dataset Spotify.

## Objectifs

- Realiser une EDA des morceaux et des caracteristiques audio.
- Identifier des patterns par genre musical.
- Utiliser la similarite cosinus pour analyser des preferences utilisateur.
- Visualiser les resultats pour faciliter l'interpretation.

## Structure

- `data/dataset.csv` : dataset source.
- `notebook/music_analysis.ipynb` : notebook principal avec l'analyse complete.
- `requirements.txt` : dependances Python utiles si l'environnement n'est pas deja configure.

## Lancement

Ouvrir `notebook/music_analysis.ipynb` avec Jupyter Notebook ou JupyterLab, puis executer toutes les cellules.

Le notebook detecte automatiquement le dataset depuis :

- `data/dataset.csv` si Jupyter est lance a la racine du projet ;
- `../data/dataset.csv` si Jupyter est lance depuis le dossier `notebook`.

## Contenu de l'analyse

1. Chargement et nettoyage des donnees.
2. Analyse des valeurs manquantes, doublons et distributions.
3. Visualisations de la popularite, duree et variables audio.
4. Comparaison des genres les plus et les moins populaires.
5. Correlations entre variables numeriques.
6. Clustering des genres selon leur profil audio.
7. Recommandation de morceaux avec similarite cosinus.

## Remarque

Le terminal peut pointer vers un Python sans `pandas`. Sur cette machine, le notebook fonctionne avec l'environnement Anaconda.
