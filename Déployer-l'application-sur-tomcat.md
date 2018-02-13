## Déploiement en local (sur sa propre machine)
1. Dans "modifier les variables d'environnement pour ce système" :
   1. Cliquer sur Variables d'environnement
   1. Cliquer sur "Nouvelle" si JAVA_HOME n'est pas présente, ou "Modifier" sinon
   1. Nom de variable = JAVA_HOME
   1. Valeur de la variable = path du jdk. Ex : "C:\Program Files\Java\jdk1.8.0_101"
   1. Cliquer sur "Nouvelle" si JRE_HOME n'est pas présente, ou "Modifier" sinon
   1. Nom de variable = JRE_HOME
   1. Valeur de la variable = path de la jre. Ex : "C:\Program Files\Java\jre1.8.0_144"
1. Dans le repertoire tomcat \ conf
   1. Modifier le fichier "tomcat-users.xml"
   1. Y ajouter un role et un user pour pouvoir administrer tomcat :
   Ex : <role rolename="tomcat"/>
        <role rolename="manager-gui"/>
        <user username="tomcat" password="tomcat" roles="tomcat, manager-gui"/>
1.  Dans une fenêtre DOS
   1. Aller via l'explorateur Windows dans le repertoire bin de tomcat
   1. Taper dans la barre d'adresse cmd (invite de commande)
   1. Dans la fenêtre DOS, lancer la commande startup.bat => Le serveur se lance
1.  Dans localhost:8080/manager
   1. Rentrer le nom d'utilisateur et le mot de passe.
   1. Dans la rubrique "Deployer" ajouter le fichier war de notre projet qui
se trouve dans le repertoire "dist" à la racine du projet.
   1. si ce fichier n'existe pas ou si il faut le mettre à jour il est possible
d'utiliser la commande "Clean and build" dans Netbeans.