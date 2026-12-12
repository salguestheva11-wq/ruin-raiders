# Ruin Raiders

Jeu d'action en vue de dessus dans un Japon fantastique : choisis un Samouraï (katana, yari), un Rōnin mystique (foudre, onibi, ofuda) ou une Kyūdōka (yumi, shuriken), combats des hordes de yōkai, ramasse des armes de rareté Commun à Mythique, améliore-les, fusionne-les et affronte des boss.

L'or rapporté sert aussi à bâtir ton **village** : 9 bâtiments à 5 niveaux (château, mine, kura, minka, forge à katana, dōjō, izakaya, marché, pagode). La mine produit de l'or même hors ligne, les autres donnent des bonus en combat.

## Arme, niveaux de classe et spécialisations

- **Une seule arme équipée** par classe (choisie à l'Arsenal).
- **Niveau de classe permanent** (1 à 60) : l'XP des gemmes ramassées s'ajoute à la classe jouée et se garde même en mourant. Chaque niveau donne +2 PV et +1 % de dégâts.
- **Spécialisation au niveau 30**, au choix parmi 3 par classe (gratuite la première fois, 2 000 or pour changer) :
  - Samouraï : Kensei (dégâts, critique), Gardien du temple (PV, régénération, armure), Lame vampire (vol de vie).
  - Rōnin : Onmyōji de la foudre (dégâts, cadence), Moine guérisseur (régénération, soin à chaque yōkai tué), Sang maudit (vol de vie, dégâts, moins de PV).
  - Kyūdōka : Œil du faucon (critiques), Vent du nord (vitesse, cadence), Flèches de sève (vol de vie, soin sur critique, régénération).

Réglages dans `SR.SPECS`, `SR.classNeed`, `SR.SPEC_LEVEL` et `SR.RESPEC_COST`.

## Défense du village

- **Tours de défense** (nouveau bâtiment, 5 niveaux) : 2 à 8 yagura autour de la palissade, avec un archer qui tire sur les yōkai à portée. Dégâts, cadence et portée montent avec le niveau.
- **Raids** : toutes les 5 à 7 minutes d'exploration (dès le Château niveau 2 ou la première tour), une horde marche sur le village (points orange sur la carte). Chaque yōkai qui atteint la palissade pille environ 5 % de l'entrepôt. Raid repoussé sans brèche : or dans l'entrepôt et 5 jade.

## Boss errants

3 par zone, de niveau zone × 10. Ils restent dans leur zone et rôdent autour de leur repaire ; ils n'attaquent que si tu passes à moins de 360 (environ 30 m), et abandonnent si tu t'éloignes. Les boss qui traquaient le joueur toutes les 100 secondes ont été retirés.

## Écran de base

Tout se passe dans l'onglet **Base**, en trois sections : **Héros** (classe, équipement, records, réglages), **Village** (scène, mine, bâtiments, bonus) et **Quêtes**. Le bouton « Explorer le monde » reste toujours visible en bas.

## Quêtes et boss errants

- **Histoire** : 15 chapitres à la suite (tuer, déposer, construire, découvrir les zones, vaincre des boss errants…), récompenses en or, jade et armes Rare à Légendaire.
- **Quêtes du jour** : 3 quêtes tirées chaque jour parmi 9, renouvelées à minuit.
- **Boss errants** : 2 par zone, placés au hasard dans la zone, de niveau zone × 10 (+0 à 5). Ils rôdent autour de leur repaire, chargent si tu t'approches, laissent beaucoup d'or, 10 jade et un coffre, puis réapparaissent ailleurs 4 minutes plus tard. Crâne rouge sur la carte.

Tout se règle dans `quests.js` (STORY, DAILY) et `WB_NAMES` / `placeWB` dans le moteur.

## Rendu 3D

Le jeu s'affiche en 3D (WebGL, sans bibliothèque externe) avec des formes arrondies : `render3d.js` dans `index.html`. La logique reste en 2D ; une position (x, y) du jeu devient (x/12, relief, y/12) en mètres. Si WebGL est indisponible, l'ancien rendu 2D prend le relais. Caméra et qualité se règlent dans la pause.

## Le monde

Un seul grand monde ouvert, en anneaux autour du village :

| Zone | Distance du village | Château requis |
|---|---|---|
| Village (à l'abri, soin) | 0 à 38 m | - |
| Plaine des Cerisiers | jusqu'à 150 m | niv 1 |
| Forêt de Bambous | jusqu'à 280 m | niv 2 |
| Sanctuaire Oublié | jusqu'à 420 m | niv 3 |
| Cimes Enneigées | jusqu'à 580 m | niv 4 |
| Enfers de Yomi | au-delà | niv 5 |

- Les monstres lâchent des pièces d'or qui vont dans ton **sac**.
- Rapporte le sac au **coffre DÉPÔT** au centre du village pour que l'or compte (il sert à bâtir et améliorer).
- Si tu tombes : tu perds la moitié du sac et ton niveau repart à 1. Te téléporter au village depuis la pause coûte 30 % du sac.
- Une barrière magique ferme la prochaine zone tant que l'château n'a pas le bon niveau.
- Première visite d'une zone : bonus d'or. Un boss gardien apparaît régulièrement pendant les expéditions.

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
- `village.js` : économie du village (production, entrepôt, bonus) et scène animée.
- `ui.js` : menus, Arsenal, fiche d'arme.

La sauvegarde est stockée dans le navigateur : elle reste liée au navigateur et à l'adresse d'où tu ouvres le jeu.

## Boutique et achats (monétisation)

Monnaie premium : le **jade**. Il s'achète en argent réel et se gagne aussi en jouant (5 par boss, 15 par nouvelle zone, 40 par jour avec la Bénédiction).

| Produit | Prix TTC | Contenu |
|---|---|---|
| Pack de départ (une fois) | 2,99 € | 300 jade, 2 000 or, 1 arme Épique |
| Bénédiction du daimyō | 4,99 € / 30 jours | +25 % d'or, mine ×2, 40 jade par jour |
| Packs de jade | 0,99 € à 49,99 € | 100 à 7 000 jade (+10 à +40 %) |

Avec le jade : apparences (2 par classe, purement esthétiques), or, omamori de résurrection (ressusciter sans perdre son sac), arme Épique garantie. Aucun achat ne donne de rareté aléatoire.

Tout est réglable dans `SR.PRODUCTS`, `SR.JADE_ITEMS` et `SR.SKINS` (fichier data dans `index.html`).

### Passer du mode démo au vrai paiement

Aujourd'hui `SR.Pay.mode = 'demo'` : rien n'est prélevé. Pour vendre :

1. **Site web** : `mode: 'stripe'` + `config.checkoutUrl` vers ton serveur. Le serveur crée une session Stripe Checkout, puis crédite le compte du joueur quand Stripe confirme le paiement (webhook).
2. **Android** : emballer le jeu (Capacitor ou TWA) et utiliser Google Play Billing (`mode: 'play'`). C'est obligatoire pour du contenu numérique vendu sur le Play Store.
3. **iOS** : StoreKit via une app native (`mode: 'appstore'`). Apple impose son système d'achat intégré.

Dans tous les cas, il faut **un serveur avec des comptes joueurs** : aujourd'hui la sauvegarde est locale (localStorage), donc modifiable par le joueur. C'est le serveur qui doit valider chaque achat et stocker jade, achats et apparences.

### Avant la mise en vente (à vérifier avec un professionnel)

- Conditions générales de vente, mentions légales et politique de confidentialité (RGPD).
- Prix TTC affichés, TVA selon le pays de l'acheteur.
- Renonciation au droit de rétractation pour le contenu numérique livré immédiatement (case à cocher déjà présente).
- Protection des mineurs : contrôle parental, pas d'incitation directe à acheter.
- Pas de fausse réduction : une étiquette « -X % » doit reposer sur un vrai prix de référence.
- Classification PEGI et règles des magasins d'applications.
