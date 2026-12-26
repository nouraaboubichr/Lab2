# Workflow Git Collaboratif

Mini-projet JavaScript illustrant le travail collaboratif avec Git et GitHub : branches, commits, synchronisation, conflits, Pull Requests, revue de code et fusion.

## Prérequis

- Git 2.30 ou supérieur
- Node.js (pour exécuter le code)
- Un compte GitHub et un éditeur de code

## Structure

```text
mon-projet-collaboratif/
├── app.js
└── README.md
```

## Exécuter le résultat final

Dans le dossier extrait :

```bash
node app.js
```

Résultat attendu :

```text
Bonjour, Alice !
Nombre de mots : 3
```

Aucune dépendance à installer. Le fichier app.js contient les deux fonctionnalités après fusion.

## Reproduire le TP Git/GitHub

Le ZIP contient la version finale du code, sans répertoire .git. Pour reproduire le workflow complet, suivre les étapes ci-dessous dans un nouveau dossier.

### 1. Configurer Git

```bash
git config --global user.name "Votre Nom"
git config --global user.email "votre.email@exemple.com"
```

### 2. Créer le dépôt distant et initialiser le projet

Sur GitHub, créer le dépôt mon-projet-collaboratif avec un README, puis le cloner. Remplacer VOTRE-USERNAME par votre identifiant GitHub.

```bash
git clone https://github.com/VOTRE-USERNAME/mon-projet-collaboratif.git
cd mon-projet-collaboratif
git remote -v
git branch
```

Créer app.js avec ce contenu initial :

```js
console.log("Bonjour depuis l'application !");
```

```bash
git add app.js
git commit -m "feat: ajout du fichier principal app.js"
git push origin main
git log --oneline --graph --all
```

### 3. Développeur 1 : branche de salutation

```bash
git checkout -b feature/salutation
```

Remplacer le contenu de app.js par :

```js
function saluer(nom) {
  return `Bonjour, ${nom} !`;
}

console.log(saluer("Alice"));
console.log(saluer("Bob"));
```

```bash
git add app.js
git commit -m "feat: ajout de la fonction saluer pour personnaliser les messages"
```

### 4. Développeur 2 : branche de compteur

Dans un deuxième terminal, depuis le dossier parent :

```bash
git clone https://github.com/VOTRE-USERNAME/mon-projet-collaboratif.git mon-projet-collaboratif-dev2
cd mon-projet-collaboratif-dev2
git checkout -b feature/compteur
```

Remplacer le contenu de app.js par :

```js
function compterMots(texte) {
  return texte.split(" ").length;
}

console.log("Nombre de mots :", compterMots("Bonjour le monde"));
```

```bash
node app.js
git add app.js
git commit -m "feat: ajout de la fonction compterMots"
git push -u origin feature/compteur
```

### 5. Synchroniser les branches

Dans le premier terminal :

```bash
git fetch origin
git branch -r
git push -u origin feature/salutation
```

- **git fetch** : récupère les changements distants sans modifier la branche courante.
- **git pull** : récupère puis intègre les changements dans la branche courante (merge ou rebase selon la configuration).

### 6. Première Pull Request : compteur

Sur GitHub, ouvrir une Pull Request avec :
- base : main ;
- compare : feature/compteur ;
- titre : feat: ajout du compteur de mots.

Vérifier le code dans Files changed, demander une revue à un collaborateur et, après validation, choisir Create a merge commit pour fusionner la PR. Supprimer la branche distante uniquement après la fusion.

Cette étape est effectuée avant la synchronisation de la salutation afin de provoquer le conflit attendu dans le TP.

### 7. Résoudre le conflit

Dans le premier terminal :

```bash
git checkout main
git pull --ff-only origin main
git checkout feature/salutation
git merge main
git status
```

Git signale un conflit dans app.js, car les deux branches ont remplacé les mêmes lignes.

Remplacer tout le fichier par :

```js
function saluer(nom) {
  return `Bonjour, ${nom} !`;
}

function compterMots(texte) {
  return texte.split(" ").length;
}

console.log(saluer("Alice"));
console.log("Nombre de mots :", compterMots("Bonjour le monde"));
```

Vérifier que les marqueurs de conflit ont été supprimés, puis :

```bash
node app.js
git add app.js
git commit -m "merge: résolution du conflit entre feature/salutation et main"
git push origin feature/salutation
```

### 8. Deuxième Pull Request : salutation

Créer une PR sur GitHub avec :
- base : main ;
- compare : feature/salutation ;
- titre : feat: ajout de la fonction saluer.

Description proposée :

> Ajout de la salutation personnalisée et résolution du conflit avec le compteur de mots. Les deux fonctions sont conservées et vérifiées avec node app.js.

### 9. Revue de code et validation

Le reviewer examine le fichier dans Files changed et peut demander l'ajout d'un commentaire. Ajouter au-dessus de la fonction saluer :

```js
// Fonction de salutation personnalisée.
```

```bash
node app.js
git add app.js
git commit -m "docs: ajout de commentaire à la fonction saluer"
git push origin feature/salutation
```

Le reviewer peut approuver la PR (Approve), puis l'équipe choisit Merge pull request (Create a merge commit) et confirme la fusion. Une approbation réelle nécessite un autre compte GitHub disposant des droits nécessaires ; avec un seul compte, faire une auto-revue sans prétendre avoir reçu une approbation indépendante.

### 10. Nettoyer les branches

Après la fusion, supprimer feature/salutation sur GitHub depuis la PR (si ce n'est pas automatique).

Développeur 1 :

```bash
git checkout main
git pull --ff-only origin main
git branch -d feature/salutation
git fetch --prune
git branch -a
git log --oneline --graph --all
node app.js
```

Développeur 2 :

```bash
git checkout main
git pull --ff-only origin main
git branch -d feature/compteur
git fetch --prune
```

La branche main contient maintenant les deux fonctionnalités.

## Bonnes pratiques

- Utiliser des branches feature/*, fix/* ou hotfix/*.
- Écrire des commits clairs : feat:, fix:, docs:, test:.
- Synchroniser régulièrement avec git fetch.
- Tester le code avant chaque Pull Request.
- Faire relire les modifications avant fusion.
- Supprimer les branches après avoir confirmé leur fusion.
