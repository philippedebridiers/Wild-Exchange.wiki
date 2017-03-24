# Repository Wild-Exchange par défaut

## Une branche de production saine et cloisonnée

Sur notre dépôt, nous avons besoin de pouvoir gérer le code en production ainsi que les développements en cours.  
Il est donc pertinent de considérer que la branche "master" représente l’état du code en production.  

## Une branche pour développer les fonctionnalités futures

Dans la branche "development” nous allons donc faire de multiples commits pour agrémenter notre logiciel de nouvelles fonctionnalités. Cette branche sera utilisée en pré-production afin que testeurs et clients puissent profiter des avancements du projet et nous faire des retours.

## Des branches spécifiques pour le développement des nouvelles fonctionnalités

Ces branches de développement (feature) permettent de travailler de manière détachée du reste de l’équipe ce qui permet d'appliquer vos modification sur la branche “development” qu’une fois qu'elles sont satisfaisantes et par la même occasion de ne pas polluer les collègues.

Une branche de développement (feature) est créée à partir de la branche "development" et sera, une fois terminée, mergée dans la branche "development" par le biais d'une pull request sur le repository central afin d'effectuer une revue par les autres développeurs.

# 