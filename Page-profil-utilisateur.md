# Récit utilisateur

En tant qu'utilisateur, je souhaite pouvoir modifier mes informations de profil afin d'actualiser mes données personnelles.

# Besoin utilisateur

* Champ Nom
* Champ Prénom
* Champ Email
* Champ Mot de passe
* Champ Confirmation mot de passe
* Champ Photo profil
* Champ url profil linkedin
* Champ url profil tweeter
* Champ url profil github
* Champ centres d'intérêts (Catégories)
* Liste déroulante Profil utilisateur
    * Elève
        * Champ Ville de l'école
    * Ancien élève
        * Champ Poste
        * Champ Entreprise
        * Champ Ville de l'école
    * Staff formateur
        * Champ Ville de l'école
    * Staff manager et autre
        * Champ Ville de l'école

# Critère de validation

* L'ensemble des champs sont renseignés correctement et l'utilisateur clique sur le bouton modifier.
    * Les informations du profil utilisateur sont modifiées en bdd et un message de succès est affiché.
* L'ensemble des champs ne sont pas renseignés correctement et l'utilisateur clique sur le bouton modifier.
    * Un message d'erreur apparaît sous les champs en erreur et les informations du profil utilisateur ne sont pas modifiées en bdd.