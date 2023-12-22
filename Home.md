# Bienvenue sur le wiki MLOPS!

## Cloner son repository
`git clone https://github.com/AxoulDeci/MLOPS.git`


## Les commandes à connaître
### Commandes de bases :

`git pull` _IMPORTANT /!\ récupérer les modifications des collaborateurs avant toute modification de fichiers_

`git status` _trace les modifications des fichiers dans le repository_

`git restore <filename>` _ne prend pas en compte les modifications du fichier précisé avant l'indexation_

`git add .` _permet d'indexer toutes modifications_

`git commit -m "USER : message"` _sauvegarde les modifications avec un message contenant le USER_

`git push -u origin branch` _branch doit être remplacé par le nom de la branche, cette commande pousse le contenu des commits dans le repository_

### Commandes navigation et manipulation des branches

`git switch "nom de la branche"`  _Déplacement dans une branche_

`git branch -M "nom de la branche"` _création d'une nouvelle branche locale_

`git remote add origin https://github.com/AxoulDeci/MLOPS.git` _une fois placé sur la branche cette commande permet d'ajouter la branche au repository_

`git branch --list` _permet de lister les branches du repository_

## Bonnes pratiques de développement

* Ma pull request fusionne ma branche vers main
* Mes librairies sont définit au début de mon code
* Mon code s'exécute sans erreurs
* Mon code est convenablement commenté
* Mon code respecte les normes de nommages
* Aucune ligne de mon code ne dépasse 79 caractères
* Chaque fonction contient un Docstring

## Organisation du repository
3 notesbooks : 
- modelisation.ipynb
- fonc_nettoyage.ipynb
- stats_descriptive.ipynb

Un fichier README.md

Un fichier Requirements.txt contenant tout les packages importé et leur version



