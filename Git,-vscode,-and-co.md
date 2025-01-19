Ce wiki a pour objectif de donner un peu d'aide concernant git, en expliquant bien comment ça fonctionne, qu'est-ce que c'est un commit, une branche, un repo git, la distinction entre le repo local et le repo distant, etc...

# Un repo git, c'est quoi ?

Pour commencer, git, ça sert a "versionner" son code, c'est à dire enregistrer les changements faits petits à petits, et pouvoir avoir un historique de ce qui a été fait, pouvoir revenir en arrière, etc...

Oubliez github, gitlab, etc... Commençons par simplement `git`, en local.

## Initialiser son repo

Créez un dossier, entrez dedans, et faites initialisez votre repo (git créé un dossier `.git` qui contiendra l'historique des changements, etc...)  
```bash
> mkdir projet
> cd projet
> git init
Initialized empty Git repository in /tmp/projet/.git/
> ls -a
.       ..      .git
```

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

Pour le 1, indice: la commande `git status` ce qu'il faut faire:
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


