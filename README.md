# Pointage équatorial

Page web qui aide à mettre en station une monture équatoriale avec un téléphone Android. Rouge sur noir, gros boutons, utilisable hors ligne.

Page : https://julienrat.github.io/pointage-equatorial/

Un bouton, puis une flèche : téléphone posé sur le tube, la page dit de tourner à gauche ou à droite, de monter ou de descendre, jusqu'à « C'est prêt ! ». Un écran en plus aide à placer la Polaire dans le viseur polaire, pour la photo.

Le **mode expert** (`expert.html`) garde le parcours détaillé : niveau, étalonnage du téléphone, valeurs en degrés.

## Hors ligne

Ouvrir la page une fois avec du réseau dans Chrome, puis menu ⋮ > « Ajouter à l'écran d'accueil ».

## Limites

- Hémisphère nord, entre 1 et 85° de latitude.
- La boussole peut se tromper de plusieurs degrés près de la monture. Elle ne sert qu'au dégrossissage.
- Le modèle magnétique WMM2025 est valable jusqu'à fin 2029.

## Modifier

Pas de compilation : `index.html` (simple) et `expert.html`. `sw.js` garde la copie hors ligne : augmenter son numéro à chaque changement.
