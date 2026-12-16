## Informations Générales

**Auteur :** BISERAY Louis
**Date :** 16/12/2026
**Sujet :** Préparation et déploiement de GPO sur un domaine Active Directory

___

## 1. Objectif

Cette documentation décrit la préparation et le déploiement de **Group Policy Objects (GPO)** sur un domaine Active Directory (AD) pour permettre la gestion centralisée des configurations et des politiques de sécurité sur les postes clients et serveurs.

## 2. Prérequis

| Élément               | Valeur                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------ |
| Système               | Windows Server Core 2025 (ou version équivalente)                                          |
| Accès                 | Compte administrateur de l'AD                                                              |
| Réseau                | Connectivité réseau vers le contrôleur de domaine                                         |
| Logiciel              | Outils d'administration Active Directory (ADUC, PowerShell, GPMC)                          |

Nous allons utiliser le WAC (Windows Admin Center) pour administrer les GPO et les appliquer aux Unités Organisationnelles (UO) créées précédemment.

## 3. Préparer les GPO

Il faut d'abord vérifier la présence de la console de gestion des stratégies de groupe (GPMC) sur le serveur d'administration. Si elle n'est pas installée, il faudra l'ajouter via les fonctionnalités Windows.

```powershell
Install-WindowsFeature GPMC
```

Il faut bien séparer la configuration ordinateur et la configuration utilisateur dans les GPO pour éviter les conflits et faciliter la gestion des politiques.
La configuration ordinateur s'applique aux machines, tandis que la configuration utilisateur s'applique aux comptes utilisateurs.
La différence est importante car certaines politiques peuvent être appliquées uniquement aux ordinateurs ou aux utilisateurs, et il est essentiel de comprendre cette distinction pour une gestion efficace des GPO.

Il est recommandé de vérifier si les héritages de GPO sont activés sur les UO pour s'assurer que les politiques sont correctement appliquées aux objets enfants, mais également vérifier si certaines GPO sont bloquées ou filtrées pour éviter des conflits ou des comportements inattendus.

## 4. Personnaliser et sécuriser les sessions 

Pour commencer nous allons mettre en place une GPO pour ajouter un fond écran personnalisé sur les postes clients et serveurs du domaine. Cela permet de renforcer l'identité visuelle de l'entreprise et d'améliorer la sécurité en affichant des informations importantes sur les sessions.

### 4.1. Déployer un fond d'écran depuis un partage réseau

Le fond d'écran doit être placé sur un partage accessible en lecture par les postes clients. Le déploiement par GPO ne déplace pas automatiquement le fichier : les droits du partage et les droits NTFS doivent donc être prévus avant la création de la GPO.

1. Copier le fichier dans un dossier partagé, par exemple `F:\Ressources\Wallpapers`.
2. Créer le partage réseau, par exemple `Wallpapers$`, afin qu'il soit masqué dans la liste des partages.
3. Donner au groupe des utilisateurs concernés le droit `Lecture` sur le partage et le droit NTFS `Lecture et exécution`, `Lister le contenu du dossier` et `Lecture` sur le dossier.
4. Vérifier que le chemin réseau est joignable depuis un poste client, par exemple `\\SERVEURADO\Wallpapers$\fond-edimbourg.jpg`.

Le chemin utilisé doit être un chemin UNC. Il ne doit pas contenir de chemin local tel que `C:\Wallpapers\fond-edimbourg.jpg`, qui n'existe pas forcément sur les postes clients.

Dans la console **Gestion des stratégies de groupe** :

1. Créer une GPO nommée `GPO - Fond d'écran CUB`.
2. Clic droit sur la GPO, puis sélectionner **Modifier**.
3. Ouvrir **Configuration utilisateur > Stratégies > Modèles d'administration > Bureau > Papier peint**.
4. Activer la stratégie **Fond d'écran du Bureau**.
5. Renseigner le chemin UNC du fichier dans **Nom du fond d'écran**.
6. Choisir le style d'affichage adapté à la résolution des écrans, par exemple `Remplissage`.
7. Sélectionner l'UO contenant les comptes ou les postes devant recevoir ce fond d'écran, puis effectuer un clic droit et choisir **Lier un objet de stratégie existant**.

>[!note]
>Cette stratégie est appliquée au niveau utilisateur. Elle doit être liée à une UO contenant les utilisateurs pour fonctionner lorsqu'un utilisateur se connecte à un poste du domaine.

Les formats `.jpg`, `.jpeg` et `.png` sont généralement compatibles avec les versions récentes de Windows. Le fichier peut être placé sur un serveur membre du domaine, mais les droits de lecture doivent toujours être vérifiés.

Après application de la GPO, ouvrir une invite de commandes sur un poste client et saisir :

```powershell
gpupdate /force
gpresult /r
```

Ouvrir ensuite le rapport `rapport-gpo.htm` et vérifier que `GPO - Fond d'écran CUB` apparaît dans les stratégies appliquées.

Par la suite, nous allons cacher les icônes du Bureau pour les utilisateurs de l'UO `Clients`, tout en conservant leur fonctionnalité pour les administrateurs.

### 4.2. Cacher les icônes du Bureau uniquement pour l'UO Clients

La GPO sera liée à l'UO `Clients` afin qu'elle ne s'applique qu'aux utilisateurs de cette zone de l'annuaire.

1. Dans la console **Gestion des stratégies de groupe**, créer une GPO nommée `GPO - Bureau restreint`.
2. Lier cette GPO à l'UO `Clients`.
3. Modifier la GPO puis ouvrir **Configuration utilisateur > Stratégies > Modèles d'administration > Bureau**.
4. Activer la stratégie **Masquer et désactiver tous les éléments du Bureau**.
5. Laisser les autres UO et les utilisateurs administrateurs hors de cette liaison.

Pour empêcher une exception administrative appartenant aussi au périmètre concerné de recevoir la GPO :

1. Ouvrir les propriétés de la GPO puis l'onglet **Délégation**.
2. Cliquer sur **Paramètres avancés**.
3. Ajouter le groupe `G_Administrateurs` dans les groupes disposant de droits sur la GPO.
4. Cocher `Refuser` uniquement pour l'autorisation **Appliquer la stratégie de groupe**.
5. Conserver le droit `Lecture` pour que le groupe puisse consulter la GPO sans l'appliquer.

Une autre méthode consiste à utiliser un filtre de sécurité :

- Ajouter au filtrage de la GPO le groupe `G_Clients`.
- Conserver la lecture pour le groupe `Authenticated Users`.
- Vérifier que les utilisateurs administrateurs appartiennent à `G_Administrateurs` et ne sont pas concernés par la liaison ou disposent du refus d'application.

>[!warning]
>Ne pas supprimer `Authenticated Users` avec son droit de lecture lors du filtrage de sécurité si le groupe a besoin d'accéder aux paramètres de stratégie. Sur les versions récentes de Windows, la GPO peut alors ne plus être appliquée.

### 4.3. Restreindre le Panneau de configuration pour les utilisateurs du service Clients

Cette restriction sera appliquée uniquement aux comptes concernés par l'UO `Clients`. Les utilisateurs des autres UO ne recevront pas cette GPO.

1. Créer une GPO nommée `GPO - Restriction Panneau de configuration`.
2. Lier cette GPO à l'UO `Clients`.
3. Modifier la GPO puis ouvrir **Configuration utilisateur > Stratégies > Modèles d'administration > Panneau de configuration**.
4. Activer la stratégie **Interdire l'accès au Panneau de configuration et aux paramètres du PC**.

Cette stratégie masque les principales fonctionnalités du Panneau de configuration et de l'application Paramètres de Windows. Elle empêche également l'ouverture des pages de paramètres auxquelles un utilisateur tente d'accéder directement.

Avant la mise en production, ne pas donner de droits administrateur au compte utilisé pour le test. Après la connexion du compte utilisateur de l'UO `Clients`, vérifier les comportements suivants :

- le Panneau de configuration ne doit plus être accessible ;
- l'application Paramètres ne doit plus être accessible ;
- une tentative d'ouverture directe d'une page protégée doit être refusée ;
- un compte situé dans une autre UO doit conserver son accès ;
- un administrateur autorisé peut utiliser une console d'administration distante ou une console locale prévue pour l'administration.

Après application des GPO, vérifier leur état sur le poste client :

```powershell
gpupdate /force
gpresult /r
```

Le résultat doit montrer les trois GPO concernées uniquement pour les comptes auxquels elles sont destinées.

## 5. Deployer des applications et les ressources

Pour que tous les postes soient conformes à la charte d'utilisation et de sécurité, les applications et les correctifs peuvent être déployés de manière centralisée avec une GPO.

### 5.1. Déployer Firefox sur tous les postes

L'installation de Firefox est effectuée sur les ordinateurs du domaine, indépendamment de l'utilisateur connecté. Firefox doit être distribué sous forme de paquet MSI, depuis un emplacement disponible en lecture pour les postes clients.

1. Télécharger la version MSI 64 bits de Mozilla Firefox depuis le site officiel de Mozilla.
2. Copier le fichier MSI dans un dossier accessible depuis tous les postes, par exemple `F:\Deploy\Firefox`.
3. Créer un partage réseau masqué, par exemple `\\SERVEURADO\Deploy$\Firefox`.
4. Donner au groupe des ordinateurs concernés les droits `Lecture` sur le partage et les droits NTFS `Lecture et exécution`, `Lister le contenu du dossier` et `Lecture`.
5. Vérifier depuis un poste client que le fichier MSI est accessible :

```powershell
Test-Path "\\SERVEURADO\Deploy$\Firefox\Firefox.msi"
```

Dans la console **Gestion des stratégies de groupe** :

1. Créer une GPO nommée `GPO - Déploiement Firefox`.
2. Modifier la GPO.
3. Ouvrir **Configuration ordinateur > Stratégies > Paramètres logiciels > Installation de logiciels**.
4. Cliquer avec le bouton droit, puis sélectionner **Nouveau > Package**.
5. Indiquer le chemin UNC du fichier MSI, par exemple `\\SERVEURADO\Deploy$\Firefox\Firefox.msi`.
6. Sélectionner le déploiement **Assigné**.

>[!warning]
>Ne pas saisir un chemin local comme `F:\Deploy\Firefox\Firefox.msi` ou `C:\Temp\Firefox.msi`. Les ordinateurs clients doivent utiliser un chemin UNC accessible depuis le domaine.

Après avoir lié la GPO à une UO contenant les postes concernés, redémarrer un poste client afin que l'installation assignée soit appliquée au démarrage :

```powershell
gpupdate /force
shutdown /r /t 10
```

À l'ouverture de session suivante, contrôler l'installation avec :

```powershell
Get-Package -Name "Mozilla Firefox*" | Select-Object Name,Version
```

Le rapport d'application des GPO doit également être vérifié :

```powershell
gpresult /r
```

Si Firefox est déjà installé par MSI mais à une version plus ancienne, les nouvelles versions du paquet MSI peuvent être déployées à partir d'une mise à jour attribuée au même paquet logiciel. Pour les mises à jour automatiques quotidiennes, Firefox peut également être configuré pour mettre à jour son installation lui-même.

### 5.2. Ajouter le lecteur réseau X: pour G_Infrasys

Le lecteur réseau `X:` sera créé pour les membres du groupe de sécurité `G_Infrasys` avec la cible `\\SERVEURADO\Infrasys_Ressources$`.

Avant de créer la GPO, préparer le partage sur le serveur de fichiers :

1. Créer le dossier des ressources de l'équipe Infrasys.
2. Publier ce dossier sous le nom de partage `Infrasys_Ressources$`.
3. Donner au groupe `G_Infrasys` les permissions nécessaires sur le partage.
4. Appliquer les mêmes permissions au niveau NTFS.
5. Vérifier l'accès avec un compte membre de `G_Infrasys` :

```powershell
Test-Path "\\SERVEURADO\Infrasys_Ressources$"
```

Dans la console **Gestion des stratégies de groupe** :

1. Créer une GPO nommée `GPO - Lecteur X Infrasys`.
2. Modifier la GPO.
3. Ouvrir **Configuration utilisateur > Préférences > Paramètres Windows > Mappages de lecteurs**.
4. Cliquer avec le bouton droit, puis sélectionner **Nouveau > Lecteur mappé**.
5. Configurer le lecteur avec les valeurs suivantes :

| Paramètre | Valeur |
| --------- | ------ |
| Emplacement | `\\SERVEURADO\Infrasys_Ressources$` |
| Lettre | `X:` |
| Action | Mettre à jour |

Dans l'onglet **Commun**, activer **Ciblage au niveau élément**, puis choisir **Nouveau élément > Groupe de sécurité**. Sélectionner le groupe `G_Infrasys`.

>[!note]
>Le ciblage au niveau élément permet de limiter le montage du lecteur aux membres du groupe `G_Infrasys`. Il ne remplace pas les permissions du partage et les droits NTFS.

Lier ensuite la GPO à une UO contenant les utilisateurs concernés, par exemple l'UO `Infrasys`. Sur un poste client, ouvrir une nouvelle session ou exécuter :

```powershell
gpupdate /force
Get-PSDrive X
```

La vérification peut aussi être effectuée dans l'Explorateur de fichiers : le lecteur `X:` doit être associé à `\\SERVEURADO\Infrasys_Ressources$`.

## 6. Vérification et Finalisation

Pour faciliter l'administration et l'identification des postes, une GPO peut afficher sur le Bureau les informations suivantes : nom de l'ordinateur, utilisateur connecté et adresse IP.

Cette opération peut être réalisée avec l'outil **BGInfo** de Sysinternals. BGInfo génère automatiquement une image contenant les informations du poste, puis l'utilise comme fond d'écran à l'ouverture de session ou lors du démarrage.

### 6.1. Préparer BGInfo

1. Télécharger BGInfo depuis le site officiel de Microsoft/Sysinternals.
2. Extraire l'outil dans un dossier partagé accessible en lecture aux postes, par exemple `F:\Deploy\BGInfo`.
3. Créer le partage masqué `\\SERVEURADO\Deploy$\BGInfo`.
4. Copier les fichiers `Bginfo64.exe` et un fichier de configuration `.bgi` dans ce dossier.
5. Donner aux ordinateurs du domaine les droits de lecture sur le partage et sur les fichiers.

Créer ou modifier un fichier de configuration BGInfo :

1. Ouvrir `Bginfo64.exe` sur un poste de test.
2. Sélectionner les champs suivants :
   - `Host Name` pour afficher le nom du poste ;
   - `User Name` pour afficher l'utilisateur connecté ;
   - `IP Address` pour afficher les adresses IP ;
   - `OS` pour afficher le système d'exploitation, si cette information est utile.
3. Positionner les champs dans la zone visible du Bureau.
4. Sélectionner le bouton **Enregistrer** et enregistrer le fichier sous `Edimbourg.bgi`.

Le fichier de configuration doit être placé dans le même dossier partagé que l'exécutable.

### 6.2. Déployer BGInfo avec une GPO

Dans la console **Gestion des stratégies de groupe** :

1. Créer une GPO nommée `GPO - Informations Bureau`.
2. Modifier la GPO.
3. Ouvrir **Configuration ordinateur > Préférences > Paramètres Windows > Tâches planifiées**.
4. Créer une nouvelle tâche immédiate configurée pour s'exécuter au démarrage.
5. Configurer la tâche avec les informations suivantes :

| Paramètre | Valeur |
| --------- | ------ |
| Compte d'exécution | `SYSTEM` |
| Action | Démarrer un programme |
| Programme | `\\SERVEURADO\Deploy$\BGInfo\Bginfo64.exe` |
| Arguments | `\\SERVEURADO\Deploy$\BGInfo\Edimbourg.bgi /NOLICPROMPT /TIMER:0 /SILENT` |

>[!warning]
>La syntaxe exacte et les options disponibles peuvent dépendre de la version téléchargée de BGInfo. La GPO doit être testée avec la version utilisée dans le partage.

Pour actualiser les informations après la connexion d'un nouvel utilisateur, la tâche peut également être ajoutée dans :

**Configuration utilisateur > Préférences > Paramètres du Panneau de configuration > Tâches planifiées**

Dans ce cas, BGInfo s'exécute sous l'identité de l'utilisateur connecté. Les droits nécessaires pour lire les fichiers du partage doivent donc être accordés au groupe des utilisateurs concernés.

Lier ensuite la GPO à une UO contenant les postes du domaine. Le poste peut être redémarré ou la GPO peut être appliquée manuellement :

```powershell
gpupdate /force
shutdown /r /t 10
```

Après redémarrage, ouvrir une invite de commandes sur le poste et vérifier le nom de l'ordinateur, l'utilisateur et les adresses réseau :

```powershell
hostname
$env:USERNAME
Get-NetIPAddress -AddressFamily IPv4
```

### 6.3. Limites de la solution

- Les informations affichées peuvent être obsolètes si l'adresse IP change avant la prochaine exécution de BGInfo.
- Plusieurs cartes réseau peuvent entraîner l'affichage de plusieurs adresses IP. Il faut sélectionner ou filtrer l'interface utilisée dans la configuration.
- Si un VPN ou une interface virtuelle est actif, BGInfo peut afficher une adresse moins représentative que l'adresse utilisée sur le réseau local.
- BGInfo affiche uniquement une image de fond. Il ne met pas à jour dynamiquement les informations sans nouvelle exécution.
- Un utilisateur peut remplacer temporairement le fond d'écran défini par BGInfo, selon les autres stratégies et les droits locaux.
- L'utilisateur peut écrire sur le Bureau mais ne doit pas avoir accès au dossier contenant l'exécutable ou les fichiers de configuration.
- Les GPO qui bloquent l'accès au Panneau de configuration ou masquent les éléments du Bureau ne doivent pas empêcher les utilisateurs d'afficher le fond d'écran créé par BGInfo.
