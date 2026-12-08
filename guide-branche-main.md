# Se placer sur la branche `main`

Le dépôt se trouve dans `C:\Users\ngoub\Documents\mariage\mariage-d-d`. Dans VS Code, vérifie que tu as ouvert ce dossier, et non le dossier `website`.

## Depuis le terminal

Ouvre le terminal intégré de VS Code, puis exécute :

```powershell
cd C:\Users\ngoub\Documents\mariage\mariage-d-d
git status
git fetch origin
git switch main
git pull --ff-only origin main
```

`git switch main` sélectionne la branche locale `main`. La commande `git pull` récupère ensuite les dernières modifications de la branche distante `origin/main`.

Si Git indique que la branche locale `main` n'existe pas, crée-la en suivant la branche distante :

```powershell
git switch --track origin/main
```

Pour vérifier la branche active :

```powershell
git branch --show-current
git status -sb
```

La première commande doit afficher `main`. Si le dépôt est à jour, la seconde affiche `## main...origin/main`.

## Depuis l'interface de VS Code

1. Ouvre le dossier `C:\Users\ngoub\Documents\mariage\mariage-d-d`.
2. Clique sur le nom de la branche dans la barre d'état, en bas à gauche.
3. Sélectionne `main` dans la liste.
4. Lance **Git: Pull** depuis la palette de commandes (`Ctrl+Shift+P`) pour récupérer les derniers changements.

## Si tu as des modifications locales

Avant de changer de branche, vérifie `git status`. Si des fichiers modifiés empêchent le changement, enregistre ton travail avec un commit ou mets-le temporairement de côté :

```powershell
git stash push -u -m "travail en cours"
git switch main
git stash pop
```

Ne supprime pas tes modifications pour changer de branche. `git stash pop` les réapplique après le changement.
