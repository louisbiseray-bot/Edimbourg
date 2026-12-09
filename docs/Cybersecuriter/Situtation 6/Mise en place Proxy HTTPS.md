___
## Informations Générales 

Auteur : Louis BISERAY
Date : 09/12/2026
Sujet : Mise en place d'un Proxy Web HTTPS dans l'UTM Stormshield
___
## 1 . Introduction

Un proxy web HTTPS est un serveur intermédiaire qui agit comme un intermédiaire entre les clients (navigateurs web) et les serveurs web sécurisés. Il permet de filtrer, contrôler et sécuriser le trafic HTTPS en interceptant les requêtes des clients et en les transmettant aux serveurs web appropriés.

Un proxy HTTP ne peut analyser le traffic HTTPS car il est chiffré en SSL/TLS, il est donc nécessaire de mettre en place un proxy HTTPS pour pouvoir inspecter et filtrer le traffic web sécurisé.

Le proxy HTTPS fonctionne en interceptant les connexions HTTPS (comme un Man-in-the-Middle), en déchiffrant le trafic, en appliquant les règles de filtrage et en réchiffrant le trafic avant de le transmettre au serveur web. Cela permet d'appliquer des politiques de sécurité sur le trafic web sécurisé et de bloquer l'accès à des sites web malveillants ou inappropriés.

Une entreprise qui met ne place un proxy web HTTPS doit répondre au obligation légales et réglementaires en matière de protection des données et de respect de la vie privée. Il est important d'informer les utilisateurs que le trafic web sécurisé peut être intercepté et analysé par le proxy HTTPS, et de mettre en place des mesures pour protéger les informations sensibles.

## 2 . Mise en place d'un Proxy Web HTTPS dans l'UTM Stormshield

Pour pouvoir analyser le traffic HTTPS de notre vlan client, il est nécessaire d'appliquer dans inspection notre filtrage URL et de mettre en place un filtrage SSL pour pouvoir inspecter le traffic HTTPS et appliquer les régles de filtrage URL sur les sites web sécurisés.

Cependant un message d'erreur peut s'afficher sur les navigateurs web des utilisateurs lorsqu'ils tentent d'accéder à un site web sécurisé, car le certificat SSL du proxy HTTPS n'est pas reconnu par le navigateur. Pour résoudre ce problème, il est nécessaire d'installer le certificat racine du proxy HTTPS sur les postes clients pour que le navigateur reconnaisse le certificat SSL du proxy et n'affiche pas de message d'erreur.

Pour cela, il est nécessaire de télécharger le certificat SSL sur l'UTM Stormshield et de l'exporter pour l'installer sur les postes clients. Le certificat SSL doit être installé dans le magasin de certificats racine de confiance du système d'exploitation ou du navigateur web utilisé par les utilisateurs.

## 3 . Vérification du bon fonctionnement du Proxy Web HTTPS

Pour vérifier le bon fonctionnement du proxy web HTTPS, il est nécessaire de tester l'accès à des sites web sécurisés depuis les postes clients. Les tests doivent inclure l'accès à des sites web autorisés et bloqués par les règles de filtrage URL et SSL.

- Connexion a Linkedin : https://www.linkedin.com (Refuser)
- Connexion a Google : https://www.google.com (Autoriser, Certificat SSL de Stormshield)
- Connexion a Facebook : https://www.facebook.com (Refuser)
- Connexion a badssl.com : https://badssl.com (Refuser)
- Connexion a Credit Agricole : https://www.credit-agricole.fr (Autoriser, Certificat SSL de la banque)