# Pointage équatorial

Page web qui aide à mettre en station une monture équatoriale avec un téléphone Android. Rouge sur noir, gros boutons, utilisable hors ligne.

Page : https://julienrat.github.io/pointage-equatorial/

Cinq étapes, une action par écran :

1. **Lieu** : position du téléphone, ville ou coordonnées. Gardé en mémoire.
2. **Niveau** : bulle pour le trépied, étalonnage du téléphone en option.
3. **Hauteur** : une flèche dit de monter ou de descendre l'axe.
4. **Nord** : une flèche dit de quel côté tourner la monture (boussole).
5. **Polaire** : position de l'étoile sur le cadran du viseur polaire.

## Hors ligne

Ouvrir la page une fois avec du réseau dans Chrome, puis menu ⋮ > « Ajouter à l'écran d'accueil ».

## Limites

- Hémisphère nord, entre 1 et 85° de latitude.
- La boussole peut se tromper de plusieurs degrés près de la monture. Elle ne sert qu'au dégrossissage.
- Le modèle magnétique WMM2025 est valable jusqu'à fin 2029.

## Modifier

Pas de compilation : tout est dans `index.html`. `sw.js` garde la copie hors ligne.
