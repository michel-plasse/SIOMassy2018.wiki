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
Utilisateur --> (Lister les formateurs)

Candidat --> (Postuler)
Candidat --> (Consulter ses candidatures)
Candidat --> (Acceder à son espace perso)

Stagiaire --> (Consulte les sessions de formations)
Stagiaire --> (Acceder à son espace perso)
Stagiaire --> (Consulter Notes)

Admin --> (Traiter les candidature)
Admin --> (Ajouter Formation)
Admin --> (Ajouter session de Formation)
Admin --> (Gérer formateur)

Formateur --> (Lister ses sessions)
(Lister ses sessions) <.. (lister stagiaire par sessions): << extends >>
Formateur --> (Acceder à son espace perso)

@enduml
```

