# Cas d'utilisation de Agriotes

```
@startuml
left to right direction 

Utilisateur <|-- Candidat
Candidat <|-- Stagiaire
Membre <|-- Stagiaire
Membre <|-- Formateur
Membre <|-- Admin
Membre --> (Voir les trombinoscopes)
Membre --> (Acceder à son espace perso)
Membre   --> (Changer son mot de passe)
Membre --> (Voir et modifier ses informations personnelles)


Utilisateur --> (Lister les formations)
Utilisateur --> (naviguer sur le site)
Utilisateur --> (S'inscrire)
Utilisateur --> (Contacter)
Utilisateur --> (Lister les formateurs)

Candidat --> (Postuler)
Candidat --> (Consulter ses candidatures)
Candidat --> (Acceder à son espace perso)

Stagiaire --> (Consulte les sessions de formations)
Stagiaire --> (Consulter Notes)
Stagiaire --> (Voir ses évaluations en cours et à venir)

Admin --> (Traiter les candidature)
Admin --> (Ajouter Formation)
Admin --> (Ajouter session de Formation)
Admin --> (Gérer formateur)

Formateur --> (Lister ses sessions de formation)
(Lister ses sessions de formation) <.. (lister stagiaire par sessions): << extends >>
Formateur --> (Saisir les notes des stagiaires)
Formateur --> (Gérer ses évaluations)

Admin --> (Produire feuilles d'émargement pour un événement :\n cours, réunion d'information, examens)
Admin --> (Saisir les présences ou les absences)
Admin --> (Inscrire une utilisateur)
 
@enduml