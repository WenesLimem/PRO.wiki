# Manuel d'utilisation
Une vidéo de démonstration est disponible 
[https://youtu.be/laarGdhPFMo](https://youtu.be/laarGdhPFMo)

## Vue Client
Les personnes non connecté peuvent uniquement voir le menu proposé par le restaurant.

![](https://github.com/WenesLimem/PRO/blob/main/img/Menu.png)

## Vue employé
### Gestion des stocks

La gestion des stocks se fait dans l'onglet "Stocks". Les stocks sont géré avec des catégories et des ingrédients. Il est possible de trier les ingrédients par catégorie en cliquant sur la ligne de la catégorie souhaitée. 

![](https://github.com/WenesLimem/PRO/blob/main/img/Stock.png)

Pour créer une nouvelle catégorie, le bouton "Nouvelle catégorie" est tout désigné.

![](https://github.com/WenesLimem/PRO/blob/main/img/Categorie.png)

L'ajout d'un ingrédient se fait avec le bouton "Ajouter" en haut à droite.

![](https://github.com/WenesLimem/PRO/blob/main/img/Ajout-Ingredient.png)

En cliquant sur la ligne d'un ingrédient, il est possible d'obtenir plus d'information sur celui ci. Il est possible d'éditer l'ingrédient avec le bouton "Editer".

![](https://github.com/WenesLimem/PRO/blob/main/img/Vue-Ingredient.png)

### Gestion des recettes

La gestion des recettes se fait dans l'onglet "Recettes". Comme pour les stocks, il y a des catégorie de recette. 

![](https://github.com/WenesLimem/PRO/blob/main/img/Liste-Recettes.png)

Pour ajouter une recette, il faut utiliser le bouton "Ajouter" en haut à droite. Cela ouvrira la popup ci-dessous. Il ne faut remplir que la catégorie et le nom de la recettes. L'ajout du reste des informations seront rajouté plus tard.

![](https://github.com/WenesLimem/PRO/blob/main/img/Add-Recette.png)

Pour ajouter le reste des informations à la recette, il faut cliqué sur la ligne de la recette concernée.

![](https://github.com/WenesLimem/PRO/blob/main/img/Vue-Recette-Before.png)

Une vue vide sera affichée. Pour ajouter les informations il suffit d'utiliser le bouton "Editer". 

![](https://github.com/WenesLimem/PRO/blob/main/img/Edit-Recette.png)

Une fois les informations remplies. La vue précédemment obtenue remplie d'information. 
En plus des informations remplie à la main, il y a : 
- Le coûts totaux des ingrédients nécessaire pour la recette
- Les informations des allergies calculé par rapport aux ingrédients
- Si la recette peut être faites en fonction des stocks
- Une liste des ingrédients avec leur stocks ainsi que le prix qu'il occupe dans la recette

![](https://github.com/WenesLimem/PRO/blob/main/img/Vue-Recette-After.png)

### Liste des courses

Pour ajouter un ingrédient dans la liste de course en cours, il faut aller dans la vue de l'ingrédient souhaité (voir gestion du stock).
Un bouton "Ajouter à la liste des courses" est disponible. 

![](https://github.com/WenesLimem/PRO/blob/main/img/Vue-Ingredient.png)

Pour voir les listes des courses, l'onglet "Liste des courses" est présent. Il y a les anciennes listes ainsi que la liste en cours. Pour modifier la quantité d'un ingrédient de la liste, il faut sélectionner sa ligne. Le bouton avec le logo "enregistrer" permet de terminé la liste en cours et d'en ouvrir une nouvelle.
 
![](https://github.com/WenesLimem/PRO/blob/main/img/Liste-Courses.png)

### Gestion des commandes

L'onglet "Commande" permet de voir toutes les commandes en cours de traitement. 
Il y a 3 files:
- Commandé: Pour les commandes pas encore commencé à la cuisine.
- En cours: Pour les commandes en cours de production à la cuisine.
- A payer: Pour les commandes prête à être donnée au client.

La flèche en haut à droit permet de faire passer d'un état à un autre. Le "voir" en orange permet d'avoir les informations de la commande.   

![](https://github.com/WenesLimem/PRO/blob/main/img/Vue-Commande.png)

Pour ajouter une nouvelle commande, le bouton en haut à droit est disponible.

![](https://github.com/WenesLimem/PRO/blob/main/img/Add-Commande.png)


## Vue Administrateur

L'administrateur n'as qu'un seul onglet en plus. La gestion utilisateurs

### Gestion des utilisateurs

Il peut voir tous les utilisateurs enregistré.

![](https://github.com/WenesLimem/PRO/blob/main/img/Gestion-Utilisateur.png)

Ajouter un utilisateur grâce au bouton "Ajouter un utilisateur".

![](https://github.com/WenesLimem/PRO/blob/main/img/Ajout-Utilisateur.png)

Modifier un utilisateur en cliquant sur la ligne de l'utilisateur nécessitant une modification.

![](https://github.com/WenesLimem/PRO/blob/main/img/Modifier-Utilisateur.png)
