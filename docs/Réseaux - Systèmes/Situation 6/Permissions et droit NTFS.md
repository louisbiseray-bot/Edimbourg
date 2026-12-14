## Informations Générales 

**Auteurs :** BISERAY Louis
**Date :** 14/12/2026
**Sujet :** Gestion des permissions, héritage et des droits SMB / NFTS

___

## 1. Introduction

Cette documentation a pour but d'expliquer comment mettre en place des droits exclusifs pour les utilisateurs d'un domaine gérer par un AD. Nous aborderons les termes d'héritage de Partage SMB et de droits NTFS qui sont deux couches distinct pour la gestion des autorisations utilisateurs.

La règle fondamentale d'administration à retenir : lorsqu'une ressource est atteinte via le réseau (SMB), Windows applique l'intersection la plus restrictive entre les droits de partage et les droits NTFS. En local (session interactive, RDP ou service local), seules les permissions NTFS s'appliquent.

## 2. Distinction fondamentale : Droits de partage vs Droits NTFS

| Critère | Permissions de partage (SMB) | Permissions NTFS (Système de fichiers) |
| --- | --- | --- |
| **Périmètre d'application** | Accès réseau uniquement (`\\Serveur\Partage`) | Accès local **et** accès réseau |
| **Granularité** | Faible : **Lecture (Read)**, **Modification (Change)**, **Contrôle total (Full Control)** | Élevée : 6 niveaux standards + permissions avancées (spéciales) |
| **Cible possible** | Dossiers partagés uniquement | Dossiers **et** fichiers individuels |
| **Persistance lors d'un déplacement** | Liée au partage défini sur le chemin source | Conservée si déplacement **sur le même volume** ; héritée de la destination si déplacement **vers un autre volume** |
| **Interaction avec ABE** *(Access-Based Enumeration)* | Non (ABE s'appuie sur NTFS) | Oui : masque les dossiers/fichiers sans droit de lecture/liste |

### Règle de calcul de l'accès effectif (Effective Access)

1. **Évaluation des droits NTFS** sur l'objet cible (cumul des **Autoriser / Allow** via l'utilisateur et tous ses groupes d'appartenance dans son jeton, moins les **Refuser / Deny** explicites ou hérités qui prévalent sur *Autoriser*).
2. **Évaluation des droits de partage** sur le point de montage SMB (cumul des *Autoriser* moins les *Refuser*).
3. **Application de la borne la plus restrictive** entre l'étape 1 et l'étape 2 lors d'un accès distant.

> **Pratique d'exploitation standard :** Configurer le partage SMB avec `Utilisateurs authentifiés` (ou `Tout le monde` selon la politique de sécurité interne) en **Contrôle total** ou **Modification**, et piloter l'intégralité du contrôle d'accès fin via les **ACL NTFS**. Cela évite les blocages silencieux où une ACL NTFS valide est masquée par une restriction de partage.

---

## 3. Droits utilisateurs, groupes et jeton d'accès

Les droits ne doivent pas être attribués nominativement aux comptes utilisateurs en production, mais via des **groupes de sécurité Active Directory** (modèle **AGDLP** : *Account -> Global -> Domain Local -> Permission* ou **AGUDLP** selon la topologie).

### Niveaux NTFS standards et cas d'usage d'administration

* **Lecture (`Read`) :** Consulter le contenu d'un fichier et ses attributs/permissions.
* **Listage du contenu du dossier (`List Folder Contents`) :** Lister les éléments d'un dossier (équivalent de *Lire et exécuter* appliqué aux dossiers uniquement, sans propagation aux fichiers).
* **Lecture et exécution (`Read & Execute`) :** Lire les fichiers, traverser l'arborescence et exécuter des binaires/scripts. Recommandé pour les dossiers en lecture seule ou applicatifs.
* **Écriture (`Write`) :** Créer des fichiers/sous-dossiers et modifier les attributs ; ne permet pas de supprimer des éléments existants.
* **Modification (`Modify`) :** Regroupe *Lecture et exécution* + *Écriture* + suppression de fichiers/sous-dossiers. **Standard recommandé pour les utilisateurs contributifs.**
* **Contrôle total (`Full Control`) :** Regroupe *Modification* + **Modifier les autorisations (`Change Permissions`)** + **S'approprier (`Take Ownership`)**. À réserver aux administrateurs et comptes d'exploitation dédiés afin d'éviter qu'un utilisateur ne verrouille ou ne réécrive les ACL d'un dossier.

### Point d'attention sur `Take Ownership` et `Change Permissions`

Un utilisateur disposant du droit *S'approprier* peut devenir propriétaire d'un objet et s'accorder ensuite *Contrôle total*, contournant une restriction précédente s'il n'est pas encadré. Par ailleurs, la modification des appartenances de groupes Active Directory ne prend effet dans le jeton Kerberos/NTLM d'une session active qu'après une nouvelle ouverture de session (ou renouvellement du ticket/connexion).

---

## 4. Fonctionnement de l'héritage NTFS

Chaque objet NTFS possède un **Descripteur de sécurité (Security Descriptor)** contenant notamment une **DACL** (*Discretionary Access Control List*), composée d'**ACE** (*Access Control Entries*). Une ACE peut être **explicite** (définie directement sur l'objet) ou **héritée** (propagée depuis un objet parent).

### Mécanismes clés de l'héritage

1. **Propagation automatique :** Par défaut, un dossier ou fichier créé hérite des ACE héritables de son dossier parent.
2. **Périmètre d'application avancé (`Applies to`) :** Dans les paramètres de sécurité avancés, une ACE peut cibler :
* *Ce dossier, les sous-dossiers et les fichiers* (comportement standard),
* *Ce dossier uniquement*,
* *Les sous-dossiers et les fichiers uniquement* (utile pour autoriser la création/écriture dans un répertoire racine tout en restreignant ou structurant l'aval).


3. **Désactivation de l'héritage (rupture d'héritage) :** Lorsqu'on désactive l'héritage sur un dossier enfant :
* **Convertir les autorisations héritées en autorisations explicites :** Les ACE héritées sont copiées en local sur l'objet et deviennent modifiables indépendamment du parent.
* **Supprimer toutes les autorisations héritées :** Les ACE issues du parent sont retirées, ne laissant que les ACE explicitement définies sur l'objet (et les privilèges d'administration/système requis).


4. **Priorité entre `Refuser` explicite et hérité :** Une règle **Refuser** explicite l'emporte sur une règle **Autoriser**. Lorsqu'un conflit survient entre une ACE explicite *Autoriser* et une ACE *Refuser* héritée, l'évaluation du descripteur de sécurité peut produire des comportements non intuitifs si les deux sont présentes : il est donc fortement recommandé d'**éviter les ACE `Refuser**` au profit d'une architecture *Autoriser* propre et de groupes exclusifs/hiérarchisés.

---

## 5. Procédure de vérification et d'audit en administration

Pour diagnostiquer un `Accès refusé` ou valider une mise en conformité sur un serveur de fichiers :

1. **Vérifier le chemin d'accès :** Identifier si l'accès passe par `\\SERVEUR\Partage` (SMB) ou par un chemin local `D:\Donnees\...` (NTFS seul).
2. **Contrôler les permissions du partage :** Dans *Propriétés du dossier -> Partage -> Autorisations avancées -> Autorisations*, vérifier qu'aucun `Refuser` ou `Lecture` restrictive ne bride l'accès réseau.
3. **Inspecter la DACL et l'héritage NTFS :** Dans *Propriétés du dossier -> Sécurité -> Avancé*, vérifier les entrées *Explicite* vs *Hérité*, l'état de l'héritage et le **Propriétaire (Owner)** actuel.
4. **Simuler l'accès effectif :** Utiliser l'onglet **Accès effectif (Effective Access)** dans les paramètres de sécurité avancés (Windows Server 2012 et versions ultérieures) pour le compte utilisateur concerné (en incluant si besoin les groupes d'appartenance), ou auditer en ligne de commande via `icacls` / PowerShell (`Get-Acl`).