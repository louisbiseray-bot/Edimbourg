### Informations Générales
  
**Auteur :** BISERAY Louis
**Date :** 07/12/2026
**Sujet :** Création d'objets et de ressources sur l'AD

___

## 1.Objectif

Cette documentation décrit la création d'objets et de ressources au sein d'un Active Directory (AD) pour permettre la gestion centralisée des utilisateurs, groupes et ressources réseau.

Le but est de :

- Ajouter des utilisateurs et des groupes à l'AD ;
- Configurer les permissions et les accès aux ressources ;
- Assurer une gestion efficace et sécurisée des comptes et des ressources.

## 2. Prérequis

| Élément               | Valeur                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------ |
| Système               | Windows Server Core 2025 (ou version équivalente)                                               |
| Accès                 | Compte administrateur de l'AD                                                            |
| Réseau                | Connectivité réseau vers le contrôleur de domaine                                         |
| Logiciel              | Outils d'administration Active Directory (ADUC, PowerShell)                               |

### Paramètres utilisés dans cette documentation

|Paramètre|Valeur d'exemple|
|---|---|
|Nom du domaine|`edimbourg.cub.sioplc.fr`|
|Contrôleur de domaine|`srv-ad-00.edimbourg.cub.sioplc.fr`|

## 3. Organisation des ressources dans l'AD

Nous allons tout d'abord créer des UO (Unités Organisationnelles) :

- Direction 
- Informatique
- Salles

```powershell
New-ADOrganizationalUnit -Name "Direction"
```

Nous ne précision pas de paramètre supllémentaire car nous souhaitons que l'UO soir crée à la racine de notre domaine.

Dans nos UO Informatique et Salles, nous allons créer des groupes repectivement Infrasys et S01.

```powershell
New-ADOrganizationalUnit -Name "Infrasys" -Path "OU=Informatique,DC=edimbourg,DC=cub,DC=sioplc,DC=fr"
``` 

>[!note]
>L'intéret de créer des UO est de pouvoir gérer les permissions et les ressources de manière hiérarchique et organisée. Cela permet également de déléguer des responsabilités à différents administrateurs ou groupes d'utilisateurs.

## 4. Création de compte et de groupes

Pour la suite nous allons créer des groupes de sécurité sur notre Active Directory :

```powershell
New-ADGroup -Name "G_Direction" -GroupScope Global -GroupCategory Security -Path "OU=Direction,OU=edimbourg,DC=cub,DC=sioplc,DC=fr"
```

Faire la même chose pour G_Informatique et G_Infrasys.

Maitenant ajoutons des utilisteurs dans les groupes et UO créer précedement :

```powershell
New-ADUser -Name "Louis BISERAY" -GivenName "Louis" -Surname "BISERAY" -SamAccountName "lbiseray" -displayName "Louis BISERAY" -accountPassword (ConvertTo-SecureString "MotDePasse123!" -AsPlainText -Force) -Enabled $true -Path "OU=Infrasys,OU=Informatique,DC=edimbourg,DC=cub,DC=sioplc,DC=fr"
```

2 utilisateurs pour la Direction et deux utilisateurs pour l'UO Infrasys qu'il faut maintenant affecter au groupe correspondant a leur service mais il faut également inclure le groupe Infrasys dans Informatique comme les UO.

```powershell
add-adgroupmember -identity "G_Direction" -members "lbiseray"
add-adgroupmember -identity "G_Infrasys" -members "lmedo"
```

```powershell
add-adgroupmember -identity "G_Informatique" -members "G_Infrasys"
```

Pour vérifier que les utilisateurs ont bien été ajouté aux groupes, nous pouvons utiliser la commande suivante :

```powershell
Get-ADGroupMember -Identity "G_Direction"
Get-ADGroupMember -Identity "G_Infrasys"
```

Une fois toutes les étapes respecter et les utilisateurs créer dans les bons groupes alors notre AD est prét.