# Joyeux Noël

Une animation de Noël en pure page web : un sapin dessiné en caractères ASCII, des guirlandes, des boules, un traîneau du Père Noël et du code JavaScript qui défile dans un faux éditeur.

Tout tient dans un seul fichier, `index.html` (HTML, CSS et JavaScript, sans dépendance). Il suffit de l'ouvrir dans un navigateur.

## Modifier l'animation

Toutes les réglages sont au début du bloc `<script>` :

- **Couleurs** : `GOLD`, `RED`, `BLUE` ; palette du feuillage dans `GREEN_PAL`.
- **Forme du sapin** : tableau `TIERS` (étages, hauteur et rayon).
- **Cadeaux** : tableau `GIFTS` (position, taille, couleurs du ruban).
- **Nombre de points** : appels `buildFoliage(...)`, `buildGarland(...)`, `buildOrnaments(...)` et `buildSnow(...)`, en bas des constantes.
- **Vitesse de frappe du code** : `CODE_CPS` (caractères par seconde).
- **Texte final** : chaîne `'Merry Christmas'` dans `drawTitle`.
- **Chronologie** : les seuils de temps (`time - 1.2`, `time - 3.8`, etc.) dans `draw`.

Le panneau de code affiche le source réel des fonctions de dessin, car il est généré avec `Function.prototype.toString()`. Si tu modifies une fonction, son code change aussi dans le panneau.

## Publier

Le site est statique. Pour l'héberger sur GitHub Pages, pousse le dossier sur la branche `main` puis active Pages sur la racine du dépôt.