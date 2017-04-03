# Repository Wild-Exchange par défaut

## Une branche de production saine et cloisonnée

Sur notre dépôt, nous avons besoin de pouvoir gérer le code en production ainsi que les développements en cours.  
Il est donc pertinent de considérer que la branche "master" représente l’état du code en production.  

## Une branche pour développer les fonctionnalités futures

Dans la branche "development” nous allons donc faire de multiples commits pour agrémenter notre logiciel de nouvelles fonctionnalités. Cette branche sera utilisée en pré-production afin que testeurs et clients puissent profiter des avancements du projet et nous faire des retours.

## Des branches spécifiques pour le développement des nouvelles fonctionnalités

Ces branches de développement (feature) permettent de travailler de manière détachée du reste de l’équipe ce qui permet d'appliquer vos modification sur la branche “development” qu’une fois qu'elles sont satisfaisantes et par la même occasion de ne pas polluer les collègues.

Une branche de développement (feature) est créée à partir de la branche "development" et sera, une fois terminée, mergée dans la branche "development" par le biais d'une pull request sur le repository central afin d'effectuer une revue par les autres développeurs.

# Comment procéder

## Création d'une branche de développement spécifique

`$ git checkout -b feature/foo development`  
Cette ligne de commande créée une branche "feature/foo" basée sur l'état actuel de la branche développement.

## Création de commit sur les branches de développement spécifique

Généralement, on effectue un commit lorsqu'une modification ou une correction de bug a été effectuée et testée.  

Sur la branche de développement spécifique où l'on a apporté des modifications faire :  

`$ git status`  
Cette ligne de commande affiche les fichiers qui ont été modifiés  
`$ git add [nom du fichier 1] [nom du fichier 2]`  
Cette ligne de commande ajoute les fichiers au futur commit  
`$ git commit -m "Mettre une message claire des modifications apportées"`  
Cette ligne créée un commit sur la branche de développement spécifique  

##  Pousser les nouveaux développement

Après avoir terminé un développement spécifique, il faut l'intégré dans la branche de développement principale :  

`$ git checkout development`  
Cette ligne de commande permet de changer de branche  
`$ git pull origin development`  
`$ git merge feature/foo`  
Les deux lignes ci-dessus permet de synchroniser la branche locale development avec la branche distante development, de merger la branche locale feature/foo dans la branche locale development afin de faire apparaître d'éventuels conflits.  

Si des conflits sont présents, il faut les corriger puis :  

`$ git checkout feature/foo`  
`$ git add [nom du fichier 1] [nom du fichier 2]`  
`$ git commit -m "Résolution du conflit pour [blabla]"`  
`$ git push`  
Cette ligne permet d'envoyer le travail sur la branche distante feature/foo. Après cela il faudra créer une pull request directement dans Github.

# Install GitKraken

[How to install GitKraken](https://support.gitkraken.com/how-to-install)