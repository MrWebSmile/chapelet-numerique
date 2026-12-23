# Chapelet numérique

Utiliser son téléphone comme chapelet : mystères du rosaire du jour (joyeux, lumineux, douloureux, glorieux), perle par perle, avec le texte des prières. Interface en français, sans dépendance ni API externe, fonctionne hors ligne.

## Lancer en local

    python3 -m http.server 8000

Puis ouvrir http://localhost:8000.

## Installer sur téléphone

Publier le dépôt avec GitHub Pages (Settings > Pages > Deploy from a branch > `main` / racine), ouvrir l'adresse obtenue sur le téléphone, puis « Ajouter à l'écran d'accueil ».

## Contenu

- `index.html` : l'application (HTML, CSS et JS dans un seul fichier)
- `manifest.webmanifest`, `sw.js` : installation et mode hors ligne
- `icons/` : icône (SVG et PNG)

## Jours et séries

Lundi et samedi : joyeux. Mardi et vendredi : douloureux. Mercredi et dimanche : glorieux. Jeudi : lumineux.
