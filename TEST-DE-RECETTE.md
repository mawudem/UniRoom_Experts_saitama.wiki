le lien vers le TEST DE RECETTE : https://1drv.ms/w/s!AgMHeaDHIUrMhDMIGSdKKbMXI9Md?e=WStgt5

Réalisé par  


Kokouvi Mawudem KOLEDZI 


Anna Valier  


 
    ## Introduction 

Le test de recette est une étape importante du processus de développement logiciel. Il permet de vérifier que le logiciel développé respecte bien les spécifications fonctionnelles et non fonctionnelles du cahier des charges. 

Dans le cadre du projet de gestion des emplois du temps d'une université, les tests de recette ont été réalisés sur l'ordinateur du développeur. 

 

 

    ## Objectif des tests: 

 

Les objectifs des tests de recette étaient les suivants : 

    Vérifier que le logiciel permet de répondre aux besoins des utilisateurs, tels que définis dans le cahier des charges. 

    Identifier et corriger les éventuels bugs ou défauts de conception. 

    Environnement sur lequel les tests seront effectués, équipe impliqué et planning : 

 

## Environnement 

Les tests ont été effectués sur l'ordinateur du développeur, sous Windows 10. 

 

    ## Résultats des tests: 

 

Les résultats des tests ont été globalement satisfaisants. Le logiciel répond bien aux besoins des utilisateurs et les éventuels bugs ou défauts de conception ont été identifiés et corrigés. 

 

 

**SCN_1**: L’utilisateur cherche à connaître pour un cours donné les salles associées et savoir quelles sont les capacités maximales des salles. 

 

**TEST1**: Succès 

* **Identifiant** : SPEC 1 

* **Titre** : Demander les salles d’un cours 

* **Description** : L’utilisateur demande quelles salles de cours sont associées à quels cours. 

* **Résultat**(s) attendu(s): Le logiciel doit lui demander l’identifiant du cours dont il veut connaître la salle associée.  

1.1) Si l’identifiant existe, le système affiche les salles associées au cours. 

1.2) Si l’identifiant n’existe pas, le système affiche un message d’erreur à l’utilisateur l'informant qu’aucune salle ne correspond à ce cours et il lui permet de rentrer un nouvel identifiant. 

 

**TEST2**: succès 

* **Identifiant** : SPEC 2 

* **Titre** : Récupérer les capacités maximales d'une salle. 

* **Description** : L’utilisateur demande la capacité de la salle. 

* **Résultat**(s) attendu(s): Le logiciel doit lui demander l’identifiant de la salle dont il veut connaître la capacité maximale. 

1.1) Si l’identifiant de la salle existe, le logiciel affiche la capacité de la salle  

1.2) Si l’identifiant de la salle n’existe pas, il affiche un message d’erreur et invite l’utilisateur à entrer un nouvel identifiant. 

 

**SCN_2**: L’utilisateur cherche à savoir quand une salle est libre. 

 

**TEST1**: succès 

**Id** : SPEC_2 et SPEC_3 

**Titre** : Voir la disponibilité d’une certaine salle. 

**Description** : L’utilisateur veut savoir si une salle est libre. 

**Résultat**(s): Le logiciel propose une liste de salle disponible à l’utilisateur. L’utilisateur clique sur le bouton “Voir les créneaux”. Le système affiche les créneaux libres pour la salle sélectionnée. 

 

**TEST2**: succès 

**Identifiant** SPEC_2 et SPEC_3 

**Titre**: Voir la disponibilité d’une certaine salle. 

**Description**: L’utilisateur veut savoir quelle salle est libre pour un créneau donné. 

**Résultat**(s): Le logiciel propose un panneau de créneau. L’utilisateur clique sur le bouton “Voir les salles”. Le logiciel affiche les salles disponibles sur ce créneau. 

 

 

 

 

 

**SCN_3**: L’utilisateur essaie d’accéder à un fichier ICalendar. 

 

**TEST1**: succès 

* **Identifiant**: SPEC 5 

* **Titre**: Accès au fichier iCalendar 

* **Description** : L’utilisateur veut créer un fichier ICalendar qui prendra en compte son emploi du temps. 

* **Résultat**(s) attendu(s): L’utilisateur demande la création d’un fichier ICalendar. Le logiciel lui demande les dates de début et de fin du fichier ICalendar.  L’emploi du temps de l’utilisateur est déjà présent dans le logiciel. 

1.1) Si pour ces dates, des cours sont trouvés alors un fichier ICalendar est généré. 

1.2) Si pour ces dates, aucun cours n’est trouvé le logiciel affiche un message d’erreur. 

 

 

**SCN_4**: L’université veut vérifier la cohérence des emplois du temps des enseignants. 

 

**TEST1**: 

**Identifiant** : SPEC_6 

**Titre**: Vérification de la cohérence de l'emploi du temps. 

**Description**: L'université veut vérifier la cohérence des emplois du temps des professeurs et identifier les conflits s'il y en a. 

**Résultat**(s): L’administrateur demande la vérification de l’emploi du temps en transmettant une commande au système. 

 

**TEST2**: Importation d'emploi du temps cohérents de plusieurs enseignants. Succès 

**Identifiant**: SPEC_6 

**Titre**: Vérification de la cohérence de l'emploi du temps. 

**Description**: L'université veut vérifier la cohérence des emplois du temps des professeurs et identifier les conflits s'il y en a. 

**Résultat**(s): Aucune incohérence est trouvée donc le logiciel affiche qu’il n’y a pas d’incohérence. 

 

**TEST3**: Importation d’emploi du temps incohérents de plusieurs enseignants. 

**Identifiant**: SPEC_6 

**Titre**: Vérification de la cohérence de l'emploi du temps. 

**Description**: L'université veut vérifier la cohérence des emplois du temps des professeurs et identifier les conflits s'il y en a. 

**Résultat**(s): Le logiciel identifie des conflits et affiche un message d’erreur. 

 

**SCN_5**: succès spec 7.2 

succès spec 7.1 

 

    **Conclusion** 

Les tests de recette ont permis de valider le logiciel de gestion des emplois du temps d'une université. Le logiciel est prêt à être déployé et utilisé par les utilisateurs. 

 

    **Recommandations** 

Code bien structuré, mais des commentaires seraient utiles pour plus de clarté à certains endroits. De plus, il y a un problème de module sur nos machines. Nous allons essayer de trouver une solution avant de poursuivre nos tests plus. 

 

 