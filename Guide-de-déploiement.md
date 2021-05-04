# Guide de déploiement

## Publier L'application

1. Sélectionnez générer > publier {application} dans la barre de navigation.
2. Sélectionnez l’onglet Cible de publication. Pour publier localement, sélectionnez Dossier.
3. Acceptez l’emplacement par défaut dans le champ Choisir un dossier ou spécifiez un autre emplacement. Sélectionner le bouton Publish.

### Emplacement de publication

* Blazor WebAssembly
  * Autonome : l’application est publiée dans le /bin/Release/{TARGET FRAMEWORK}/publish/wwwroot dossier. Pour déployer l’application en tant que site statique, copiez le contenu du wwwroot dossier sur l’hôte de site statique.
  * Hébergé : l’application cliente Blazor WebAssembly est publiée dans le /bin/Release/{TARGET FRAMEWORK}/publish/wwwroot dossier de l’application serveur, ainsi que les autres ressources Web statiques de l’application serveur. Déployez le contenu du publish dossier sur l’hôte.
* Blazor Server: L’application est publiée dans le /bin/Release/{TARGET FRAMEWORK}/publish dossier. Déployez le contenu du publish dossier sur l’hôte.

## liens utiles

[Déploiement sur Azure](https://github.com/WenesLimem/PRO/wiki/D%C3%A9ploiement-sur-Azure)

## Source

* https://docs.microsoft.com/fr-fr/aspnet/core/blazor/host-and-deploy/?view=aspnetcore-5.0&tabs=visual-studio

* https://docs.microsoft.com/fr-fr/aspnet/core/blazor/host-and-deploy/server?view=aspnetcore-5.0
