# 🧠 Brain Gym - Hub de Jeux de Mémoire

Un hub web moderne et élégant regroupant deux applications conçues pour entraîner votre cerveau, optimiser votre mémoire de travail et maîtriser le calcul mental des jours de la semaine.

Ce projet est prêt à être déployé instantanément et gratuitement sur **GitHub Pages** !

---

## 🎮 Jeux inclus

### 1. 📅 Mental Date Trainer (`date-trainer.html`)

- **Objectif :** Deviner instantanément le jour de la semaine correspondant à une date historique générée au hasard (de l'an 1 jusqu'à 28 000 !).
- **Fonctionnalités :**
  - Quatre niveaux de difficulté (Facile, Standard, Historique, Extrême).
  - Gestion des années bissextiles.
  - Système d'explication pas à pas et mémento interactif pour apprendre la méthode du calendrier de Doomsday / calcul modulaire.
  - Compteur de séries de victoires (streak).

### 2. 🃏 Memory PASS Pro (`memory-pass.html`)

- **Objectif :** Mémoriser une série de cartes à jouer (valeur et couleur) et reconstruire la séquence exacte.
- **Fonctionnalités :**
  - Progression de niveau adaptative (plus de cartes en cas de victoire, moins en cas d'erreur).
  - Chronomètre de mémorisation en temps réel.
  - Tableau de bord statistique complet sauvegardé localement (`localStorage`).
  - Graphique d'évolution de niveau et graphique en barres du temps de mémorisation moyen par niveau (via _Chart.js_).

---

## 📂 Structure des Fichiers

```text
├── index.html           # La page d'accueil (Le Hub)
├── date-trainer.html    # Jeu "Mental Date Trainer" (avec bouton de retour au Hub)
├── memory-pass.html     # Jeu "Memory PASS Pro" (avec bouton de retour au Hub)
└── README.md            # Ce fichier de présentation et d'instructions
```

---

## 🚀 Comment l'utiliser et le déployer ?

### Option A : En local (Sur votre ordinateur)

1. Téléchargez les fichiers ou clonez le dépôt.
2. Double-cliquez sur `index.html` pour ouvrir le Hub directement dans votre navigateur web préféré. Aucun serveur ou installation n'est requis !

### Option B : Déploiement gratuit sur GitHub (Recommandé)

1. **Créez un dépôt sur GitHub** : Allez sur [github.com](https://github.com) et créez un nouveau dépôt public (ex: `brain-gym`).
2. **Ajoutez les fichiers** : Importez les quatre fichiers (`index.html`, `date-trainer.html`, `memory-pass.html`, `README.md`) à la racine du dépôt.
3. **Activez GitHub Pages** :
   - Allez dans l'onglet **Settings** (Paramètres) de votre dépôt.
   - Dans le menu latéral de gauche, cliquez sur **Pages**.
   - Dans la section **Build and deployment**, choisissez la branche `main` (ou `master`) et le dossier `/ (root)`.
   - Cliquez sur **Save** (Enregistrer).
4. **Jouez !** : Après environ 1 minute, GitHub vous fournira un lien de type `https://votre-pseudo.github.io/votre-repo/` pour accéder à vos jeux en ligne de n'importe où !

---

## 🛠️ Technologies utilisées

- **HTML5** & **CSS3** pour la structure et les animations.
- **Tailwind CSS** (via CDN) pour un design sombre "Slate" moderne, responsive et harmonisé sur toutes les pages.
- **Chart.js** (via CDN) pour l'affichage dynamique des statistiques de mémoire.
- **JavaScript (Vanilla)** pour la logique des jeux et la persistance locale des données.
