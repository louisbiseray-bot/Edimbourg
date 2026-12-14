# Fiche de Recette : Création et Administration des Ressources Active Directory (Agence CUB)

## 1. Informations Générales

| Champ | Détail |
| --- | --- |
| **Système / Domaine testé** | Active Directory (`local.<agence>.cub.sioplc.fr`) — Windows Server 2025 Core (DC) administré via `ServeurWAC` (RSAT) & `ServeurADO` (disque `DATA` `F:`) |
| **Objet de la recette** | Validation des UO, comptes/groupes (AGDLP), intégration poste client, volume `DATA` (`F:`), dossiers partagés, lecteur personnel `P:` et permissions NTFS/SMB |
| **Date du test** | *17/12/2026* |
| **Environnement** | Laboratoire / TP CUB (Situation 6) |
| **Statut global** | ⬜ Validé    ⬜ Validé avec réserves    ⬜ Refusé |

---

## 2. Prérequis avant exécution

* [ ] Le contrôleur de domaine Windows Server 2025 Core (`local.<agence>.cub.sioplc.fr`) est opérationnel et joignable.
* [ ] `ServeurWAC` dispose des outils RSAT / Windows Admin Center et d'un compte administrateur du domaine autorisé.
* [ ] Le serveur `ServeurADO` est accessible depuis `ServeurWAC` (et un disque virtuel SCSI de 5 Go a été ajouté depuis Proxmox).
* [ ] Un poste client Windows compatible est prêt pour la jonction au domaine et les tests utilisateurs.
* [ ] Les documents de référence (Document 1 : Organigramme, Document 2 : Arborescence des partages, Document 3 : Exemple AGDLP) sont consultés.



---

## 3. Cahier de Tests

### Test 1 : Organisation de l'annuaire en Unités d'Organisation (UO)

* **Objectif :** Vérifier la création des UO selon la nomenclature (majuscule initiale, sans accent), la protection contre la suppression accidentelle et la structuration hiérarchique.

| ID | Scénario de test | Cible / Emplacement | Action / Paramètre vérifié | Résultat attendu | Résultat obtenu | Statut |
| --- | --- | --- | --- | --- | --- | --- |
| **T1.1** | Création des UO racines (`Direction`, `Informatique`, `Salles`) | Racine de `local.<agence>.cub.sioplc.fr` | Nomenclature respectée + protection suppression activée | **OK** (UO créées, sans accent, protégées contre suppression accidentelle) |  | ⬜ OK / ⬜ KO |
| **T1.2** | Création des sous-UO (`Infrasys` et `S01`) | `Infrasys` dans `Informatique` ; `S01` dans `Salles` | Hiérarchie respectée + protection suppression activée | **OK** (Sous-UO visibles sous leurs UO parentes avec protection active) |  | ⬜ OK / ⬜ KO |
| **T1.3** | Vérification arborescence & justification de l'intérêt des UO | Console RSAT ADUC / capture d'écran | Délégation d'administration, application ciblée de GPO et classement logique | **OK** (Capture fournie et rôle des UO clairement expliqué) |  | ⬜ OK / ⬜ KO |

---

### Test 2 : Création des comptes utilisateurs, groupes globaux et appartenances

* **Objectif :** Valider la création des comptes (`pnom`), des groupes globaux (`G_*`) et l'imbrication des appartenances conformément à l'organigramme.

| ID | Scénario de test | Cible / Objet | Action / Paramètre vérifié | Résultat attendu | Résultat obtenu | Statut |
| --- | --- | --- | --- | --- | --- | --- |
| **T2.1** | Création des groupes globaux de sécurité | `G_Direction`, `G_Informatique`, `G_Infrasys` | Créés dans leurs UO respectives (`Direction`, `Informatique`, `Infrasys`) | **OK** (Groupes globaux présents dans les bonnes UO) |  | ⬜ OK / ⬜ KO |
| **T2.2** | Création des comptes utilisateurs (dont `Juliana GUY` et comptes de test/services) | `Direction`, `Informatique`, `Infrasys` (puis tous services Doc. 1) | Identifiant `pnom`, mot de passe temporaire conforme, changement imposé à la 1re connexion | **OK** (Comptes actifs avec flag de changement de mot de passe coché) |  | ⬜ OK / ⬜ KO |
| **T2.3** | Appartenances aux groupes globaux et imbrication | Utilisateurs vers leur `G_*` ; `G_Infrasys` dans `G_Informatique` | Vérification via propriétés comptes/groupes + capture | **OK** (Membres directs et indirects conformes, capture fournie) |  | ⬜ OK / ⬜ KO |

---

### Test 3 : Préparation de la méthode AGDLP et groupes de domaine local

* **Objectif :** Mettre en place les groupes de domaine local (`DL_*`) et vérifier la logique AGDLP (Comptes → Groupes Globaux → Groupes de Domaine Local → Permissions).

| ID | Scénario de test | Cible / Objet | Action / Paramètre vérifié | Résultat attendu | Résultat obtenu | Statut |
| --- | --- | --- | --- | --- | --- | --- |
| **T3.1** | Création des groupes de domaine local | `DL_Informatique_ro` et `DL_Informatique_rw` | Groupes de sécurité de domaine local créés dans AD | **OK** (Groupes `DL_*` disponibles pour l'attribution des droits) |  | ⬜ OK / ⬜ KO |
| **T3.2** | Peuplement des groupes `DL_*` | `G_Informatique` dans `DL_Informatique_ro` ; membres choisis pour `DL_Informatique_rw` | Appartenance conforme aux consignes/besoins + justification | **OK** (`G_Informatique` membre de `DL_Informatique_ro` ; `DL_Informatique_rw` justifié) |  | ⬜ OK / ⬜ KO |
| **T3.3** | Modélisation AGDLP et intérêt des groupes DL | Utilisateur du service Informatique | Schéma/chemin `A → G → DL → P` et explication de l'intérêt des `DL` | **OK** (Chemin représenté et centralisation/maintenance des droits expliquée) |  | ⬜ OK / ⬜ KO |

---

### Test 4 : Intégration et classement d'un poste client dans l'AD

* **Objectif :** Vérifier la résolution DNS, la jonction au domaine, l'ouverture de session (incluant le changement de mot de passe initial) et le classement de l'ordinateur.

| ID | Scénario de test | Source / Poste | Destination / Cible | Protocole / Méthode | Résultat attendu | Résultat obtenu | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **T4.1** | Résolution DNS et jonction au domaine | Poste client Windows | `local.<agence>.cub.sioplc.fr` | DNS + compte domaine autorisé + redémarrage | **Autorisé / OK** (Résolution DNS fonctionnelle et poste joint au domaine) |  | ⬜ OK / ⬜ KO |
| **T4.2** | Ouverture de session et 1er changement de mot de passe | Poste client joint au domaine | Compte utilisateur du domaine | Connexion interactive adaptée | **Autorisé** (Nouveau mot de passe défini et session ouverte) |  | ⬜ OK / ⬜ KO |
| **T4.3** | Déplacement et vérification de l'objet ordinateur | RSAT ADUC | UO `Salles / S01` | Déplacement objet ordinateur + vérification RSAT | **OK** (Objet ordinateur visible dans `Salles / S01`) |  | ⬜ OK / ⬜ KO |

---

### Test 5 : Stockage `DATA` (`F:`), dossier `PersoUtilisateurs$` et lecteur personnel `P:`

* **Objectif :** Préparer le volume `DATA` (`F:`), publier le partage `PersoUtilisateurs$`, configurer le lecteur `P:` de `Juliana GUY` et analyser l'interaction entre permissions de partage (SMB) et permissions NTFS.

| ID | Scénario de test | Source / Acteur | Destination / Cible | Protocole / Niveau | Résultat attendu | Résultat obtenu | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **T5.1** | Disque SCSI 5 Go → volume NTFS `DATA` (`F:`) | Proxmox + `ServeurWAC` | `ServeurADO` (disque 5 Go) | Initialisation + partition NTFS `F:` | **OK** (Volume `DATA` `F:` créé sur 5 Go, capture + intérêt séparation données/système) |  | ⬜ OK / ⬜ KO |
| **T5.2** | Création et partage `PersoUtilisateurs$` | `ServeurWAC` → `ServeurADO` | `F:\PersoUtilisateurs` (`PersoUtilisateurs$`) | SMB (*Admins du domaine* : Contrôle total ; *Tout le monde* : Lecture) | **OK** (Chemin réseau relevé, capture permissions + accès admin vérifié) |  | ⬜ OK / ⬜ KO |
| **T5.3** | Configuration lecteur `P:` et test création fichier (`Juliana GUY`) | Poste client (`juliana.guy`) | `\\SERVEURADO\PersoUtilisateurs$\%USERNAME%` | SMB + NTFS (avant modification du partage) | **Bloqué en écriture** (Dossier créé, lecteur `P:` monté, mais création de fichier refusée car partage en Lecture) |  | ⬜ OK / ⬜ KO |
| **T5.4** | Modification des droits de partage puis re-test création fichier | `juliana.guy` | `PersoUtilisateurs$` + dossier personnel | SMB (modification) + NTFS (permission effective la plus restrictive) | **Autorisé** (Dépôt/suppression/création possibles ; double filtrage SMB + NTFS expliqué) |  | ⬜ OK / ⬜ KO |

---

### Test 6 : Peuplement complet, dossiers partagés (Doc. 2) et matrice AGDLP (Doc. 3)

* **Objectif :** Finaliser l'annuaire et les dossiers partagés sur `DATA`, appliquer la méthode AGDLP selon les règles de chaque dossier et valider l'ensemble par des tests.

| ID | Scénario de test | Cible / Périmètre | Règle / Référentiel | Résultat attendu | Résultat obtenu | Statut |
| --- | --- | --- | --- | --- | --- | --- |
| **T6.1** | Peuplement complet de l'annuaire | Tous les services (Doc. 1), UO, groupes `G_*` et `DL_*` | Organigramme + méthode AGDLP | **OK** (Annuaire complet et cohérent avec les besoins des services) |  | ⬜ OK / ⬜ KO |
| **T6.2** | Création des dossiers partagés et matrice AGDLP | Disque `DATA` (`Direction/Travail`, `Ressources`, `Depot`, `Info/Infrasys/Travail`, `Ressources`, etc. — Doc. 2) | Permissions NTFS via groupes `DL_*` + matrice (Doc. 3) | **OK** (Dossiers créés, matrice AGDLP complète avec règles créateur/suppression/`juliana.guy`/`Luc Franchi`) |  | ⬜ OK / ⬜ KO |
| **T6.3** | Tests de validation des permissions sur les partages | Comptes des différents services (lecture, écriture, modification, suppression, non-suppression) | Comportement conforme à la matrice AGDLP | **OK** (Tous les scénarios de test validés sans anomalie) |  | ⬜ OK / ⬜ KO |

---

## 4. Observations et Anomalies constatées

...........................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................

---

## 5. Validation et Signatures

Recette validée par :