## Pré-requis
Git. C'est tout ! (prend ça Lucas)

## Mise en place
Se mettre dans le dossier de son choix : la commande suivante va cloner le dépôt dans un nouveau sous-dossier `Orient-Yourself`.
- `git clone https://github.com/imac2018/Orient-Yourself`
- `cd Orient-Yourself`

## Début d'une session de dev'
Télécharger les derniers changements faits sur le dép^ot : 
- `git pull`

## Pendant la session de dev'
Quand vous estimez que vous avez complété une "étape" : 
- `git add -A` (ajouter aux changement tous les fichiers modifiés)
- `git commit -m "Implémenté les transitions transparentes des logos."` (exemple de message)

Répéter autant de fois que jugé nécéssaire. A savoir :  
Plus y'a de commits, plus il est facile de raisonner sur les conflits (voir **Conflits**).

## Fin d'une session de dev'
- `git pull` (Seulement nécéssaire si quelqu'un a `push` entre temps. Voir **Conflits**)
- `git push origin master` (Envoyer les changements au serveur)

## Conflits
L'unité de changement dans Git est la **ligne** (Autrement dit, Git opère sur des lignes, et non caractère par caractère).  
C'est à dire que si conflit il y a, Git conserve les lignes concernées, et vous avez une vue de ce genre :  
![Exemple de conflit](https://github-images.s3.amazonaws.com/enterprise/11.10.340/user/assets/images/mac/changes/merge_conflict_sample.png)  
Si on vous demande de résoudre un conflit, il faut modifier les fichiers sources concernés en retirant les lignes `<<<<<<<`, `======`... et effacant les lignes de code qu'on ne veut pas conserver.