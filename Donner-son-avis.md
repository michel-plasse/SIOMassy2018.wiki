# Donner son avis
_En tant que membre, je peux donner mon avis sur l'application, si bien qu'elle peut être améliorée._

## Tests d'acceptation :
1. Je dois saisir une note entre 0 et 5 (inclus) pour 3 questions : fonctionnalité, ergonomie, esthétisme.
1. Je ne peux donner mon avis qu'une fois.
1. Si je veux le modifier, je peux le faire ultérieurement.
1. La date et l'heure de l'avis sont positionnés automatiquement par l'application à l'instant où je le donne (ou le modifie).
1. Mon avis est ajouté à la liste des avis.
## Diagramme de séquence
![Diagramme de séquence sur donner son avis](https://github.com/michel-plasse/SIOMassy2018/blob/master/doc/sequence-donner-avis.png)
<pre>
@startuml
participant Navigateur
participant Vue
participant Controleur
participant Modèle

Navigateur -> Controleur: GET /donnerAvis
Controleur -> Vue: donnerAvis.jsp
Vue -> Navigateur: formulaire
Navigateur -> Controleur: POST /donnerAvis \navec avisFonctionnalite, avisErgonomie, avisEsthetique
Controleur -> Modèle: AvisDao dao = new AvisDao();\n dao.insert(avis)
Modèle -> Controleur:
Controleur -> Navigateur: redirection
Navigateur -> Controleur: GET avis\n(tous les avis dans l'ordre du plus récent au plus ancien, \navec résumé et pagination)
@enduml
</pre>
