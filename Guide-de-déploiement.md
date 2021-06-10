# Guide de déploiement

## Publier L'application

Dans Visual Studion (en partant du principe que c'est votre IDE*)

1. Sélectionnez générer > publier {application} dans la barre de navigation.

![](https://github.com/WenesLimem/PRO/blob/main/img/generate-application.png)

2. Sélectionnez l’onglet Cible de publication. Pour publier localement, sélectionnez Dossier.

![](https://github.com/WenesLimem/PRO/blob/main/img/local-publication.png)

3. Acceptez l’emplacement par défaut dans le champ Choisir un dossier ou spécifiez un autre emplacement. Sélectionner le bouton Publish.

![](https://github.com/WenesLimem/PRO/blob/main/img/default-location.png)
![](https://github.com/WenesLimem/PRO/blob/main/img/ready-to-publish.png)
![](https://github.com/WenesLimem/PRO/blob/main/img/publication-done.png)

### Emplacement de publication

* Blazor WebAssembly
  * Autonome : l’application est publiée dans le dossier /bin/Release/{TARGET FRAMEWORK}/publish/wwwroot. Pour déployer l’application en tant que site statique, copiez le contenu du dossier wwwroot sur l’hôte de site statique.
  * Hébergé : l’application cliente Blazor WebAssembly est publiée dans le /bin/Release/{TARGET FRAMEWORK}/publish/wwwroot dossier de l’application serveur, ainsi que les autres ressources Web statiques de l’application serveur. Déployez le contenu du publish dossier sur l’hôte.

![](https://github.com/WenesLimem/PRO/blob/main/img/static-site.png)

* Blazor Server: L’application est publiée dans le dossier /bin/Release/{TARGET FRAMEWORK}/publish. Déployez le contenu du dossier publish sur l’hôte.

![](https://github.com/WenesLimem/PRO/blob/main/img/application-location.png)

\* fortement recommendé

## liens utiles

[Déploiement sur Azure](https://github.com/WenesLimem/PRO/wiki/D%C3%A9ploiement-sur-Azure)

## Source

* https://docs.microsoft.com/fr-fr/aspnet/core/blazor/host-and-deploy/?view=aspnetcore-5.0&tabs=visual-studio

* https://docs.microsoft.com/fr-fr/aspnet/core/blazor/host-and-deploy/server?view=aspnetcore-5.0
