Ce wiki a pour objectif de donner un peu d'aide concernant git, en expliquant bien comment ça fonctionne, qu'est-ce que c'est un commit, une branche, un repo git, la distinction entre le repo local et le repo distant, etc...

# Un repo git, c'est quoi ?

Pour commencer, git, ça sert a "versionner" son code, c'est à dire enregistrer les changements faits petits à petits, et pouvoir avoir un historique de ce qui a été fait, pouvoir revenir en arrière, etc...

Oubliez github, gitlab, etc... Commençons par simplement `git`, en local.

## Vocabulaire

- `repo`sitory (ou `dépôt` 🥖) : c'est un projet git, qui contient vos commits, vos branches, etc...
- `commit` : c'est comme un "point de sauvegarde", vous sauvegardez les changements par rapport au précédent `commit`, avec un message, etc...
- `branche` : nous verrons plus en détail de quoi il s'agit, mais une branche, c'est comme si vous créiez une nouvelle version en partant d'un `commit`
- `remote` : c'est un "serveur" distant qui contient un `repo`, pour que plusieurs personnes y aient accès.

## Initialiser son repo

Créez un dossier, entrez dedans, et initialisez votre `repo`. 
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
> - `--initial-branch master` permet de préciser que la **branche principale** de notre projet sera "master". Nous verrons le concepte des branches plus tard.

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

Notre fichier est maintenant prêt à être  `commit` (vous pouvez le voir si vous refaites la commande `git status`)  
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
- vous avez fait 2 commits sur master, que vous avez push sur "origin/master" (la branche master du repo distant "origin")
- vous faites un nouveau commit : vous avez donc 1 commit d'avance sur "origin/master"

```mermaid
---
config:
  gitGraph:
    mainBranchName: master
    parallelCommits: true
---

gitGraph:
  branch origin/master
  commit id: "ba37400"
  commit id: "bb9550f"
  checkout master
  commit id: " ba37400"
  commit id: " bb9550f"
  commit id: " e088bd3"
```

Dans ce cas, c'est simple : vous avez juste push vous changements sur "origin/master", et tout va bien ! (On parle de merge `fast-forward`)

## Exemple 2:

Cette fois-ci, il y a un peu de collaboration:
- Vous avez fait 2 commits sur `master`, et les avez push sur `origin/master`
- Quentin a récupéré la branche `origin/master`, a fait un nouveau commit, et à re-push sur `origin/master`
- Vous n'avez pas récupéré les changements de Quentin, et vous avez fait un nouveau commit. 

```mermaid
---
config:
  gitGraph:
    mainBranchName: master
    parallelCommits: true
---

gitGraph:
  branch quentin/master
  branch origin/master
  commit id: "ba37400"
  commit id: "bb9550f"
  commit id: "ec99310"
  checkout master
  commit id: " ba37400"
  commit id: " bb9550f"
  commit id: " e088bd3"
  checkout quentin/master
  commit id: "  ba37400"
  commit id: "  bb9550f"
  commit id: "  ec99310"
```

Problème : la branche `origin/master` n'a pas le même historique que votre branche `master`, alors qu'elles sont censé être les mêmes...
Le push n'est donc pas possible!

Comment éviter cela ?
1. Avant de commit, vous auriez du faire un "pull" pour récupérer les changements de Quentin
2. Vous auriez pu travailler sur une branche séparée !
3. Vous pouvez résoudre le soucis en faisant un "merge"

### 1. Faire un pull avant de commit

Prenez la bonne habitude de toujours utiliser la commande `pull` avant de faire le moindre commit.

Dans ce cas, vous auiez eu:
```mermaid
---
config:
  gitGraph:
    mainBranchName: master
    parallelCommits: true
---

gitGraph:
  branch quentin/master
  branch origin/master
  commit id: "ba37400"
  commit id: "bb9550f"
  commit id: "ec99310"
  checkout master
  commit id: " ba37400"
  commit id: " bb9550f"
  commit id: " ec99310"
  commit id: " e088bd3"
  checkout quentin/master
  commit id: "  ba37400"
  commit id: "  bb9550f"
  commit id: "  ec99310"
```

Vous auriez donc pu simplement ajouter votre commit `e088bd3`, vu que tout l'historique de `origin/master` est aussi présent dans votre branche `master` ! Pas de soucis !

### 2. Travailler avec les branches

C'est là que ça se corse un peu !

Créer une branche, ça revient à dire "je prend le code tel quel, et je m'isole de tous les autres futurs changements".  
Reprenons notre super projet "projet".

#### Créer une branche

Avec la commande `branch`, vous pouvez lister les branches. Avec la commande `switch`, vous pouvez changer de branche!
```bash
> git branch
* master
> git switch -c new_branch
Switched to a new branch 'new_branch'
> git branch
* new_branch
  master
```
> [!NOTE]
> - l'option `-c` permet de créer une nouvelle branche (`c`reate)

Sur VSCode, vous pouvez voir la liste de vos branches en cliquant sur le nom de votre branche en bas à gauche de votre écran:  
<img width="200" alt="image" src="https://github.com/user-attachments/assets/18b89153-ec6e-4f83-b3e7-87b783b4f8a7" />

Vous pouvez alors voir la liste des vos branches (ainsi que les branches sur `origin`), et en créer une nouvelle:  
<img width="300" alt="image" src="https://github.com/user-attachments/assets/e34350a2-b042-46b7-b892-f28e86784286" />

Si vous faites maintenant un commit, il sera sur la branche `new_branch`:
```mermaid
---
config:
  gitGraph:
    mainBranchName: master
---

gitGraph:
  commit id: "ba37400"
  commit id: "bb9550f"
  branch new_branch
  commit id: "e088bd3"
```

Maintenant, imaginons que quelqu'un a fait un commit sur `origin/master`, vous pouvez récupérer ce changement sur votre branche `master` sans soucis, vu que vos changements ne sont pas présents sur cette branche !

```mermaid
---
config:
  gitGraph:
    mainBranchName: master
---

gitGraph:
  commit id: "ba37400"
  commit id: "bb9550f"
  branch new_branch
  commit id: "e088bd3"
  checkout master
  commit id: "ec99310"
```

Il faut bien noter que **tant que vous êtes sur votre branche, vous n'aurez pas les modifications apportées par les autres membres de votre groupe** !

Vous pouvez bien sûr retourner sur la branche `master`, et dans ce cas, vous n'aurez pas les changements apportés sur votre branche !

```bash
> git switch master
Switched to branch 'master'
```

#### Fusionner deux branches

Une fois que vous avez fait tout ce que vous vouliez sur votre branche, l'interêt est quand même de fusionner vos changements avec ceux fait par les autres personnes de votre groupe !

Pour ça, il y a la commande `merge`. Cette commande va **fusionner** la branche que vous **spécifiez** avec la branche **sur laquelle vous êtes**, en créant un nouveau commit de merge.

```bash
> git branch
  new_branch
* master
> git merge new_branch
Updating 909597c..c724dd0
...
```
> [!TIP]
> Lorsque vous faites `git merge`, s'il n'y a pas de conflit, git vous ouvre tout de suite une fenêtre pour noter le message du commit. Pour fermer cette fenêtre:
> - `nano`: faites CTRL+X, CTRL+C
> - `emacs`: faites CTRL+X, CTRL+C
> - `vim`: faites `:wq`


Si les changements sur votre branche `new_branch` sont **compatibles** avec vos changements sur votre branche `master` alors la fusion se passera simplement et sans accros !

> [!NOTE]
> Par "compatible", j'entend que des mêmes fichiers n'ont pas été modifiés aux mêmes endroits ! En effet, git est assez "intelligent" pour fusionner des changements si ceux-ci sont indépendants (création de fichier, modifications de fichiers différents, modifications de fonctions différentes dans un même fichier...)

```mermaid
---
config:
  gitGraph:
    mainBranchName: master
---

gitGraph:
  commit id: "ba37400"
  commit id: "bb9550f"
  branch new_branch
  commit id: "e088bd3"
  checkout master
  commit id: "ec99310"
  merge new_branch
```

Mais si, par malheur, vous avez modifié la même ligne dans le même fichier, alors il y aura un **conflit**.

#### Régler un conflit

Imaginons:
- Dans notre code de base, on importe `from sys import argv` 
- Dans la branche `new_branch`, on ajoute un import `from sys import argv, exit`
- En parallèle, quelqu'un a ajouté dans la branche `master` un import `from sys import argv, flags`

Quand on voudra alors merge `new_branch` dans `master`, git ne saura pas quoi faire avec les 2 versions de la ligne:  
```py
from sys import argv, exit
```
```py
from sys import argv, flags
```

Il va donc vous prévenir, et entrer en mode "merge" tant que vous n'avez pas réglé les conflits:
```bash
> git merge new_branch
Auto-merging code.py
CONFLICT (content): Merge conflict in code.py
Automatic merge failed; fix conflicts and then commit the result.
```

Dans le fichier en conflit, git vous indique clairement le soucis:
```py
<<<<<<< HEAD
from sys import argv, flags
=======
from sys import argv, exit
>>>>>>> new_branch
```

Ce qui est en haut, c'est la version `HEAD` (nous verrons plus tard ce que ça signifie vraiment) : en gros, c'est l'état de votre branche `master`. Ce qui est en dessous, c'est la version du code de votre branche `new_branch` que vous essayez de merge.

Dans le cas présent, vous pouvez simplement remplacer tout ce bloc par une version qui concilie les deux:
```py
from sys import argv, flags, exit
```

Et faire un nouveau commit:
```bash
> git add code.py
> git commit -m "Merge new_branch in master"
```

> [!WARNING]
> Il faut savoir que git *ajoute* bien les lignes en `<<<<<<<`, `=======` et `>>>>>>>` DANS votre code. Il faut **les supprimer** avant de faire votre commit, sinon vous aurez du code invalide.

Sur VSCode, vous pouvez corriger les conflits avec une "interface" qui vous montre les 2 versions, depuis laquelle vous pouvez choisir ce que vous voulez ajouter:  
<img width="400" alt="image" src="https://github.com/user-attachments/assets/58146efd-e0f0-4453-82c9-a05a4615e858" />

En cliquant sur "Resolve in Merge Editor", vous aurez alors la version de la branche que vous souhaitez fusionner à gauche, celle de votre branche actuelle à droite, et le résultat en dessous. Vous pouvez éditer directement le résultat à la main, ou utiliser les boutons proposés:  
<img width="400" alt="image" src="https://github.com/user-attachments/assets/bd5a737b-26f7-4f28-8725-8f42e3a94613" />

Une fois que c'est fait, cliquez sur "Complete merge", puis faites votre commit !

Et voilà ! Vos branches sont fusionnées, et tout conflit est réglé ! Trop fort 😎 

Nous verrons plus en détail les stratégies de merge !

### 3. Résoudre directement le conflit

Enfaite, on peut voir la branche `origin/master` comme une branche différente de notre branche `master`.  
Qui dit branches, dit merge !

Ainsi, dans notre cas, on peut voir notre scénario comme ceci:
```mermaid
---
config:
  gitGraph:
    mainBranchName: master
---

gitGraph
    commit
    commit
    branch origin/master
    commit 
    checkout master
    commit
```

On peut alors faire les opérations suivantes pour régler nos soucis:
```bash
> git fetch origin master
From https://github.com/AiroPi/projet
 * branch            master     -> FETCH_HEAD
> git merge origin/master
Merge made by the 'ort' strategy.
...
> git push
```
> [!NOTE]
> - `git fetch origin master` permet de mettre à jour la branche `origin/master` en téléchargeant les nouveaux commits. **Cela ne change pas vos branches, donc votre code ne change pas directement**.
> - `git merge origin/master`: ici, on voit bien qu'on traite `origin/master` comme une branche classique !

> [!TIP]
> Lorsque vous faites `git merge`, s'il n'y a pas de conflit, git vous ouvre tout de suite une fenêtre pour noter le message du commit. Pour fermer cette fenêtre:
> - `nano`: faites CTRL+X, CTRL+C
> - `emacs`: faites CTRL+X, CTRL+C
> - `vim`: faites `:wq`

De la même manière que tout à l'heure, vous pouvez soit avoir des conflits et devoir les régler, soit le merge se fera tout seul !

Vous pouvez aussi faire ça automatiquement, avec:
```bash
> git pull --no-rebase
```
> [!NOTE]
> - `--no-rebase` permet d'indiquer à git que, si le `pull` ne peut pas être faire directement (il y a des historiques de commits incompatibles), alors la stratégie par défaut ne sera pas `rebase` (et donc sera `merge`). Plus d'infos concernant cela plus tard.

# Fichiers spéciaux

On a vu plus tôt que git stockait ses données dans le dossier `.git`. Mais il existe d'autres fichiers spéciaux que git va interpréter.

## `.gitignore`

Le `.gitignore` est un simple fichier texte contenant une liste de fichiers / dossiers / patterns à ignorer. Ainsi, ces fichiers n'apparaitrons pas lorsque vous utilisez la commande `status` et vous ne pourrez pas les ajouter à vos commits.

C'est particulièrement utile pour exclure les environnements virtuels (`venv`), les fichiers contenant des variables secrètes (`.env`), les fichiers de cache, etc...

Pour un projet python, voilà un exemple que je vous conseil d'utiliser : https://github.com/AiroPi/dotfiles/blob/main/python-project/.gitignore

> [!TIP]
> Si vous avez déjà ajouté des fichiers dans votre projet git, les ajouter au `.gitignore` ne les retirera pas. Pour ça, vous pouvez utiliser la commande:  
> ```bash
> > git rm --cached `git ls-files -i -c --exclude-from=.gitignore`
> ```
> Puis faire un commit

# Récapitulatif

- Ajouter des fichiers à commit
```bash
> git add file1.json file2.py
```
- Faire un commit
```bash
> git commit -m "Message de commit"
```
- Faire un push
```bash
> git push
```
> [!NOTE]
> Si la branche est nouvelle, ajoutez l'option `--set-upstream origin {branche}`
- Faire un pull
```bash
> git pull
```
> [!NOTE]
> Si vous avez une divergence entre la branche sur `origin` et la votre, ajoutez l'option `--no-rebase`
- Changer de branche
```bash
> git switch {branche}
```
- Créer une nouvelle branche
```bash
> git switch -c {branche}
```
- Supprimer une branche
```bash
> git branch -d {branche}
```
- Fusionner une branche dans votre branche actuelle
```bash
> git merge {branche}
```

# Conseils et bonne pratiques

- Faites des branches pour ajouter des fonctionnalités, par exemple avec le nom de la fonctionnalité
- Lorsque vous travailler longtemps sur une branche, pensez à faire des merge de la branche principale de votre projet dans celle où vous travaillez, pour éviter au maximum d'avoir des conflits à la fin
- Prenez l'habitude de faire la commande `pull` avant de faire la moindre modifications, et avant de faire un `commit`.

# Problèmes classiques

## Je ne peux pas faire de pull, il me dit que j'ai des changements en cours

Si vous avez modifié des fichiers, mais que vous voulez faire un `pull` et que ça marche pas... git ne sera pas content ! Heureusement, il y a une méthode simple.

Vous pouvez utiliser la commande `stash` pour vous sortir de là !  

```bash
> git stash
> git pull
> git stash pop
```

Réglez les éventuels conflits que vous pourriez rencontrer :)

# TODO

Il y aurait encore tellement de choses importantes à raconter...

- Les Pull Request, c'est quoi ?
- C'est quoi, un "rebase" ? C'est quoi un merge "fast-forward" ?
- La commande `checkout`, elle sert a quoi ?
- Comment on revert un commit ?
- C'est quoi, le `HEAD` ?
- C'est quoi un fork ?

Mais azy c'est déjà beaucoup...