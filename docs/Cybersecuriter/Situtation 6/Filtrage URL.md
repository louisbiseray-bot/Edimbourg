___
## Informations Générales 

Auteur : Louis BISERAY
Date : 09/12/2026
Sujet : Gestion du filtrgae URL dans l'UTM Stormshield
___
## 1 . Introduction

Le filtrage URL est une fonctionnalité de sécurité qui permet de contrôler l'accès aux sites web en fonction de leur adresse URL. Il est utilisé pour bloquer l'accès à des sites web malveillants, inappropriés ou non autorisés, et pour appliquer des politiques de sécurité sur le réseau.

## 2 . Filtrer les URL

1. Pour filtrer les URL dans l'UTM Stormshield, il est nécessaire de configurer les règles de filtrage dans l'interface d'administration du pare-feu. Les étapes générales pour configurer le filtrage URL sont les suivantes :
- Accéder à l'interface d'administration du Stormshield.
- Naviguer vers la section Politique de Sécurité et ensuite vers le filtrage URL.

D'ici nous allons bloquer les sites web malveillants et inappropriés en utilisant des listes de catégories prédéfinies (ex : "Ads","Pornography","online",etc...)

## 3 . Filtrage SSL

2. Le filtrage SSL (Secure Sockets Layer) est une fonctionnalité qui permet d'inspecter le trafic HTTPS chiffré pour appliquer des règles de filtrage URL sur les sites web sécurisés. Cela nécessite la configuration d'un certificat SSL sur le Stormshield et l'installation du certificat racine sur les postes clients.

- Accéder à l'interface d'administration du Stormshield.
- Naviguer vers la section Politique de Sécurité et ensuite vers le filtrage SSL.
  
Comme précedement nous allons bloquer les sites web malveillants et inappropriés en utilisant des listes de catégories prédéfinies (ex : "Ads","Pornography","online",etc...)

## 4 . Applciation des règles de filtrage URL

Pour pouvoir appliqer les régles de filtrage URL, il faut les appliquer dans notre politique de sécurité pour accéder au réseau Internet. Dans la section Inspection il faut préciser que l'on souhaite appliquer le filtrage URL que l'on a créer.

Pour analyser complétemant et appliquer les régles sur le traffic, il nous faut rajouter une régle de filtrage SSL pour pouvoir inspecter le traffic HTTPS et appliquer les régles de filtrage URL sur les sites web sécurisés, elle doit être mis en place avant l'application des règles de filtrage URL.

