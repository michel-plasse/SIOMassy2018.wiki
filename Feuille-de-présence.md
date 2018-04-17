# Feuille de présence
## Fonctionnalité
En tant qu'administration, je peux renseigner la fiche de présence d'une séance si bien que je peux exploiter ces informations (stats...).
## Tests d'acceptation
1. Pour une séance donnée (id_seance), l'application affiche la liste des présences
1. Chaque présence affiche le nom, le prénom et une case à cocher pour sa présence
1. Si le stagiaire est noté dans la base de données comme présent, la case est cochée
1. S'il est noté absent ou pas noté, la case n'est pas cochée
1. Si je coche ou décoche la case, la base est automatiquement mise à jour
1. La feuille affiche le nom de la session, le jour et le créneau ainsi que le formateur