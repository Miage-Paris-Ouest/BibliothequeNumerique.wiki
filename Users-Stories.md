# 1. US concernant l’ajout de livre 
US01 : Remplissage manuel des informations d’un livre dans l’application

En tant qu’utilisateur, je dois pouvoir rentrer manuellement un livre dans ma bibliothèque numérique. Les informations obligatoires sont :
- le type
- l’auteur
- le titre
Les informations optionnelles sont :
- la photo de couverture
- ISBN
- catégorie
- date de publication 
- langue

Cas critiques :

Dans le cas où il manque une information obligatoire, l’utilisateur doit être averti par message du champs manquant.
Dans le cas de la saisie manuelle, l’utilisateur doit être informé qu’il ne pourra pas retrouver son livre via le scan si l’ISBN n’est pas renseigné, malgré que ça soit un champs optionnel.

US02 : Ajoutée le livre par scan :

En tant qu’utilisateur, je dois pouvoir scanner le code barre d’un livre afin de l’ajouter dans ma bibliothèque numérique.

Cas critiques :

Dans le cas où l’application n’arrive pas à scanner l’ISBN, l’utilisateur doit être informé sur la saisie manuelle de l’ISBN pour charger automatiquement le livre dans la bibliothèque virtuelle.


# 2. US concernant la vérification de la présence d’un livre dans la bibliothèque personnelle

US03 : Vérifier si un livre est dans la bibliothèque personnelle par recherche manuelle

En tant qu’utilisateur, je dois pouvoir rechercher en mode manuel un livre se situant dans ma bibliothèque numérique afin de voir si je possède le livre ou pas.

Les champs de recherche possible sont :
- le titre
- l’ISBN
- l’auteur
- l’éditeur
- la date de publication 
- la catégorie
- le type de livre

Cas critiques :

Dans le cas où l’utilisateur fait sa recherche et que l’application retourne aucun résultat, l’application doit lui afficher un message pour lui dire qu’il n’y a pas de livres correspondant à sa recherche.
Dans le cas où l’utilisateur fait sa recherche et qu’il y a plusieurs résultats, l’application doit lui retourner le nombre de résultat avec la liste de toutes les oeuvres correspondant à sa recherche.
Dans le cas où il y a un problème de connexion avec la base de donnée locale informer l’utilisateur que sa liste de livre n’est pas disponible.

US04 : Vérifier si un livre est dans la bibliothèque personnelle par scan

En tant qu’utilisateur, je dois pouvoir scanner le code barre d’un livre pour le chercher dans ma bibliothèque virtuelle afin de voir si je le possède déjà.

Cas critiques :

Dans le cas où l’utilisateur fait sa recherche et que l’application retourne aucun résultat, l’application doit lui afficher un message pour lui dire qu’il n’y a pas de livres correspondant à sa recherche.
Dans le cas où l’utilisateur fait sa recherche et qu’il y a plusieurs résultats, l’application doit lui retourner le nombre de résultat avec la liste de toutes les oeuvres correspondant à sa recherche.
Dans le cas où il y a un problème de connexion avec la base de donnée locale informer l’utilisateur que sa liste de livre n’est pas disponible. 
Dans le cas où le scan ne fonctionne pas l’utilisateur doit être informé de l’erreur.

