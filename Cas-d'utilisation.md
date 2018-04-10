# Cas d'utilisation de Agriotes
1. Julie => Créer une évaluation
1. Julie  => Inscription
1. Soumana => Historique des échanges avec les contacts
1. Soumana => Invitation à un évènement (réunion d'information, examen ...)
1. Mohamed => Evaluations du stagiaire et du formateur
1. Mohamed => Entrer les notes
1. Yohan => Publication de documents par le formateur
1. Yohan => 
1. Anthony => Lister les sessions ouvertes
1. Anthony => Saisir la feuille de présence
1. Dylan => Gestion des candidatures (changer leur état)
1. Dylan => Lister les sessions ouvertes
1. Sébastien => Inscription
1. Sébastien => Mise à jour de son profil (upload de sa photo)
1. Ronan => Donner un avis
1. Ronan => Lister les avis
1. Jean-Yves => Trombinoscope
1. Jean-Yves => ?


![Schéma des cas d'utilisation](https://github.com/michel-plasse/SIOMassy2018/blob/master/doc/cas-utilisation.png)
```
@startuml
left to right direction 

Visiteur <|-- Candidat
Candidat <|-- Stagiaire
Membre <|-- Stagiaire
Membre <|-- Formateur
Membre <|-- Admin

Visiteur --> (Lister les sessions ouvertes à candidature)
Visiteur --> (Contacter)
Visiteur --> (S'inscrire)
Visiteur --> (Lister les formateurs)
Visiteur --> (Donner son avis)
Visiteur --> (Consulter les avis)

Candidat --> (Postuler)
Candidat --> (Accéder à son espace personnel)

Membre --> (Changer son mot de passe)
Membre --> (Voir les trombinoscopes)
Membre --> (Accéder à son espace personnel)
Membre --> (Voir et modifier ses informations personnelles)

Stagiaire --> (Consulter ses notes et ses évaluations\n en cours et à venir)
Stagiaire --> (Voir son planning)
Stagiaire --> (Créer une équipe)

Admin --> (Traiter les candidatures)
Admin --> (Gérer les contacts)
Admin --> (Inscrire un stagiaire)
Admin --> (Voir le planning d'une session ou d'un formateur)
Admin --> (Voir un stagiaire\nfiche, notes, présences)
Admin --> (Produire feuilles d'émargement pour un événement :\n cours, réunion d'information, examens)
Admin --> (Saisir les présences ou les absences)
Admin --> (Gérer les formateurs)
Admin --> (Ajouter une formation)
Admin --> (Ajouter une session de formation)

Formateur --> (Lister ses sessions de formation)
Formateur --> (Voir son planning)
Formateur --> (Saisir les notes des stagiaires)
Formateur --> (Gérer ses évaluations)
Formateur --> (Créer projet multi-équipes)
@enduml