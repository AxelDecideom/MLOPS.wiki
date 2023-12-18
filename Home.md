# Bienvenue sur le wiki MLOPS!

## Cloner son repository
git clone https://github.com/AxoulDeci/MLOPS.git


## Les commandes à connaître
### Commandes de bases :

git pull #**IMPORTANT /!\** récupérer les modifications des collaborateurs avant toute modification de fichiers

git status #trace les modifications des fichiers dans le repository

git add . #permet d'indexer toutes modifications

git commit -m "USER : message" #sauvegarde les modifications avec un message contenant le USER

git push -u origin branch #branch doit être remplacé par le nom de la branche, cette commande pousse le contenu des commits dans le repository

### Création d'une branche
git branch -M "nom de la branche" #création d'une nouvelle branche locale

git remote add origin https://github.com/AxoulDeci/MLOPS.git #une fois placé sur la branche cette commande permet d'ajouter la branche au repository

## Organisation du repository
3 notesbooks : 
- modelisation.ipynb
- fonc_nettoyage.ipynb
- stats_descriptive.ipynb

Un fichier README.md

Un fichier Requirements.txt contenant tout les packages importé et leur version
