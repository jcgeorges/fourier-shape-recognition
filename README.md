# Reconnaissance de formes par descripteurs de Fourier

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

## Présentation du projet

Projet académique réalisé dans le cadre du Master Data Science
à l'Université d'Angers.

Ce projet porte sur la reconnaissance automatique de formes
à l'aide des descripteurs de Fourier et leur application
à un Shifumi automatique (pierre-feuille-ciseaux).

## Problématique

Comment reconnaître automatiquement une forme indépendamment
de sa position, de son orientation, de sa taille et du point
de départ du parcours de son contour ?

## Objectifs

- Implémenter la transformée de Fourier discrète et son inverse.
- Construire des descripteurs de Fourier invariants.
- Extraire et rééchantillonner les contours des images.
- Étudier l'influence du nombre d'harmoniques.
- Comparer les descripteurs de contour et les descripteurs
  de Fourier généralisés (GFD).
- Classifier les formes par la méthode du plus proche voisin.
- Développer un Shifumi automatique contre l'ordinateur.

## Méthodologie

1. Segmentation des images et extraction des contours.
2. Rééchantillonnage régulier sur 100 points.
3. Représentation complexe des contours.
4. Décomposition fréquentielle par transformée de Fourier.
5. Construction des descripteurs invariants.
6. Comparaison par distance euclidienne.
7. Classification par plus proche voisin.

## Reconstruction des contours

La transformée de Fourier inverse permet de reconstruire
une forme à partir d'un nombre réduit de coefficients.

![Reconstruction](images/reconstruction.png)

## Invariances géométriques

Les descripteurs construits sont invariants par :

- Translation
- Rotation
- Homothétie
- Changement d'origine du parcours du contour

![Invariances](images/invariance.png)

## Résultats

Les expériences réalisées ont permis d'obtenir :

- Une validation numérique des quatre invariances.
- Une reconnaissance correcte des trois images de test.
- Un taux de reconnaissance de 100 % sur les données disponibles.
- Une représentation compacte des formes.
- Un Shifumi automatique fonctionnel.

| K | Dimension du descripteur | Accuracy |
|---:|---:|---:|
| 1 | 2 | 100 % |
| 3 | 6 | 100 % |
| 8 | 16 | 100 % |
| 12 | 24 | 100 % |
| 20 | 40 | 100 % |

![Performances](images/performances.png)

## Limites

Le jeu de données contient seulement trois images de référence
et trois images de test.

Les performances obtenues ne permettent donc pas de garantir
la généralisation de la méthode en conditions réelles.

La méthode reste notamment sensible aux déformations,
aux occultations et aux erreurs de segmentation.

## Technologies utilisées

- Python
- NumPy
- OpenCV
- Pandas
- Matplotlib
- Jupyter Notebook

## Installation

Cloner le dépôt :

```bash
git clone https://github.com/jcgeorges/fourier-shape-recognition.git
cd fourier-shape-recognition
```

Installer les dépendances :

```bash
pip install -r requirements.txt
```

Exécuter le notebook :

```bash
jupyter notebook TP_Fourier_complet.ipynb
```

## Compétences mobilisées

- Computer Vision
- Traitement du signal
- Analyse fréquentielle
- Feature Engineering
- Réduction de dimension
- Classification supervisée
- Évaluation expérimentale

## Auteur

**Jean Constantin Georges**

Master Data Science — Université d'Angers

- [Portfolio](https://jcgeorges.github.io/)
- [LinkedIn](https://www.linkedin.com/in/georges-jean-constantin/)
- [GitHub](https://github.com/jcgeorges)