# Pointage équatorial

Page web qui aide à mettre en station une monture équatoriale avec un téléphone Android. Rouge sur noir, gros boutons, utilisable hors ligne.

Page : https://julienrat.github.io/pointage-equatorial/ (une fois GitHub Pages activé)

1. **Lieu** : GPS, ville ou coordonnées. Donne la hauteur de l'axe et la déclinaison magnétique.
2. **Niveau** : bulle pour le trépied, étalonnage du téléphone par demi-tour.
3. **Axe** : hauteur (inclinomètre) et azimut approximatif (boussole).
4. **Polaire** : position de l'étoile sur le cadran du viseur polaire.

## Hors ligne

Ouvrir la page une fois avec du réseau dans Chrome, puis menu ⋮ > « Ajouter à l'écran d'accueil ».

## Limites

- Hémisphère nord, entre 1 et 85° de latitude.
- La boussole peut se tromper de plusieurs degrés près de la monture. Elle ne sert qu'au dégrossissage.
- Le modèle magnétique WMM2025 est valable jusqu'à fin 2029.

## Modifier

Pas de compilation : tout est dans `index.html`. `sw.js` garde la copie hors ligne.
