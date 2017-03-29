# Récit utilisateur

En tant qu'utilisateur, je souhaite pouvoir accéder au fil complet d'une question avec ses réponses afin de pouvoir approfondir mes connaissances sur une question déjà traitée.

# Besoin utilisateur

* Affichage question
* Affichage liste des réponses
* Sur chaque réponse
    * Bouton résolu (s'affiche pour l'utilisateur ayant posé la question et si la question n'est pas marquée comme résolu)
    * Affichage nombre de vote
    * Bouton + vote (s'affiche tout le temps sauf pour l'utilisateur associé à la réponse et si l'utilisateur a déjà voté pour cette réponse)
* Champ réponse => MarkDown Editor

# Critère de validation

* J'accède à la page question/réponse d'une question que j'ai posée.
    * Je visualise ma question ainsi que l'ensemble des réponses associées. Le bouton résolu s'affiche sur chaque réponse. Le bouton + vote s'affiche sur chaque réponse.
* J'accède à la page question/réponse d'une question que je n'ai pas posée.
    * Je visualise la question ainsi que l'ensemble des réponses associées. Le bouton résolu n'est pas affiché. Le bouton + vote s'affiche sur chaque réponse sur lesquelles je n'ai pas effectué de vote.
* Je clique sur le bouton résolu.
    * La question est marquée comme résolu et le bouton résolu n'est plus affiché.
* Je clique sur le bouton + vote d'une réponse.
    * Le nombre de vote s'incrémente de 1 pour la réponse concernée et le bouton + vote de la réponse disparaît.