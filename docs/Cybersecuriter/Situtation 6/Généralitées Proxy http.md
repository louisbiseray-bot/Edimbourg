___
## Informations Générales 

Auteur : Louis BISERAY
Date : 09/12/2026
Sujet : Génaralités sur le Proxy Web HTTP et HTTPS dans l'UTM Stormshield
___
## 1 . Introduction

Un proxy web est un serveur intermédiaire qui agit comme un intermédiaire entre les clients (navigateurs web) et les serveurs web. Il permet de filtrer, contrôler et sécuriser le trafic HTTP et HTTPS en interceptant les requêtes des clients et en les transmettant aux serveurs web appropriés.

Dans ce documentation nous allons mettre ne place un proxy web dans l'UTM stormshield pour filtrer le trafic HTTP et HTTPS, en appliquant des règles de sécurité et de contrôle d'accès.

## 2 . Généralités sur le Proxy Web

1. **Fonctionnalités principales :**
   - Filtrage des requêtes HTTP et HTTPS.
   - Contrôle d'accès basé sur les utilisateurs, les groupes ou les adresses IP.
   - Journalisation et suivi des activités des utilisateurs.
   - Mise en cache des contenus pour améliorer les performances.

Un serveur mandataire (proxy) peut être présent sur le réseau local, cepedant la configuration d'un proxy web dans l'UTM Stormshield permet de centraliser le filtrage et le contrôle du trafic web pour tous les utilisateurs du réseau.

2. **Avantages de l'utilisation d'un proxy web dans l'UTM Stormshield :**
   - Sécurité renforcée en bloquant les sites malveillants et les contenus indésirables.
   - Contrôle granulaire sur l'accès aux ressources web.
   - Surveillance et journalisation des activités des utilisateurs pour la conformité et l'audit.

3. **Avantages d'un serveur mandataire (proxy) sur le réseau local :**
   - Réduction de la charge sur la bande passante en mettant en cache les contenus fréquemment demandés.
   - Amélioration des performances pour les utilisateurs en réduisant les temps de chargement des pages web.
   - Possibilité de filtrer et de contrôler le trafic web au niveau du réseau local.
  
2. **Inconvénients d'un serveur mandataire (proxy) sur le réseau local :**
   - Complexité de la configuration et de la gestion du serveur proxy.
   - Risque de contournement du proxy par les utilisateurs si les paramètres ne sont pas correctement appliqués.
   - Nécessité de maintenir et de mettre à jour le serveur proxy pour garantir la sécurité et les performances.

3. **Inconvénients de l'utilisation d'un proxy web dans l'UTM Stormshield :**
   - Dépendance à l'UTM Stormshield pour le filtrage et le contrôle du trafic web.
   - Risque de surcharge de l'UTM si le trafic web est important.
   - Nécessité de configurer correctement les règles de filtrage pour éviter les blocages involontaires.

Il existe plusieurs types de proxy web, chacun ayant ses propres caractéristiques et utilisations. Les principaux types de proxy web sont les suivants :

- Proxy http transparent : Intercepte le trafic sans nécessiter de configuration sur les clients. Il est souvent utilisé pour le filtrage et la surveillance du trafic web.

- Proxy http classique : Nécessite une configuration sur les clients pour rediriger le trafic vers le proxy. Il offre un contrôle plus granulaire sur le trafic web et peut être utilisé pour l'authentification des utilisateurs.