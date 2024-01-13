## Fonctionnement

![image-20240113160902358](assets/image-20240113160902358.png)

## Pourquoi ?

Pourquoi on ajoute un serveur Radius ? Pour les logs, la sécurité et pour controller le trafique.

Protocoles : UDP, Port (1645 et 1812)

> AAA = Authetification autorisation, et traçabilité, en anglais “Authentification Authorization, Accounting/Auditing
>
> [SSO - Détails AAA](https://github.com/CrazyKarpet/Sec2/wiki/SSO#aaa)

## Authentification

- CHAP
- MS-CHAP
- MS-CHAP-V2
- EAP
- EAP-TLS
- Etc.

## Authorization

- Access-Accept ou Access-Reject

## Accounting/Auditing

- Limitation de bande passante
- Quota de données
- Vlan attribué
