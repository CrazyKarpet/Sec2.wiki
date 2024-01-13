## But

Faire en sorte que une personne dans le LAN n’aille pas de contact direct avec le WAN, et le WAN avec le LAN aussi.

Pour éviter ça, tout le trafic du LAN passe par la DMZ et après le WAN, exemple courrant traffic web, avec un proxy pour accéder au WAN.

Les paquets qui reviennet d’une requete sont tagé comme “established” et le firewall étant “statefull” il passe sans problème.

![Fonctionnement_DMZ](assets/Fonctionnement_DMZ.png)

Ce schéma répresente une DMZ “simple”, la moins cher possible en soi.

Quand on met une DMZ en place il est imprtant de réflechir a quels flux on aura besoin :

- NTP, IMAP, DNS, etc.

NTP peut être geré en interne directement sur le firewall directement, si il peut host un serveur ntp

Les firewall récent on casiment tout, ce sont des “UTM” ()

- Firewall, EDR, Anti-virus, proxy, firewall applicatif

Le firewall filtre la couche 4, le firewall applicatif direcement à la couche 7

Une vrai DMZ resemblerai plus a ceci :

![SECU2-Schéma2.drawio](assets/SECU2-Schéma2.drawio.png)

Dans cet exemple, il n’y que 1 seul chemin pour arriver au LAN, entre cela il y a 2 routers de marque différentes, pour éviter les mêmes failles sur les routeurs.

Et si après ça on a encore un switch layer 3 avec des Vlan, ça rajoute une sécurité en plus et donc un obstacle en plus pour un attaquant potentiel.