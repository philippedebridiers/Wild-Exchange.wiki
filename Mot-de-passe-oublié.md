# Récit utilisateur

En tant qu'utilisateur, je souhaite pouvoir réinitialiser mon mot de passe afin de pouvoir me connecter au site Wild Exchange.

# Besoin utilisateur

* Champ mail

# Critère de validation

* Le champ est renseigné correctement et l'utilisateur clique sur le bouton envoyer.
    * Un mail est envoyé avec un nouveau mot de passe si l'utilisateur est existant en bdd et l'utilisateur est redirigé sur la page d'accueil.
* Le champ n'est pas renseigné correctement et l'utilisateur clique sur le bouton envoyer.
    * Un message d'erreur apparaît sous le champ en erreur.