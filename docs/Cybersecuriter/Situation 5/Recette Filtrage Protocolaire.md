# Fiche de Recette : Validation de la Politique de Sécurité (Pare-feu Stormshield)

## 1. Informations Générales

| Champ | Détail |
| --- | --- |
| **Équipement testé** | Pare-feu Stormshield Network Security (SNS) |
| **Objet de la recette** | Validation des règles de filtrage (Accès administration, Internet, DNS, Serveur Web) |
| **Date du test** | *09/12/2026* |
| **Environnement** | Production  |
| **Statut global** | ⬜ Validé &nbsp;&nbsp; ⬜ Validé avec réserves &nbsp;&nbsp; ⬜ Refusé |

---

## 2. Prérequis avant exécution

* [ ] Les interfaces réseau (LAN, Production, Client, Admin, DMZ/Serveurs, WAN) sont configurées et actives.
* [ ] Le plan d'adressage IP est appliqué sur les postes de test et les serveurs (`web0`, serveur DNS).
* [ ] La politique de filtrage Stormshield est activée.
* [ ] La journalisation (logs) du pare-feu est active pour permettre le diagnostic en cas d'échec.

---

## 3. Cahier de Tests

### Test 1 : Restriction d'accès à l'interface d'administration du Stormshield

* **Objectif :** S'assurer que l'interface web d'administration (HTTPS / port 443) est cloisonnée et uniquement accessible aux administrateurs.

| ID | Scénario de test | Source | Destination | Protocole / Port | Résultat attendu | Résultat obtenu | Statut |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T1.1** | Tentative d'accès depuis le réseau Production | Réseau Production | IP Interface Stormshield | HTTPS (443) | **Bloqué** (Timeout / Page inaccessible + Log *Block*) | | ⬜ OK / ⬜ KO |
| **T1.2** | Tentative d'accès depuis le réseau Client | Réseau Client | IP Interface Stormshield | HTTPS (443) | **Bloqué** (Timeout / Page inaccessible + Log *Block*) | | ⬜ OK / ⬜ KO |
| **T1.3** | Accès depuis un poste Administrateur | Réseau / Poste Admin | IP Interface Stormshield | HTTPS (443) | **Autorisé** (Affichage de la page d'authentification) | | ⬜ OK / ⬜ KO |

---

### Test 2 : Blocage de l'accès Internet pour les Administrateurs

* **Objectif :** Vérifier que le réseau ou les postes d'administration sont isolés d'Internet pour limiter la surface d'attaque.

| ID | Scénario de test | Source | Destination | Protocole / Port | Résultat attendu | Résultat obtenu | Statut |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T2.1** | Navigation web vers un site externe | Réseau / Poste Admin | Internet (`any`) | HTTP (80) / HTTPS (443) | **Bloqué** (Page inaccessible) | | ⬜ OK / ⬜ KO |
| **T2.2** | Test de connectivité ICMP vers une IP publique (ex: `8.8.8.8`) | Réseau / Poste Admin | Internet (`8.8.8.8`) | ICMP (Echo Request) | **Bloqué** (100% de perte de paquets) | | ⬜ OK / ⬜ KO |

---

### Test 3 : Accès Internet du serveur DNS (Résolution de noms)

* **Objectif :** Vérifier que le serveur DNS interne peut interroger les serveurs DNS publics/externes et que les utilisateurs bénéficient de la résolution de noms.

| ID | Scénario de test | Source | Destination | Protocole / Port | Résultat attendu | Résultat obtenu | Statut |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T3.1** | Requête DNS externe depuis le serveur DNS | Serveur DNS | Internet (`any` / Forwarders) | DNS (UDP/TCP 53) | **Autorisé** (Réponse DNS valide reçue) | | ⬜ OK / ⬜ KO |
| **T3.2** | Test de résolution de nom depuis un poste utilisateur (`nslookup` / `dig`) | Réseau LAN (Client/Prod) | Serveur DNS interne | DNS (UDP 53) | **Autorisé** (Résolution d'un domaine externe réussie) | | ⬜ OK / ⬜ KO |

---

### Test 4 : Accès des utilisateurs LAN au serveur Web interne (`web0`)

* **Objectif :** Valider que les utilisateurs du réseau local (LAN) peuvent consulter le site hébergé sur le serveur `web0`.

| ID | Scénario de test | Source | Destination | Protocole / Port | Résultat attendu | Résultat obtenu | Statut |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T4.1** | Accès au site web via navigateur depuis le LAN | Réseau LAN (Client/Prod) | Serveur `web0` | HTTP (80) / HTTPS (443) | **Autorisé** (Affichage correct du site web hébergé) | | ⬜ OK / ⬜ KO |
| **T4.2** | Vérification de non-exposition sur d'autres ports (ex: SSH/RDP) | Réseau LAN (Client/Prod) | Serveur `web0` | SSH (22) / RDP (3389) | **Bloqué** (Seuls les flux Web doivent être ouverts) | | ⬜ OK / ⬜ KO |

---

## 4. Observations et Anomalies constatées

...........................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................

---

## 5. Validation et Signatures

Recette validée par :
