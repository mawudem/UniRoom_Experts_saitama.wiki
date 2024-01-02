

## Introduction

Ce code est un programme JavaScript qui permet de gérer les salles de classe d'une université. Il comprend les fonctionnalités suivantes :

* Liste des salles de classe associées à un sujet
* Visualisation de la capacité d'accueil d'une salle de classe
* Vérification de l'accessibilité d'une salle à un moment donné
* Génération d'un fichier iCalender
* Affichage de l'occupation taux d'une salle de classe à un moment donné
* Affichage des salles de classe par ordre de capacité

## Fonctionnement

Le programme fonctionne en lisant un document CRU contenant des informations sur les salles de classe. Il utilise ensuite ces informations pour fournir les fonctionnalités décrites ci-dessus.

## Fonctions

Le programme principal comprend les fonctions suivantes :

* `lister_Salles()` : Liste les salles de classe associées à un sujet.
* `get_nb_car()` : Renvoie le nombre d'occurrences d'un caractère dans une chaîne de caractères.
* `timeStr_To_Num()` : Convertit une chaîne de caractères représentant une heure en un nombre.
* `get_Temps()` : Renvoie le temps en minutes d'une chaîne de caractères représentant une heure.
* `get_Occupation()` : Renvoie un tableau de salles de classe et de leur taux d'occupation à un moment donné.
* `menu_Principal()` : Affiche un menu principal et exécute la fonction correspondante en fonction du choix de l'utilisateur.

## Exemples

Voici quelques exemples de l'utilisation du programme :

```
// Lister les salles de classe associées au sujet "Mathématiques"
lister_Salles("Mathématiques");

// Visualiser la capacité d'accueil de la salle "S101"
R_A.getCapacite("S101");

// Vérifier l'accessibilité de la salle "S101" à 10h00 le lundi
R_A.is_disponible("S101", "L", "10:00");

// Générer un fichier iCalender
calendrier.debut_exportation();

// Afficher l'occupation taux de la salle "S101" à 10h00 le lundi
let objet = get_Occupation();
console.log(objet);

// Afficher les salles de classe par ordre de capacité
orderClass.trier(Tab_capacite, salles_Par_Ordre_De_Capacite);
```

## Conclusion

Ce code est un outil utile pour la gestion des salles de classe d'une université. Il est bien structuré et facile à utiliser.