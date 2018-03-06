# Cas d'utilisation de Agriotes

1. Candidature
```
@startuml
CandidatInscrit --> ("Je viens")
CandidatInscrit --> ("Je ne viens pas")

("Je viens") --> (Test+Entretien)
("Je viens") --> (Absent Tests)
(Absent Tests) --> (BDDAbsenceTests)

(Test+Entretien) --> (OKTest)
(Test+Entretien) --> (KOTest)

(OKTest) --> (mail Confirmation inscription)
(KOTest) --> (mail ListeAttenteinscription)
@enduml
```

