# Nour — Jeux islamiques

Application web progressive (PWA) en français, conçue pour être publiée avec GitHub Pages et ajoutée à l'écran d'accueil d'un iPhone.

## Fichiers
- `index.html` : interface et jeux.
- `manifest.webmanifest` : paramètres d'installation PWA.
- `sw.js` : cache et prise en charge hors connexion.
- `icon-192.png` et `icon-512.png` : icônes de l'application.

## Publication sur GitHub
1. Crée un nouveau dépôt GitHub public, par exemple `Nour`.
2. Dans le dépôt, choisis **Add file → Upload files**.
3. Décompresse l'archive et téléverse les cinq fichiers de ce dossier (tu peux aussi téléverser `README.md`).
4. Valide avec **Commit changes**.
5. Ouvre **Settings → Pages**.
6. Dans **Build and deployment**, choisis **Deploy from a branch**, puis `main` et `/(root)`, et sauvegarde.
7. Attends que GitHub Pages affiche l'adresse du site.

## Installer sur iPhone
Ouvre l'adresse GitHub Pages dans Safari, touche **Partager**, puis **Sur l'écran d'accueil**.

Le service worker et l'installation PWA nécessitent une adresse HTTPS (GitHub Pages convient).
