# Ruin Raiders

Jeu de survie en vue de dessus : choisis une classe (Guerrier, Mage, Archer), combats des hordes, ramasse des armes de rareté Commun à Mythique, améliore-les, fusionne-les et affronte des boss.

## Jouer

- **Le plus simple** : ouvre `index.html` dans ton navigateur (double-clic).
- **Avec le mode hors ligne** : sers le dossier avec un petit serveur, par exemple
  `python3 -m http.server 8000` puis va sur http://localhost:8000.
  `sw.js` met alors le jeu en cache pour y jouer sans connexion.

Commandes : joystick tactile (glisse le doigt) ou ZQSD / WASD / flèches. P ou Échap pour la pause, 1-2-3 pour choisir une amélioration.

## Fichiers

- `index.html` : tout le jeu (style, données, sauvegarde, moteur, menus).
- `sw.js` : mode hors ligne.

## Où modifier quoi (dans index.html)

- `data.js` : classes, armes, raretés, ennemis, améliorations.
- `save.js` : sauvegarde locale (localStorage). C'est ici qu'on branchera un serveur pour les clans et le PvP.
- `loot.js` : tirage des armes, fusion, coûts, or gagné.
- `heroes.js` : dessin et animation des héros.
- `game.js` : moteur de combat et effets (étincelles, arrêts sur image, combos…).
- `ui.js` : menus, Arsenal, fiche d'arme.

La sauvegarde est stockée dans le navigateur : elle reste liée au navigateur et à l'adresse d'où tu ouvres le jeu.
