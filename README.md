# Nour — Jeux islamiques

Application web progressive en français, à publier sur GitHub Pages et à ajouter à l'écran d'accueil d'un iPhone.

## Contenu
- `index.html` : application et trois jeux interactifs.
- `manifest.webmanifest` : paramètres de l'application installable.
- `sw.js` : cache et prise en charge hors connexion.
- `icon-192.png` et `icon-512.png` : icônes de l'application.

## Jeux inclus
1. **Le fil des mots** : cinq réponses cachées par thème. Grille 4 × 4 de 16 lettres, dans l'esprit de la photo du livre. Les cinq longueurs sont affichées ; les lettres sont sélectionnées dans n'importe quel ordre, peuvent être réutilisées d'un mot à l'autre et chaque réponse doit être validée.
2. **Mots mêlés** : sélection tactile par glissement, dans huit directions, avec choix de couleur et bouton de validation explicite.
3. **Mots croisés** : grille entrecroisée, définitions, saisie lettre par lettre, validation de chaque réponse ou de toute la grille.

Les thèmes comprennent les prophètes, les sciences du Coran, la Sîra, les sciences du hadith, la croyance et les compagnons.

## Publier sur GitHub Pages
1. Crée un nouveau dépôt GitHub public, par exemple `Nour`.
2. Dans le dépôt, choisis **Add file → Upload files**.
3. Décompresse cette archive et téléverse les six fichiers du dossier `Nour`.
4. Appuie sur **Commit changes**.
5. Ouvre **Settings → Pages**.
6. Dans **Build and deployment**, choisis **Deploy from a branch**, puis `main` et `/(root)`, puis sauvegarde.
7. Attends que GitHub Pages affiche l'adresse publique du site.

## Installer sur iPhone
Ouvre l'adresse du site dans Safari, touche **Partager**, puis **Sur l'écran d'accueil**.

GitHub Pages fournit HTTPS, nécessaire au service worker et à l'installation PWA.
