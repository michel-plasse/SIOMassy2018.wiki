# Cas d'utilisation de Agriotes

```
@startuml
left to right direction 

Visiteur <|-- Candidat
Candidat <|-- Stagiaire
Membre <|-- Stagiaire
Membre <|-- Formateur
Membre <|-- Admin
Membre --> (Voir les trombinoscopes)
Membre --> (Accéder à son espace personnel)
Membre   --> (Changer son mot de passe)
Membre --> (Voir et modifier ses informations personnelles)


Visiteur --> (Lister les sessions ouvertes à candidature)
Visiteur --> (S'inscrire)
Visiteur --> (Contacter)
Visiteur --> (Lister les formateurs)

Candidat --> (Postuler)
Candidat --> (Accéder à son espace personnel)

Stagiaire --> (Consulter ses notes)
Stagiaire --> (Voir ses évaluations en cours et à venir)
Stagiaire --> (Créer une équipe)

Admin --> (Traiter les candidatures)
Admin --> (Ajouter une formation)
Admin --> (Ajouter une session de formation)
Admin --> (Gérer les formateurs)

Formateur --> (Lister ses sessions de formation)
Formateur --> (Saisir les notes des stagiaires)
Formateur --> (Gérer ses évaluations)
Formateur --> (Créer projet multi-équipes)

Admin --> (Produire feuilles d'émargement pour un événement :\n cours, réunion d'information, examens)
Admin --> (Saisir les présences ou les absences)
Admin --> (Inscrire un utilisateur)
 
@enduml