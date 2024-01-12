# Guide developeur 
par defaut on demande a l'utilisateur de lancé app.js pour lancé le logiciel par default le logiciel indiquera donc les différentes possibilitées.
ici on affiche la variable app et on attend une interaction en affichant le menu defini dans dans le fichier
le choix login lance le srcipt acceuil 
la connexion en tant qu'etudiant offre une option qui n'est pas implémenté : celle de passer un test 
## le choix register lance le script 
l'inscription demande un username et un password, tout ca est gerer par le fichier login.js
avec 8 caractere minimum pour le mot de passe. apres l'entrée du mot de passe on n'est renvoyé automatiquement ## sur la page de connexion 
une fois connecté en tant que proffesseur on a 5 choix : 
### créer un QCM : 1
lance la fonction filegestion du fichier selectionQuestion 

    a nouveau 5 choix : 

       ajouter une question : 1
       lance la fonction choixExamen qui lance la fonction affichageDossier qui affiche les differents dossier 
       de question et ensuite choixFichier nous demande de choisir un fichier pour le donner en parametre a 
       entrerDansFichier

       supprimer une question : 2
       lance supprimer question dans le fichier sélection de question qui affiche les question ajouté et ainsi 
       l'utilisateur fait sont choix et la question est supprimer 

       afficher les question : 3
       lance la fonction afficherQuestions qui si des question sont présente ecrit dans la console les question 
       ajouté

       generer l'examen : 4 
       lance la fonction générerExamen, la fonction vérifie si la longueur du questionnaire est valide, ensuite 
       elle demande si l'on veut changer l'ordre des question, elle gère cela avec des inputs de nombre par 
       l'utilisateur et réaffiche la liste des questions a chaque fois 

       quitter le gestionnaire de fichier : 5
       reviens a la page d'accueil



### créer une VCard : 2
lance createVCard dans le fichier VCard. le fichier ne contient qu'une fonction qui est de créer cette VCard en respectant la norme imposée 

### simulation du passage d'un test : 3
lance la fonction chargé examen du fichier testExamen, qui nous affiche une liste d'examen deja pret, qui lance donc le fonction test examen qui gère l'affichage des question et la gestion des imputs utilisateur pour déterminer si la réponse est vrai ou fausse 

### recherche de question : 4
lance la fonction searchQuestion dans le fichier searchQuestions qui recoit les keyword de l'utilisateur, displayMatchingQuestion est lancé avec les keywords en paramètre. elle parcours tout les fichier de question en comparant les keywords et en renvoyant toute les question concerné
  
### deconnexion : 5
l'utilisateur est déconnecté. la page d'accueil est réafficher 