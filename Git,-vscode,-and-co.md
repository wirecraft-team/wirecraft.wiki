Ce wiki a pour objectif de donner un peu d'aide concernant git, en expliquant bien comment ça fonctionne, qu'est-ce que c'est un commit, une branche, un repo git, la distinction entre le repo local et le repo distant, etc...

# Un repo git, c'est quoi ?

Pour commencer, git, ça sert a "versionner" son code, c'est à dire enregistrer les changements faits petits à petits, et pouvoir avoir un historique de ce qui a été fait, pouvoir revenir en arrière, etc...

Oubliez github, gitlab, etc... Commençons par simplement `git`, en local.

## Initialiser son repo

Créez un dossier, entrez dedans, et faites initialisez votre repo (git créé un dossier `.git` qui contiendra l'historique des changements, etc...)  
```bash
> mkdir projet
> cd projet
> git init --initial-branch master
Initialized empty Git repository in /tmp/projet/.git/
> ls -a
.       ..      .git
```
> [!NOTE]
> - `git init` permet de créer un nouveau repo git (un dossier `.git` est ajouté à votre répertoire courant, il contiendra tout l'historique créé par git).  
> - `--initial-branch master` permet de préciser que la **branche principale** de notre projet sera "master". Nous verrons le concept des branches plus tard.

## Faire son premier commit

Commencez donc par créer un nouveau fichier: vous pouvez voir que git à remarqué qu'un nouveau fichier a été créé avec la commande `status`
```bash
> touch code.py
> git status
...
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        code.py
...
```

Sous VSCode, c'est aussi visible:  
<img width="288" alt="image" src="https://github.com/user-attachments/assets/24c0e352-fbca-440d-8e58-70d2ff08f694" />

Le but est donc de faire un "commit", c'est à dire d'enregistrer ce changement, dans notre historique !  
Pour ça, il faut:
1. préciser à git quels sont les fichiers qu'on veut include dans notre commit
2. faire notre commit

Pour le 1, indice: la commande `git status` indique ce qu'il faut faire:
```bash
> git add code.py
```

Sur VSCode, ça revient à cliquer sur le "+" à côté du fichier:  
<img width="285" alt="image" src="https://github.com/user-attachments/assets/b6b84d65-42af-46d0-b1a5-eb04471c6087" />

Notre fichier est maintenant prêt à être "commit" (vous pouvez le voir si vous refaites la commande `git status`)  
```bash
> git status
...
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   code.py
...
```

Pour le 2, c'est le tour de la commande `commit` !

```bash
> git commit -m "Ajout du fichier code.py"
[master (root-commit) c7144e6] ajout du fichier code.py
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 code.py
```

Sur VSCode (le gros bouton commit, après avoir mis un message):  
<img width="288" alt="image" src="https://github.com/user-attachments/assets/1a2b1b7b-3a04-4611-95ba-3e50bb142388" />

## Faire un nouveau commit

Modifiez le fichier `code.py`.  
De même que avant, avec `git status` vous pouvez voir que ce fichier a été changé (pareil sur VSCode). Ajoutez le avec `git add` ou le `+` sur VSCode puis faites un nouveau commit !

Dans votre historique, vous aurez donc 2 commits:  
```bash
> git log
commit d029db727e231794db4764924d5752999ddb460f (HEAD -> master)
Author: AiroPi <47398145+AiroPi@users.noreply.github.com>
Date:   Sun Jan 19 18:20:45 2025 +0100

    modification fichier code.py

commit c324d07dd66a2cc6d2e6b475fa9fa1be97d70669
Author: AiroPi <47398145+AiroPi@users.noreply.github.com>
Date:   Sun Jan 19 18:18:25 2025 +0100

    Ajout du fichier code.py
```

Sur VSCode:  
<img width="442" alt="image" src="https://github.com/user-attachments/assets/ed542d75-77e9-4915-bcba-7f2055ecccf2" />

Bon, c'est cool tout ça, mais on va pas travailler seul, ça sert à rien si tout est en local!

# Github & co...

L'objectif, ce serait qu'au lieu d'avoir vos changements sur votre PC en local, ceux-ci soient disponible quelque part sur ✨ internet ✨ !  
Et c'est pour ça que GitHub a été créé 😄 en gros, GitHub, c'est un peu un Google Drive conçut pour stocker votre projet, **ainsi que le dossier `.git`**, et qui est capable de le *lire*.

## Créez un repo distant sur Github

Pour publier votre super code, allez sur https://github.com/, et créez un nouveau "repo":  
![image](https://github.com/user-attachments/assets/e5e41396-842c-441a-8d4e-4fc8d620a8dc)

Donnez-lui un nom, définissez le en publique ou privé, ignorez pour l'instant tout ce qui est "README", ".gitignore" ou "license".

## Liez votre repo local au repo distant

Copiez le lien du repo github, et dans votre projet, faites:  
```bash
> git remote add origin https://github.com/AiroPi/projet.git
```
> [!NOTE]
> - `git remote add` indique que vous allez ajouter un "endroit distant" où vous pourrez envoyer votre code.  
> - `origin` est le nom par lequel on le désignera lorsque l'on voudra envoyer/récupérer des changements. On pourrait imaginer avoir plusieurs endroits distants où envoyer notre code, mais dans les faits il y en a qu'un seul dans 99% des cas, et le nom par convention est "origin".  
> - `https://github.com/AiroPi/projet.git` est l'adresse où se trouve le répertoire distant. *Pensez à utiliser la votre*.

> [!IMPORTANT]
> Utilisez pour l'instant le lien commençant `https://`. Celui-ci vous demandera vos identifiants de connexion, mais nous verrons plus loins comment utiliser le lien commençant par `git@` (SSH), qui ne demandera plus d'entrer vos identifiants.

## Envoyez votre projet sur GitHub

Actuellement, votre historique (local) ressemble à ceci:  
```mermaid
%%{init: { 'gitGraph': {'mainBranchName': "master"}} }%%
gitGraph
    commit id: "Ajout fichier main.py"
    commit id: "modification fichier main.py"
```

En revanche, sur le répertoire distant, il n'y a **rien** !

Il est donc temps d'envoyer votre repo local sur Github !
```bash
> git push --set-upstream origin master   
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 8 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (6/6), 849 bytes | 849.00 KiB/s, done.
Total 6 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/AiroPi/projet.git
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.
```
> [!NOTE]
> - `git push` permet d'envoyer les modifications locales vers votre repo distant
> - `--set-upstream` indique ici que notre branche locale `master` sera liée à la branche distante `master` du répertoire distant `origin` (qu'on a lié plus tôt). Ainsi, à l'avenir, on aura simplement à faire `git push` et git se souviendra que cette branche est liée à la branche `master` du répertoire distant `origin`.

Vous voyez maintenant sur Github vos fichiers, vos 2 commits, votre branche `master`...  
![image](https://github.com/user-attachments/assets/3a20c143-19ac-4183-bf21-6dea3fac18dc)

> [!IMPORTANT]
> Il est **important** de voir le repo distant sur Github comme un ordinateur qui contient un projet git, mais sur lequel vous ne pouvez pas vous connecter et faire vos changements directement. Toutes les modifications doivent être *envoyées* depuis un repo local.

## Et si quelqu'un veut contribuer au projet ?

Vous pouvez faire l'inverse: plutôt que d'envoyer vos modifications, vous pouvez les récupérer:  
```bash
> mkdir projet
> cd projet
> git init --initial-branch master
Initialized empty Git repository in /tmp/.git/
> git remote add origin https://github.com/AiroPi/projet.git
> git pull --set-upstream origin master
```
> [!NOTE]
> - `git pull` permet de récupérer les modifications distantes vers votre repo local
> - `--set-upstream` indique ici que notre branche locale sur la quelle on est (`master`) sera liée à la branche distante nommée `master` pour le repo distant `origin`. Ainsi, à l'avenir, on aura simplement à faire `git pull` et git se souviendra que cette branche est liée à la branche `master` du répertoire distant `origin`.

Mais bon, il est bien plus simple pour faire tout ça automatiquement !  
```bash
> git clone https://github.com/AiroPi/projet.git
```

Et voilà 😄 (privilégiez cette méthode, elle fait automatiquement tout ce qui a été fait dans l'exemple ci-dessus).

# Branche par ci, branche par là... Qu'est-ce que c'est ??

Une des choses qui fait la puissance de git, ce sont les **branches** !
Maintenant que votre projet est sur Github, d'autres personnes peuvent contribuer en parallèle de vous !

Et je vous rappel qu'avec git, il y a une **distinction** entre:
- les modifications en cours faites à votre code
- les modifications enregistrée (sous forme de **commit**) mais seulement sur votre repo local
- les modifications enregistrée (sous forme de **commit**) et que vous avez envoyé sur le repo distant

Tout ça peut amener à bien des problèmes 😵‍💫

## Exemple 1:

Dans un cas normal, imaginons:
- Romain a fait 2 commits sur master, et il push sur "origin/master" (la branche master du repo distant "origin")
- Il refait un nouveau commit : il a donc 1 commit d'avance sur "origin/master"

```mermaid
---
config:
  gitGraph:
    mainBranchName: romain/master
    parallelCommits: true
---

gitGraph:
  branch origin/master
  commit id: "ba37400"
  commit id: "bb9550f"
  checkout romain/master
  commit id: " ba37400"
  commit id: " bb9550f"
  commit id: " e088bd3"
```

Dans ce cas, c'est simple : il a juste push ses changements sur "origin/master", et tout va bien !

## Exemple 2:

Cette fois-ci, il y a un peu de collaboration:
- Romain a fait 2 commits sur master, et il a push sur origin/master
- Quentin a récupéré la branche origin/master, a fait un nouveau commit, et à re-push sur origin/master
- Romain n'a pas récupéré les changements de Quentin, et a fait un nouveau commit. 

```mermaid
---
config:
  gitGraph:
    mainBranchName: romain/master
    parallelCommits: true
---

gitGraph:
  branch quentin/master
  branch origin/master
  commit id: "ba37400"
  commit id: "bb9550f"
  commit id: "ec99310"
  checkout romain/master
  commit id: " ba37400"
  commit id: " bb9550f"
  commit id: " e088bd3"
  checkout quentin/master
  commit id: "  ba37400"
  commit id: "  bb9550f"
  commit id: "  ec99310"
```

Problème : la branche "origin/master" n'a pas le même historique que la branche "romain/master", alors qu'elles sont censé être les mêmes...
Le push n'est donc pas possible!

Comment éviter cela ?
1. Avant de commit, Romain aurait du faire un "pull" pour récupérer les changements de Quentin
2. Romain aurait pu travailler sur une branche séparée !
3. Romain peut résoudre le soucis en faisant un "merge"

### 1. Faire un pull avant de commit

Prenez la bonne habitude de toujours utiliser la commande `pull` avant de faire le moindre commit.

Dans ce cas, Romain aurait eu:
```mermaid
---
config:
  gitGraph:
    mainBranchName: romain/master
    parallelCommits: true
---

gitGraph:
  branch quentin/master
  branch origin/master
  commit id: "ba37400"
  commit id: "bb9550f"
  commit id: "ec99310"
  checkout romain/master
  commit id: " ba37400"
  commit id: " bb9550f"
  commit id: " ec99310"
  commit id: " e088bd3"
  checkout quentin/master
  commit id: "  ba37400"
  commit id: "  bb9550f"
  commit id: "  ec99310"
```

Il aurait donc pu simplement ajouter son commit `e088bd3`, vu que tout l'historique de "origin/master" est aussi présent dans sa branche master ! Pas de soucis !

### 2. Créer une branche séparée

C'est là que ça se corse un peu !