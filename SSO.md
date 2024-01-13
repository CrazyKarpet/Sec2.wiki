## Fonctionnement

![image-20240113161409181](assets/image-20240113161409181.png)

## Objectif du SSO

L’objectif du SSO, est de centraliser l’authentification afin de permettre à l’utilisateur d’accéder à toutes les ressources (machines, systèmes, réseau) auxquels il est autorisé d’accéder, en s’étant identifié une seulle fois sur le réseau, L’objectif du SSO est ainsi de propager l’information d’auth aux différents services réseau

Tout la difficulté est la partie de faire “confiance”, on utilisera des certificats pour ça

Appariement à l’aide de certificat ←

## SSO vs authentification centralisée

| Authentification centralisée                                 | SSO Single Sing On                                           |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| - Un seul couple login/pass <br />- Nécessaire de se ré-authentifier à chaque accès au ressources <br />- Exemple : LDAP | - Un seul couple login/pass <br />- Une seule authentification <br />- Complexité de l’intégration des frameworks d’authentification <br />- Exemple : YahooID, ADFS, Google Authentificator, AD, etc. |

## Process

Demande Auth depuis SAML -> Demande Token ADFS en passant par le Proxy -> Page de Login -> AD répond ok -> Token envoyé au SAML

## SSO
Concept d’une authentification centralisée de type SSO
- Définir le concept d’un SSO
SSO = Single Sign-On, service d’authentification qui permet au users d’utiliser un seul login pour plusieurs applications
- Dans le cadre du SSO, définir les notions de : service provider, identity provider

2 manières de implémenter le SSO →
IdP-Initiated SSO (Identity Provider) :
SP-Initiated SSO (Service Provider) : 

## AAA

<u>**Authentication Authorization Accounting**</u> 

- Authentication : authentifier l’identité du client 
- Authorization : accorder des droits au client 
- Accounting : enregistrer les données de comptabilité de l’usage du réseau par le clien

## Protocoles SSO

> Diagrames en dessous

SAML 

OAuth - fait pour autre situation, donner accès a une ressource a qqn d’autre

## Niveau de confiance entre le service et le SSO 

Appairement à l’aide de certificat

![image-20240113161336092](assets/image-20240113161336092.png)

![image-20240113161344491](assets/image-20240113161344491.png)