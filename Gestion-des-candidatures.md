# Gestion des candidatures
## Fonctionnalité
En tant qu'administration, je peux gérer les candidatures si bien qu'elles sont toujours à jour.

## Tests d'acceptation
1. Je peux lister les candidatures aux sessions ouvertes.
1. La liste affiche le nom et prénom, l'email et le téléphone, la date de la candidature et l'état.
1. La liste est triée par date de candidature de la plus ancienne à la plus récente.
1. Je peux filtrer par session (ouverte) et par états de la candidature.
1. Je peux changer l'état de chaque candidature depuis la liste.
1. Le changement se fait via ajax, ce qui est plus rapide.

## Séquence
Servlet -> Modèle: dao = new RechercheCandidature();\ndao.setTri(...);\nList<Candidature> result = dao.getResults();