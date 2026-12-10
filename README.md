[README.md](https://github.com/user-attachments/files/36158570/README.md)
# Darts Club 🎯

Application web de fléchettes, optimisée pour mobile : 501 avec option Double Out et suggestions de checkout, Cricket Cut-Throat, 2 à 8 joueurs, historique local.

## Publier sur GitHub Pages

1. Connectez-vous à https://github.com/ et créez un dépôt public, par exemple `darts-club`.
2. Choisissez **Add file > Upload files** et envoyez à la racine les cinq fichiers : `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`. Cliquez sur **Commit changes**.
3. Ouvrez **Settings > Pages**.
4. Sous **Build and deployment**, choisissez **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
5. Après la publication, l'adresse sera généralement `https://VOTRE-PSEUDO.github.io/darts-club/` (adaptez le pseudo et le nom du dépôt).
6. Sur iPhone, ouvrez cette adresse dans Safari, puis utilisez **Partager > Sur l'écran d'accueil > Ajouter** (selon la version d'iOS, le libellé peut varier).

## À savoir

- Aucune base de données ni compte n'est requis pour jouer.
- Les parties et l'historique restent **dans le navigateur de chaque appareil**, sans synchronisation entre téléphones.
- Le service worker permet de rouvrir l'application hors connexion après une première visite en ligne et une mise en cache réussie.
- GitHub Pages publie le dépôt publiquement : n'y mettez pas de données personnelles.
- Pour une mise à jour, remplacez les fichiers du dépôt et incrémentez la constante `CACHE` dans `sw.js` si nécessaire.
