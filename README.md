# L'Astiquomètre

Tracker de sessions personnel, **100% privé** — les données ne quittent jamais ton appareil (stockage local du navigateur).

Interface inspirée de Claude/Anthropic : fond crème, encre sombre, accent terracotta, typographie serif. Progressive Web App (PWA) installable et utilisable hors ligne.

## Fonctionnalités

- ➕ Enregistrement d'une session en un clic (+ raccourci clavier `L`)
- ↩ Annulation de la dernière session (`U`)
- 🕓 Planification d'une session à une date/heure passée
- 📊 Vue d'ensemble : total, semaine, mois, année, moyennes, jours actifs…
- 📈 Tendances (semaine / mois / année, navigables)
- 🌡️ Moyenne mobile 7 jours (90 derniers jours)
- 🗓️ Heatmap de l'année type GitHub
- 🕐 Répartition par jour de la semaine et par heure
- 🏆 Records : meilleur jour / semaine / mois, plus longue pause, médiane…
- 📋 Bilan mensuel (12 derniers mois)
- 🌗 Thème clair / sombre
- ⬇️ Export / ⬆️ Import des données (JSON)
- 📱 PWA installable + hors ligne

## Structure

```
.
├── index.html            # l'application (tout le code)
├── manifest.webmanifest  # manifeste PWA
├── sw.js                 # service worker (cache + hors ligne)
└── icons/                # icônes de l'app
```

## Déploiement sur GitHub Pages

1. Crée un dépôt sur GitHub (ex. `astiquometre`).
2. Pousse le contenu de ce dossier :

   ```bash
   git init
   git add .
   git commit -m "L'Astiquomètre"
   git branch -M main
   git remote add origin https://github.com/TON-COMPTE/astiquometre.git
   git push -u origin main
   ```

3. Dans le dépôt : **Settings → Pages → Source : `Deploy from a branch` → branche `main`, dossier `/ (root)` → Save**.
4. Ton app est en ligne sur `https://TON-COMPTE.github.io/astiquometre/` et installable (menu du navigateur → « Installer l'application » / « Ajouter à l'écran d'accueil »).

## Vie privée

Aucun serveur, aucun suivi, aucune donnée envoyée : tout est stocké dans le `localStorage` de ton navigateur. Pense à exporter régulièrement (réglages → ⬇ Exporter) si tu veux une sauvegarde.
