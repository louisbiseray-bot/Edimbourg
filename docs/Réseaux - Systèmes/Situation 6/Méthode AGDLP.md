### Informations Générales

**Auteur :** BISERAY Louis
**Date :** 07/12/2026
**Sujet :** Mise en place de la méthode AGDLP sur un serveur Active Directory

___
## 1. Objectif

Cette documentation décrit la mise en place de la méthode AGDLP sur un serveur Active Directory pour palier aux failles du protocole

Le but est de :

- Mettre en place la méthode AGDLP sur un serveur Active Directory ;
- Configurer les permissions et les accès aux ressources ;
- Assurer une gestion efficace et sécurisée des comptes et des ressources.

Cette documentation est la suite de la documentation "Création de ressources dans l'AD" et décrit la mise en place de la méthode AGDLP sur un serveur Active Directory.

## 2. Méthode AGDLP

La méthode AGDLP (Account, Global, Domain Local, Permission) est une approche de gestion des permissions et des accès aux ressources dans un environnement Active Directory. Elle repose sur la création de groupes de sécurité hiérarchiques pour gérer les droits d'accès aux ressources.

Nous allons créer des groupes de sécurité de domaine local pour gérer les permissions sur les ressources, des groupes de sécurité globaux pour regrouper les utilisateurs et des comptes d'utilisateurs pour représenter les individus.

```powershell
new-adgroup -name "DL_Informatique_ro" -GroupScope DomainLocal -GroupCategory Security -Path "OU=Salles,DC=edimbourg,DC=cub,DC=sioplc,DC=fr"
```

Nous allons ajouter le groupe `G_Informatique` au groupe `DL_Informatique_ro` pour que les utilisateurs du groupe `G_Informatique` puissent avoir les permissions de visualtisatons sur les ressources de l'UO.

```powershell
Add-ADGroupMember -Identity "DL_Informatique_ro" -Members "G_Informatique"
```

Et nous ajoutons l'utilisateurs `Luc Franchi` au groupe `DL_Informatique_rw` pour que l'utilisateur puisse avoir les permissions de lecture et d'écriture sur les ressources de l'UO.

```powershell
Add-ADGroupMember -Identity "DL_Informatique_rw" -Members "lfranchi"
```
___

Pour illustrer le chemin de la méthode AGDLP :

Account (Utilisateur) -> Global Group (Groupe Global) -> Domain Local Group (Groupe de Domaine Local) -> Permission (Permission sur la ressource)

Un utilisateur est ajouté à un groupe global, ce groupe global est ajouté à un groupe de domaine local, et ce groupe de domaine local est associé à des permissions sur une ressource.

Cette méthode permet de gérer les permissions de manière centralisée et hiérarchique, facilitant ainsi l'administration des droits d'accès aux ressources dans un environnement Active Directory pour ainsi alléger la gestion des permissions et des accès aux ressources.

