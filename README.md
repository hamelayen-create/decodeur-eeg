# Décodeur EEG main gauche / main droite

> **Statut : en cours** — prévu du 21 décembre 2026 au 3 janvier 2027.

Deviner, à partir de l'électroencéphalogramme (EEG), si une personne **imagine** bouger la main gauche ou la main droite. C'est la brique de base des interfaces cerveau-machine non invasives.

## Question

Quand on imagine un mouvement de la main, le rythme mu (8–12 Hz) et le rythme bêta (13–30 Hz) diminuent au-dessus du cortex moteur **opposé** à la main (désynchronisation liée à l'événement). Peut-on exploiter cette asymétrie pour classer chaque essai, et avec quelle précision ?

## Données

[EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/) (PhysioNet) : 109 sujets, 64 électrodes, 160 Hz.
Les runs **4, 8 et 12** contiennent l'imagerie motrice main gauche (T1) / main droite (T2). MNE les télécharge directement avec `mne.datasets.eegbci.load_data`.

## Méthode prévue

1. Charger et explorer les données avec MNE (montage standard 10-05, inspection des signaux).
2. Filtrer en bande 8–30 Hz et découper les essais (époques de 0,5 à 2,5 s après l'indice).
3. Extraire des caractéristiques avec **CSP** (Common Spatial Patterns).
4. Classer avec **LDA** puis **SVM**, précision mesurée en validation croisée.
5. Bonus : comparer avec un petit réseau convolutif (**EEGNet**, PyTorch).

## Ce qui sera mesuré

| Mesure | Pourquoi |
|---|---|
| Précision intra-sujet (validation croisée par sujet) | performance réaliste d'un système calibré pour une personne |
| Précision inter-sujets (validation leave-one-subject-out) | capacité à marcher sans calibration, le vrai enjeu produit |
| Hasard = 50 % | ligne de base à battre |

## Livrables

- [ ] Notebook d'exploration des données
- [ ] Pipeline CSP + LDA / SVM avec validation croisée
- [ ] Cartes topographiques des filtres CSP (cartes cérébrales)
- [ ] Tableau des précisions par sujet
- [ ] Bonus : EEGNet
- [ ] README final avec résultats chiffrés et graphiques

## Outils

Python · MNE · scikit-learn · (PyTorch)
