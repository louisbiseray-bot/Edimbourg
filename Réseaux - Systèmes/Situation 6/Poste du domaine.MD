### Information Générales

**Auteur :** BISERAY Louis
**Date :** 07/12/2026
**Sujet :** Liaison d'un poste du domaine sur un serveur Active Directory

## 1. Objectif

Le but de cette documentation est de décrire la procédure pour lier un poste client à un serveur Active Directory (AD) afin de permettre au utilisateur de se connecter avec son compte AD et d'accéder aux ressources du domaine.

## 2. Résolution du domaine

Sur un poste client, nous allons vérifier la résolution du domaine en utilisant la commande `ping` pour s'assurer que le poste peut atteindre le serveur AD.

```bash
ping 192.168.5.1
nslookup edimbourg.cub.sioplc.fr
```

Une fois que les tests de résolution sont concluants, nous pouvons procéder à la connexion du poste client au domaine Active Directory en utilisant un compte utilisateur.

```
Identifiant : lfranchi
Mot de passe : ********
```

>[!tip]
> Pour garantir la sécurité, il est recommandé d'utiliser un compte utilisateur avec des privilèges limités pour la connexion au domaine.

Pour verifier que le poste client est bien lié au domaine, nous pouvons utiliser la commande `whoami` pour afficher le nom de l'utilisateur connecté et le domaine associé.

```bash
whoami
Résultiat attendu : edimbourg\lfranchi
```

Maintenant nous allons déplacer le poste dans le groupe S01 créer dans les documentation précedentes pour que l'ordinateu hérite des permissions et des ressources associées à ce groupe.

Nous aurons besoin d'accés graphique a l'active directory pour pouvoir déplacer le poste dans le groupe S01. Pour cela nous allons utiliser RSAT (Remote Server Administration Tools) pour pouvoir administrer l'Active Directory depuis le poste client.

```powershell
Get-WindowsCapability -Name "RSAT*" -Online | Add-WindowsCapability -Online
```

Et ouvrir dans le menu démarrer `utilisateur et ordinateurs Active Directory` pour pouvoir déplacer le poste dans le groupe S01.

Une fois le poste déplacé dans le groupe S01, ce dernier héritera des permissions et des ressources associées à ce groupe, permettant ainsi une gestion centralisée et sécurisée des accès aux ressources du domaine.