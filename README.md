# 3615 JEUX

Petits jeux de mémoire et de réflexes au style Minitel — **https://3615-jeux.com**

Jeux : 3615 MEMO, 3616 MOTS, 3617 SIMON, 3618 ANAGRAMME, 3619 RÉFLEXE.
Français / anglais, installable (PWA), jouable hors ligne, connexion Google (Firebase) pour sauvegarder les scores.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Tout le site (HTML, CSS, JavaScript) |
| `sw.js` | Service worker : installation et mode hors ligne |
| `manifest.webmanifest` + `icons/` | Nom, icônes et couleurs de l'application installée |
| `_headers` | En-têtes HTTP Netlify pour `sw.js` et le manifeste |
| `ads.txt` | Autorisation Google AdSense |
| `netlify.toml` | Réglages Netlify (site statique + fonctions) |
| `netlify/functions/reminder.mjs` | `POST /api/reminder` : enregistre / supprime le rappel quotidien d'un appareil |
| `netlify/functions/send-reminders.mjs` | Fonction planifiée (toutes les 15 min) : envoie les rappels à l'heure choisie |
| `netlify/lib/reminders.mjs` | Code partagé des rappels (messages, fuseaux horaires, clé VAPID publique) |
| `package.json` | Dépendances des fonctions (`web-push`, `@netlify/blobs`), installées par Netlify |

## Mettre à jour le site

Chaque modification envoyée sur la branche `main` est publiée automatiquement par Netlify.

- **Sur github.com** : ouvrir le fichier → ✏️ *Edit* → *Commit changes*.
- **En ligne de commande** : `git add -A && git commit -m "message" && git push`.

Si un fichier est ajouté ou renommé, augmenter `CACHE_VERSION` dans `sw.js`.

## Configuration externe (hors dépôt)

- **Rappel quotidien** : variable d'environnement Netlify `VAPID_PRIVATE_KEY` (clé privée, jamais dans le dépôt).
  Les abonnements sont stockés dans Netlify Blobs (magasin `daily-reminders`).

- **Firebase** (projet `matrice-d-eisenhower-aa8df`) : connexion Google activée, domaines autorisés
  (`3615-jeux.com`, `www.3615-jeux.com`, `3615-memo.netlify.app`), règles Firestore pour `jeux3615_users/{uid}`.
- **Netlify Forms** : formulaire « contact » (notifications par e-mail à régler dans Netlify).
- **AdSense** : client `ca-pub-6034299359163810`.

## Sessions à plusieurs (classement commun)

Un hôte crée une session (code à 4 caractères + QR code « Grand écran »),
choisit le jeu et les réglages ; les invités rejoignent avec un simple pseudo
et le classement se met à jour en direct. L'hôte peut changer de jeu en cours
de session : il y a un classement par jeu + réglages, et ceux des jeux
précédents restent consultables (menu « Classement »).

À faire une fois dans la console Firebase (projet `matrice-d-eisenhower-aa8df`) :

1. **Authentication › Sign-in method** : activer le fournisseur **Anonyme**.
2. **Firestore › Règles** : ajouter ce bloc à côté de celui de `jeux3615_users` :

```
match /jeux3615_sessions/{code} {
  allow read: if request.auth != null;
  allow create: if request.auth != null && request.resource.data.hostUid == request.auth.uid;
  allow update, delete: if request.auth != null && resource.data.hostUid == request.auth.uid;
  match /players/{uid} {
    allow read: if request.auth != null;
    allow write: if request.auth != null && request.auth.uid == uid;
  }
}
```

`qrcode.js` : générateur de QR code de Kazuhiko Arase (licence MIT).
