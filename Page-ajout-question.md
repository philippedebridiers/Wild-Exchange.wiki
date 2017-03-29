# Récit utilisateur

En tant qu'utilisateur, je souhaite pouvoir poser une question et illustrer celle-ci (exemple de morceau de code, image ou url de site) afin d'approfondir mes connaissances.

# Besoin utilisateur

* Champ titre
* Champ contenu => MarkDown Editor
* Champ catégorie
* Lien ajouter une catégorie

# Critère de validation

* L'ensemble des champs sont renseignés correctement et l'utilisateur clique sur le bouton ajouter.
    * La question est ajoutée en bdd et je suis redirigé vers la page Question / Réponse correspondant à la question nouvellement créée. 
* L'ensemble des champs ne sont pas renseignés correctement et l'utilisateur clique sur le bouton ajouter.
    * Un message d'erreur apparaît sous les champs en erreur et la question n'est pas ajoutée en bdd.
* Je clique sur le lien ajouter une catégorie.
    * La fenêtre modale ajouter une catégorie s'affiche.