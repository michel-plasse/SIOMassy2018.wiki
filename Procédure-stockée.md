L'objectif est d'avoir des données pour les tests fonctionnels et unitaires, où un @Before
appellera la procédure pour réinitialiser la base.

La procédure peut dépendre d'un paramètre de type date, qui permet de faire évoluer les données
temporelles. Les données doivent être parlantes (pas de titi, toto, etc.). Il faut spécifier explicitement les identifiants, sans utiliser les auto_increment : ainsi, nous savons exactement comment relier les données.
Il nous faut :
1. 2 formations
1. Au moins 2 sessions par formation => 4. Une ouverte à candidature, et une en cours dans une
formation. Dans l'autre, 1 en cours et une passée.
1. 5 ou 6 stagiaires par session, dont 1 a suivi une formation en cours et une passée => au moins 15.
Candidatures en plus dans les sessions => combien en faut-il ?
1. Des échanges pour quelques personnes, mais 5 par personne => 12.
1. Une ou 2 réunions d'information (invitation)
1. 3 formateurs + 2 membres de l'administration (gestionnaire).
1. 3 évaluations (1 passée, 1 à venir, et 1 aujourd'hui) pour 2 formateurs => 6. Toutes dans la même session.
1. Des notes pour les évaluations passées.

Récupérer aussi des photos du domaine public et des cvs à mettre sur notre serveur (pas sur github).

Remarque : écrire
<pre>INSERT INTO personne(.....) VALUES
(1ere ligne),
(2e ligne),
...;</pre>
parce que ça va plus vite
