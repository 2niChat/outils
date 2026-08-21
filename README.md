# Outils

Dépôt d'applications web autonomes, hébergées gratuitement sur GitHub Pages.
Chaque outil vit dans son propre dossier et s'installe comme une application
sur l'écran d'accueil, avec fonctionnement hors ligne.

---

## 1. Mise en place, une seule fois

À faire depuis un PC, c'est beaucoup plus confortable que depuis le téléphone.

1. Crée un compte sur **github.com** si tu n'en as pas.
2. Clique sur **+** en haut à droite → **New repository**.
   - Repository name : `outils`
   - Visibilité : **Public** (obligatoire pour GitHub Pages en offre gratuite)
   - Ne coche rien d'autre → **Create repository**
3. Sur la page du dépôt vide : **uploading an existing file**.
   Dézippe l'archive et glisse **le contenu** du dossier (le fichier
   `index.html`, le dossier `batterie/`, ce `README.md`) dans la zone de dépôt.
   Puis **Commit changes**.
4. Onglet **Settings** → menu de gauche **Pages**.
   - Source : **Deploy from a branch**
   - Branch : **main** + dossier **/ (root)** → **Save**
5. Attends une à deux minutes, recharge la page Pages : l'adresse apparaît.

Ton URL sera :

```
https://TON-PSEUDO.github.io/outils/
```

et l'app batterie :

```
https://TON-PSEUDO.github.io/outils/batterie/
```

## 2. Installer sur l'écran d'accueil

Ouvre l'adresse de l'outil dans **Chrome** sur le téléphone, puis
`⋮` → **Installer l'application** (le libellé remplace « Ajouter à l'écran
d'accueil » quand la page est une vraie application web).

L'icône se pose sur l'écran d'accueil. L'app s'ouvre en plein écran, sans
barre d'adresse, et fonctionne **sans réseau** une fois chargée la première fois.

## 3. Ajouter un outil plus tard

1. Crée un dossier à la racine, par exemple `glc/`.
2. Mets-y `index.html`, `manifest.json`, `sw.js` et les icônes.
   Le plus simple est de copier le dossier `batterie/` et d'adapter.
3. Dans `manifest.json` : change `name`, `short_name`, `description`.
4. Dans `sw.js` : change le nom du cache (`batterie-v2.0` → `glc-v1.0`).
   Deux outils ne doivent jamais partager le même nom de cache.
5. Ajoute un bloc `<a class="tool" href="glc/">` dans le `index.html` racine.
6. Upload → c'est en ligne en une minute.

## 4. Mettre à jour un outil existant

Remplace les fichiers **et incrémente le numéro de cache dans `sw.js`**
(`batterie-v2.0` → `batterie-v2.1`). C'est l'erreur classique : sans ce
changement, le téléphone continue de servir l'ancienne version depuis son
cache, indéfiniment.

## 5. Sauvegarde des données

Les mesures saisies restent **dans le navigateur du téléphone**, elles ne sont
jamais envoyées sur GitHub. Le dépôt ne contient que le code de l'outil.
Utilise l'export JSON de l'app pour conserver un historique.

---

## Contenu actuel

| Dossier | Outil | Description |
|---|---|---|
| `batterie/` | Suivi de décharge batterie | Tension, état de charge et autonomie restante d'une batterie 12 V sans alternateur |
