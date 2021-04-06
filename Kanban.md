# Kanban
## Histoire utilisateur
*En tant que* participant,
*Je peux* afficher le kanban,
*Si bien que* je sais en un coup d'oeil où le travail en est.

## Tests d'acceptation
1. Toutes les tâches du canal courant sont affichées.
1. Elles sont réparties en 4 colonnes, suivant leur état : à faire, en cours, fait, bloquant.
1. Chaque tâche affiche son résumé.
1. Chaque tâche pas à faire affiche aussi la liste des personnes qui s'en occupent (prénom nom).
1. Je peux saisir un message sur chaque tâche pas à faire, qui est envoyé aux réalisateurs de la tâche.
1. Je peux supprimer une tâche, si elle n'est pas attribuée, ou si elle m'est attribuée.
1. Je peux attribuer une prorité à chaque tâche (urgent, pressant, normal).
1. Je peux créer une tâche :
   1. Je dois saisir le résumé.
   1. Je peux saisir une priorité et un commentaire.
   1. Par défaut, la priorité vaut « normale ».
1. Je peux glisser/déposer une tâche d'une colonne à une autre, ce qui met à jour le kanban de façon fluide
   1. Si elle est dans à faire, elle va être associée à moi.
   1. Je peux lui associer un autre participant.
   1. La liste de ses participants l'incluera alors.
   1. La date de changement d'état est attribuée à maintenant.
