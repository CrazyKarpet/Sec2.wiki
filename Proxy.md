

## Fonctionnalités

- Cache
- Loggin → inspection profonde
- Filtrage
  - Url
  - Score
- Authentification
- Peut servir d'anti-virus

### Porxy transparent

- Invisible pour le user
- Pas de config côté client
- Trafic redirigé

### Reverse proxy

- WAN → SRVS LAN
- Permet d’exploser plusieurs serveurs avec 1 seule IP
- Redirection
  - URL
  - FQDN
- Antivirus
- Authentification

### Obliger l'utilisation d'un proxy

- Règle firewall
- GPO
- Proxy.pac - script
- Entrée dns ou dhcp, wpad dns ou dhcp, web proxy auto discovery protocole
- Fichiers admx


### Inspection profonde 

- Root CA → Genère certif
- Installer le Root CA sur machine cliente
- Premier Tunnel https entre Client et Proxy a l’aide du certificat certificat generé a la volée avec le fqdn du site web cible
- Deuxième tunel https entre le proxy et le serveur cible a l’aide du certificat du serveur cible
- http passe dans le proxy donc on peut inspecter ce qui s’y passe
- logger le http dans le proxy

## Squid


```bash
sudo apt install squid
```
`/etc/squid/squid.conf`
```
auth_param basic program /usr/lib/squid/basic_radius_auth -f /etc/radius_config.conf
auth_param basic children 5
auth_param basic realm Web-Proxy
auth_param basic credentialsttl 5 minute
auth_param basic casesensitive off

acl radius-auth proxy_auth REQUIRED

acl whitelist dstdomain "/etc/squid/sites.whitelist.txt"

acl lannet src 192.168.3.0/24

http_access allow lannet radius-auth whitelist
http_access deny all

http_port 
```
`/etc/squid/radius.conf`
```
server 192.168.3.11
secret Pa$$w0rd
```
`/etc/squid/sites.whitelist.txt`
```
.duckduckgo.com
.mozilla.org
.mozilla.net
.vd.ch
.cpnv.ch
```
## Test
```
curl -x http://192.168.5.15:8080/ -I -L http://duckduckgo.com/
```

## Logs
```
tail -f /var/log/squid/access.log
```

![logssquid](assets/logssquid.png)
