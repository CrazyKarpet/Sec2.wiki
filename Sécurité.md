Sécurité

## Les 5 points de sécurité

- Confidentialité
- Intégrité
- Disponibilité
- Authentification / Traçabilité
- Non répudiation



**Table netfilter**

![Netfilter-packet-flow](assets/Netfilter-packet-flow.jpg)

**Chaines**

- **Input (`INPUT`):** Applied to packets destined for the local system.
- **Output (`OUTPUT`):** Applied to locally-generated packets.
- **Forward (`FORWARD`):** Applied to packets being forwarded through the system.

**Tables**

- **NAT table (`nat`):** Used for Network Address Translation, which allows the modification of source or destination IP addresses of packets.
- **Filter table (`filter`):** Used for packet filtering. It is the default table and is responsible for decisions such as whether to accept, drop, or reject packets.
- **Mangle table (`mangle`):** Used for packet alteration, like changing the TTL (Time To Live) field or Quality of Service (QoS) markings.
- **Raw table (`raw`):** Primarily used for configuring exemptions from connection tracking.



### schéma règles firewall

![schema_regles_firewall](./assets/schema_regles_firewall.png)

### tableau des règles firewall

| Source         | Destination           | Protocol                  | Action |
| -------------- | --------------------- | ------------------------- | ------ |
| all            | all                   | all/ established, related | accept |
| all            | all                   | icmp                      | accept |
| 192.168.1.0/24 | 192.168.100.10 p:3128 | tcp                       | accept |
| 192.168.100.10 | all p:80              | tcp                       | accept |
| 192.168.100.10 | all p:443             | tcp                       | accept |
| 192.168.1.0/24 | 192.168.100.10 p:22   | tcp                       | accept |
| 192.168.100.10 | 192.168.1.11 p:1812   | upd                       | accept |
| 192.168.100.10 | 192.168.1.11 p:1813   | upd                       | accept |
| all            | all                   | all                       | drop   |



