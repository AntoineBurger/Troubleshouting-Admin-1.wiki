# Rapport de troubleshooting DNS WoodyToys (EX-1)

* Auteur(s) : URGER Antoine
* Date : 17/12/2026
* Usage des IAG : Vérification de l'orthographe

## 1. Bug Report

* Les ordinateurs de la direction et de l'atelier ne sont plus capables d'accéder à des machines via les noms de domaine. Ces ordinateurs fonctionnent sous Linux version 6.8.0-100-generic Ubuntu x86_64 GNU/Linux.
* Ce bug est reproductible en utilisant la simulation GNS3 fournie. Pour le reproduire :
* Démarrer GNS3, en s'assurant que la simulation dispose d'une connectivité à Internet.
* Démarrer toutes les machines.
* Sur le serveur DHCP : lancer la commande `dhcpd -d`.
* Sur le résolveur DNS et SOA : lancer la commande `named -g`.


* Pour reproduire le bug, il suffit d'exécuter soit la commande `ping google.com`, soit la commande `ping dhcp.woodytoys.lab` sur l'un des postes de travail.

Voici le schéma de l'infrastructure analysée ainsi que leurs IP :


## 2. Collecte des symptômes

### *Connexion à un nom de domaine extérieur*

Pour tester la connexion à un serveur externe via son nom de domaine, j'effectue la commande suivante :
`ping google.com`

Résultat :

```
root@direction:/# ping google.com
ping: google.com: Temporary failure in name resolution
```

La résolution de nom vers un domaine externe n'a pas fonctionné.

### *Connexion à un nom de domaine interne*

Pour tester la connexion à un serveur interne via son nom de domaine, j'effectue la commande suivante :
`ping dhcp.woodytoys.lab`

Résultat :

```
root@direction:/# ping dhcp.woodytoys.lab
ping: dhcp.woodytoys.lab: Temporary failure in name resolution
```

La résolution de nom vers un domaine interne n'a pas fonctionné.

### *Connexion au réseau externe*

Pour tester la connexion au réseau externe, j'effectue la commande suivante :
`ping 8.8.8.8`

Résultat :

```
root@direction:/# ping 8.8.8.8            
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=117 time=55.0 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=117 time=47.4 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=117 time=32.4 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=117 time=22.9 ms
^C
--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 22.880/39.452/55.049/12.559 ms
```

La connexion au réseau externe via IP est fonctionnelle.

### *Logs du serveur*

Après avoir lancé le serveur avec la commande `named -g`, les logs sont affichés dans la console.

Résultat :

```
root@resolver:/# named -g
...
16-Dec-2026 13:30:53.816 running
16-Dec-2026 13:31:12.805 client @0x7c6bf81b07d8 192.168.0.10#51000 (google.com): query (cache) 'google.com/A/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.806 client @0x7c6bf81b3e38 192.168.0.10#51000 (google.com): query (cache) 'google.com/AAAA/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.806 client @0x7c6bf81b3e38 192.168.0.10#51000 (google.com): query (cache) 'google.com/A/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.806 client @0x7c6bf81b07d8 192.168.0.10#51000 (google.com): query (cache) 'google.com/AAAA/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.807 client @0x7c6bf81b07d8 192.168.0.10#42534 (dhcp.woodytoys.lab): query (cache) 'dhcp.woodytoys.lab/A/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.807 client @0x7c6bf81b3e38 192.168.0.10#42534 (dhcp.woodytoys.lab): query (cache) 'dhcp.woodytoys.lab/AAAA/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.807 client @0x7c6bf81b3e38 192.168.0.10#42534 (dhcp.woodytoys.lab): query (cache) 'dhcp.woodytoys.lab/A/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.808 client @0x7c6bf81b07d8 192.168.0.10#42534 (dhcp.woodytoys.lab): query (cache) 'dhcp.woodytoys.lab/AAAA/IN' denied (allow-query-cache did not match)
...
```

On peut voir que les deux requêtes sont refusées par le serveur.

### *État des ports du résolveur*

Pour observer l'état des ports du résolveur, j'effectue la commande suivante :
`netstat -nltpu`

Résultat :

```
root@resolver:/# netstat -nltpu
Active Internet connexions (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      632/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      632/named           
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      632/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      632/named           
udp        0      0 192.168.0.2:53          0.0.0.0:*                           632/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           632/named  
```

Tous les ports nécessaires sont ouverts et fonctionnels.

### *Analyse Wireshark*

Voici une trace Wireshark où l'on peut voir que la réponse DNS est refusée (*Standard response query Refused*).


## 3. Identification et description du problème

Pour résumer :

* On peut accéder au réseau externe via l'adresse IP.
* On ne peut pas accéder aux machines internes et externes via leur nom de domaine.
* Le résolveur DNS a bien ses ports en écoute.
* La requête DNS est refusée.

Hypothèse : La configuration du résolveur DNS bloque les IP du réseau interne.

On peut confirmer l'hypothèse en observant le fichier de configuration `/etc/bind/named.conf` que voici :

```
options {
        directory "/var/cache/bind";
        allow-recursion {
                        192.168.1.0/24;
                        127.0.0.1/32;
        };
        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
        dnssec-validation no;
};

zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};

zone "woodytoys.lab" IN {
        type forward;
        forwarders{192.168.0.3;};
};

zone "0.168.192.in-addr.arpa" IN {
        type forward;
        forwarders{192.168.0.3;};
};
```

On peut y voir que le résolveur n'accepte pas notre sous-réseau `192.168.0.0/24`, mais `192.168.1.0/24`.

## 4. Proposition de solution

Le problème peut être résolu en changeant :

```BASH
allow-recursion {
                 192.168.1.0/24;
                 127.0.0.1/32;
                 }; 
```

par :

```BASH
allow-recursion {
                 192.168.0.0/24;
                 127.0.0.1/32;
                 }; 
```

On peut vérifier la réussite par la commande `ping google.com`.
Résultat :

```
root@direction:/# ping google.com
PING google.com (142.251.127.100) 56(84) bytes of data.
64 bytes from 142.251.127.100: icmp_seq=1 ttl=106 time=84.3 ms
64 bytes from 142.251.127.100: icmp_seq=2 ttl=106 time=84.5 ms
64 bytes from 142.251.127.100: icmp_seq=3 ttl=106 time=26.6 ms
64 bytes from 142.251.127.100: icmp_seq=4 ttl=106 time=62.9 ms
^C
--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 26.638/64.576/84.516/23.597 ms
```

SUCCÈS !