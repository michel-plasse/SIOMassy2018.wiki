# Cas d'utilisation de Agriotes

```
@startuml
left to right direction

Utilisateur <|-- Candidat
Candidat <|-- Stagiaire
Membre <|-- Stagiaire
Membre <|-- Formateur
Membre <|-- Admin

Utilisateur --> (Lister les formations)
Utilisateur --> (naviguer sur le site)
Utilisateur --> (S'inscrire)

Candidat --> (Postuler)
(Postuler) --> (Répondre au test d'entrée)
Candidat --> (Consulter ses candidature)
Candidat --> (Acceder à son espace perso)
(Acceder à son espace perso) --> (Consulter Notes)

Stagiaire --> (lister formateur)
Stagiaire --> (Consulte les sessions de formations)
Stagiaire --> (Acceder à son espace perso)

Admin --> (Traiter les candidature)
Admin --> (Ajouter Formation)
Admin --> (Ajouter session de Formation)
Admin --> (Gérer formateur)

Formateur --> (Lister ses sessions)
(Lister ses sessions) --> (lister stagiaire par sessions)
Formateur --> (Acceder à son espace perso)

@enduml

a
b
```

