# Cas d'utilisation de Agriotes

<pre>
@startuml
'left to right direction
Utilisateur &lt;|-- Candidat

Utilisateur --> (Lister les prochaines sessions)
  note top of (Lister les prochaines sessions)
    Bénéfice : renseigner sans avoir besoin d'appeler,
et inciter à candidater
  end note

Utilisateur --> (S'inscrire)
Candidat --> (Se connecter)
Candidat --> (Postuler)
@enduml
</pre>