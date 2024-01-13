

## Fonctionnement

![fonctionnement proxy](assets/fonctionnement proxy.png)

Proxy c’est quoi ?

Proxy dédié a un ou plusieurs :

- Client LAN -> WAN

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
## Test sur Client Windows
```
# Test sur Cli  Windows 

curl -x 192.168.100.10:8080 -I -L http://duckduckgo.com


## Output - Accès a travers Proxy validé

C:\Users\Administrateur>curl -x 192.168.100.10:8080 -I -L http://duckduckgo.com
HTTP/1.1 301 Moved Permanently
Server: nginx
Date: Tue, 21 Nov 2023 09:05:36 GMT
Content-Type: text/html
Content-Length: 162
Location: https://duckduckgo.com/
Permissions-Policy: interest-cohort=()
Referrer-Policy: origin
Expect-CT: max-age=0
Content-Security-Policy: default-src 'none' ; connect-src  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; manifest-src  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; media-src  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; script-src blob:  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com 'unsafe-inline' 'unsafe-eval' ; font-src data:  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; img-src data:  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; style-src  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com 'unsafe-inline' ; object-src 'none' ; worker-src blob: ; child-src blob:  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; frame-src blob:  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; form-action  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; frame-ancestors 'self' ; base-uri 'self' ; block-all-mixed-content ;
X-Frame-Options: SAMEORIGIN
X-XSS-Protection: 1;mode=block
X-Content-Type-Options: nosniff
Expires: Wed, 20 Nov 2024 09:05:36 GMT
Cache-Control: max-age=31536000
Age: 41943
X-Cache: HIT from srvprxy
X-Cache-Lookup: HIT from srvprxy:8080
Via: 1.1 srvprxy (squid/5.7)
Connection: keep-alive

HTTP/1.1 200 Connection established

HTTP/1.1 200 OK
Server: nginx
Date: Tue, 21 Nov 2023 20:44:40 GMT
Content-Type: text/html; charset=UTF-8
Content-Length: 6602
Connection: keep-alive
Vary: Accept-Encoding
ETag: "655cf07f-19ca"
Strict-Transport-Security: max-age=31536000
Permissions-Policy: interest-cohort=()
Content-Security-Policy: default-src 'none' ; connect-src  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; manifest-src  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; media-src  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; script-src blob:  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com 'unsafe-inline' 'unsafe-eval' ; font-src data:  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; img-src data:  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; style-src  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com 'unsafe-inline' ; object-src 'none' ; worker-src blob: ; child-src blob:  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; frame-src blob:  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; form-action  https://duckduckgo.com https://*.duckduckgo.com https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion/ https://spreadprivacy.com ; frame-ancestors 'self' ; base-uri 'self' ; block-all-mixed-content ;
X-Frame-Options: SAMEORIGIN
X-XSS-Protection: 1;mode=block
X-Content-Type-Options: nosniff
Referrer-Policy: origin
Expect-CT: max-age=0
Expires: Tue, 21 Nov 2023 20:44:39 GMT
Cache-Control: no-cache
Accept-Ranges: bytes


C:\Users\Administrateur>
```

## Logs
```
tail -f /var/log/squid/access.log
```

![logssquid](assets/logssquid.png)
