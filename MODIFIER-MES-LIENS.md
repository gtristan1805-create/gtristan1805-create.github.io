# Modifier ma page de liens

Page en ligne : https://gtristan1805-create.github.io

Hébergée gratuitement par GitHub Pages (aucun abonnement, aucune date d'expiration).

## Modifier mes liens (2 minutes, depuis le téléphone ou l'ordinateur)

1. Ouvre le fichier `index.html` dans ce dépôt.
2. Clique sur le crayon ✏️ (« Edit this file »).
3. Tout en haut, trouve le bloc `const LIENS = { ... }` et colle tes liens entre les guillemets `""`.
   - Un lien laissé vide (`""`) est caché automatiquement (réseaux sociaux) ou affiché sans flèche (projets « Bientôt »).
4. Clique sur **Commit changes…**, puis encore sur **Commit changes**.
5. Attends environ 1 minute, puis recharge la page en ligne.

## Ajouter ma photo

1. Nomme ta photo exactement `photo.jpg` (format carré idéalement).
2. Dans ce dépôt : **Add file → Upload files**, glisse la photo, puis **Commit changes**.
3. Sans photo, les initiales « TG » s'affichent.

## Couleurs : mode sombre et mode clair

La page suit automatiquement le réglage du téléphone de chaque visiteur :
- **mode sombre** → palette 1 (émeraude et noir);
- **mode clair** → palette 5 (crème et vert sapin).

Le bouton ☀️/🌙 en haut à droite permet de changer, et le choix du visiteur est retenu.

Pour forcer un seul thème, modifie le bloc `const REGLAGES = { ... }` dans `index.html` :
- `theme: "auto"` (par défaut), `"sombre"` ou `"clair"`;
- `boutonTheme: false` pour cacher le bouton ☀️/🌙.
