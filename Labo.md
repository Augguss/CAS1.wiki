# CAS1 - Laboratoire Mini CdC

> L'infrastructure serveur est à réaliser exclusivement avec des containers Docker

## Schéma

![CAS1-Schéma1](assets/CAS1-Schema1.png)

## Spécifications

### Général

Dans ce labo, on doit installer un serveur `CAS Entreprise Single Sign-On` utilisant un annuaire `LDAP`. Pour plus de sécurité, une `double authentification` sera mise en place.

Un serveur `reverse proxy` sera utilisé pour gérer le protocole `https` et pour rediriger les requêtes vers le bon serveur présent dans le LAN.

L'authentification des serveurs SSL, ainsi que l'échange d'informations entre les serveurs (WEB,CAS,LDAP...), doit être sécurisé et utiliser des `certificats x509` Toute infrastructure sera réalisée sur Linux.

Seule la machine reverse proxy a une interface accessible depuis le `WAN`

### Serveur LDAP

```
Adresse ldap.cpnv-cas1.ch
Domaine de base dc=cpnv-cas1,dc=ch
Utilisateur dc=People,dc=cpnv-cas1,dc=ch
Protocole LDAPS

L'annuaire aura 2 utilisateurs
- user01 -> password : Pa$$w0rd301
- user02 -> password : Pa$$w0rd302
```

### Serveur CAS

`CAS` est un système d'authentification unique, si on s'authentifie sur un site Web, on sera authentifié sur tout les autres sites Web qui utilisent le même serveur CAS.

`CAS` est un protocole basé sur les requêtes `HTTP` pures. Ce protocole repose sur une notion d'échange de tickets, un peu à la manière de Kerberos. Ces ticket ne transportent aucune information.

### Serveur reverse proxy

On utiliser probablement `nginx` pour faire ça

Il possédera la seule IP visible depuis le WAN, s'appuie sur un DNS local pour la gestion des entêtes d'hôte, afin de rediriger les requêtes vers le bon serveur.

```
wordpress.cpnv-cas1.ch -> Serveur Word Press
moodle.cpnv-cas1.ch -> Serveur Moodle
```

### Serveur Word Press

WordPress est un système de gestion de contenu gratuit et open-source. Ecrit en PHP et repose sur un DB MySQL

- wordpress.cpnv-cas1.ch
- Configuration de la connexion unique (SSO) pour Word Press
- Les utilisateurs `user01` et `user02` ont un compte validé sur ce serveur

### Serveur Moodle

Plateforme d'apprentissage en ligne libre

- moodle.cpnv-cas1.ch
- Configuration de la connexion unique (SSO) pour Word Press pour chacun des deux utilisateurs
- Seul l'utilisateur `user01` possède un compte validé sur ce serveur (par exemple, autoriser uniquement les utilisateurs faisant partie du groupe LDAP moodle)

### Double Authentification

Keycloack est une proposition donnée dans la doc.

### Proof of Concept

```
Démarrer avec docker-compose

L'infrastructure serveur doit être réalisée exclusivement avec des conteneurs Docker

Configurez un client de votre choix dans le WAN pour rediriger toutes les requêtes en direction du domaine cpnv-srw3.ch vers le serveur Reverse Proxy
```

![20240123_101618](assets/20240123_101618.jpg)

### Planification 

Découpage en semaines selon étapes

#### Semaine 1 - 22.01 au 26.01

- Mise en place outils et rédaction planification et cahier des charges
- Début de la mise en place des VM Linux pour docker et Windows Client

#### Semaine 2 - 29.01 au 02.02

- VM Docker et Client Windows configurés, docker prêt a déployer des containers

- Premiers test de déploiement brouillon avec des docker-compose de LDAP, Nginx et services

#### Semaine 3 - 

- Tests d'accès au 2 services depuis le client Windows, par IP
- Configuration du reverse proxy, tests avec juste wordpress (avec reverse proxy, https, etc.) si fonctionnel pour 1, check config pour le reste

#### Semaine 4 - 

- Si le reverse proxy est en place correctement, on peut commencer a rechercher pour lier le CAS LDAP au services pour mettre en place le SSO

 [Mise en service.md](Mise en service.md) 
