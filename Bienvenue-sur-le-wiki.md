# Bienvenue sur le wiki

Ce projet a été réalisé pour le cours PRO donné par l'HEIG-VD en semestre de printemps 2021

## Introduction générale

En ces temps de covid, les restaurateurs proposant des plats à l’emporter ont moins de disponibilités et/ou d’employés pour fonctionner. Également beaucoup de choses sont encore faites à la main de manière brouillonne (gestion des commandes, des stocks etc.) ceci mène à des commandes perdues, des stocks manquants pour les commandes et des problèmes de facturation mal faite. Suite à l’expérience d’un membre de notre équipe nous avons vu un réel besoin dans la digitalisation du milieu de la restauration. Le but de ce projet serait donc de digitaliser les opérations journalières pour les restaurants. 


## Les auteurs membre du projet A-10 
Notre super équipe 👨‍💻

| Qui ?              | Role                      | Email                         |
| ------------------ | ------------------------- | ----------------------------- |
| Corentin Zeller    | Chef de projet            | corentin.zeller@heig-vd.ch    |
| Wènes Limem        | Remplaçant chef de projet | wenes.limem@heig-vd.ch        |
| Soulaymane Lamrani | Responsable domain métier | soulaymane.lamrani@heig-vd.ch |
| Matthieu Godi      | Responsable qualité       | matthieu.godi@heig-vd.ch      |



## Languages & Frameworks  👨‍🏭

 -ASP.NET CORE de © Microsoft avec le langage C# </br>
 -Blazor, pour la création de l’interface Web, qui est aussi en C# et basé sur le dot net core </br>
 -Html/css/js pour la partie utilisateur </br>

## Architecture 📝

La structure des classes de données (proposition):

![](./img/uml_data.png)

Afin de généraliser l'utilisation des données dans les pages l'idée serait de faire un service de type CRUD (Create, Read, Update, Delete) de facon générique sur nos données.

![](./img/uml_service_crud.png)

Ceci permet d'heriter du crudService pour chaque entité que l'on souhaite utiliser dans l'application. Si l'on veut modifier ces fonctions cela restera donc possible.
