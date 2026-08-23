# 📘 Carnet Terminale — Maths / Physique-Chimie

Carnet de révision interactif : semaine de remise à niveau (7 jours), fiches
détaillées sur les chapitres capitaux de Terminale (notions + vocabulaire),
formulaire, lexique, quiz avec badges et suivi des erreurs.

Tout fonctionne dans un simple navigateur, sans backend — la progression est
sauvegardée directement sur l'appareil (localStorage).

---

## 🚀 Mettre le carnet en ligne avec GitHub Pages

1. **Créer un dépôt GitHub**
   - Sur [github.com](https://github.com), clique sur **New repository**.
   - Donne-lui un nom, par exemple `carnet-terminale`.
   - Laisse-le **Public** (nécessaire pour GitHub Pages gratuit).

2. **Envoyer les fichiers du dossier**
   - Sur la page du dépôt, clique sur **Add file → Upload files**.
   - Glisse-dépose **tous les fichiers de ce dossier** :
     - `index.html`
     - `manifest.json`
     - `sw.js`
     - `icon-192.png`
     - `icon-512.png`
     - `apple-touch-icon.png`
     - `favicon-32.png`
   - Clique sur **Commit changes**.

3. **Activer GitHub Pages**
   - Va dans **Settings** (⚙️) du dépôt → **Pages** (menu de gauche).
   - Dans **Build and deployment → Source**, choisis **Deploy from a branch**.
   - Choisis la branche **main** et le dossier **/ (root)**.
   - Clique sur **Save**.

4. **Attendre 1 à 2 minutes**, puis rafraîchis la page Settings → Pages.
   Une URL apparaît, du type :
   ```
   https://TON-PSEUDO.github.io/carnet-terminale/
   ```
   C'est ton carnet, en ligne, accessible depuis n'importe quel appareil.

---

## 📱 L'ajouter à l'écran d'accueil du téléphone

Une fois le site en ligne, tu peux l'installer comme une vraie app (icône,
plein écran, fonctionne hors-ligne après la première visite).

### iPhone (Safari)
1. Ouvre le lien GitHub Pages dans **Safari** (pas Chrome — indispensable sur iPhone).
2. Appuie sur l'icône **Partager** (le carré avec la flèche vers le haut).
3. Fais défiler et choisis **Sur l'écran d'accueil**.
4. Valide. Une icône « Carnet Terminale » apparaît sur ton écran d'accueil.

### Android (Chrome)
1. Ouvre le lien dans **Chrome**.
2. Appuie sur le menu **⋮** en haut à droite.
3. Choisis **Ajouter à l'écran d'accueil** (ou tu verras peut-être une bannière
   d'installation automatique).
4. Valide.

Une fois installé, le carnet s'ouvre en plein écran, sans barre de navigateur,
et reste utilisable **même sans connexion internet** (grâce au fichier `sw.js`)
après une première visite en ligne.

---

## ✏️ Mettre à jour le contenu plus tard

Tout le contenu (fiches, quiz, formulaire, vocabulaire) est dans le fichier
`index.html`, dans la balise `<script>`, sous forme de tableaux JavaScript
lisibles (`DAYS`, `TERMINALE`, `FORMULAIRE`...).

Pour modifier ou ajouter du contenu :
1. Édite `index.html` (en local, ou directement dans l'éditeur GitHub en
   cliquant sur le fichier puis sur le crayon ✏️).
2. Valide les changements (**Commit changes**).
3. GitHub Pages se met à jour automatiquement en une ou deux minutes.

---

## 🗂️ Structure du projet

```
index.html            → l'application complète (HTML + CSS + JS, un seul fichier)
manifest.json          → configuration de l'app installable (PWA)
sw.js                   → service worker, permet le fonctionnement hors-ligne
icon-192.png            → icône de l'app (petite taille)
icon-512.png            → icône de l'app (grande taille)
apple-touch-icon.png    → icône spécifique pour iPhone/iPad
favicon-32.png          → icône affichée dans l'onglet du navigateur
README.md               → ce fichier
```

---

## ⚠️ Bon à savoir

- La progression (scores, jours terminés, erreurs à revoir) est stockée
  **localement sur chaque appareil**. Elle n'est pas synchronisée entre ton
  téléphone et ton ordinateur : ce sont deux progressions indépendantes.
- Ce carnet est un support de révision personnel, il ne remplace pas les
  cours et exercices donnés par tes professeurs.
