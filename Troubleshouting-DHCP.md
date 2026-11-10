## Consignes

Ce template est destiné à vous aider à la rédaction d'un rapport de troubleshooting. La structure proposée vise à mettre en avant le **raisonnement** réalisé, et pas tant le résultat obtenu.

En effet, l'important, dans l'apprentissage du troubleshooting, est d'appliquer une procédure systématique d'investigation reposant sur la collecte d'indices et sur la mise en avant des liens entre ces indices pour arriver à l'identification du problème. Un bug n'est pas résolu par la disparition du problème, mais bien par la compréhension profonde de ce qui s'est passé afin d'appliquer les corrections adéquates. Pour travailler spécifiquement cette démarche de recherche, nous vous recommandons fortement de **ne pas consulter les fichiers de configuration** avant d'avoir trouvé le bug. Cela vous permettra de vous focaliser sur les outils qui vous permettront d'analyser et observer le système.

Pour utiliser ce template, vous pouvez soit "forker" le repository, soit copier/coller le contenu de cette page. Retirez bien entendu les consignes et les textes explicatifs avant de vous lancer dans la rédaction de votre rapport.

Un exemple de rapport de troubleshooting est disponible [[ici|Troubleshooting DHCP]]

---

# Rapport troubleshouting WoodyToys (EX-1)

- Auteur(s) : URGER Antoine
- Date : 09/11/2026
- Usage des IAGs : None

## 1. Bug Report

Les ordinateurs de la direction et de l'atelier, ne sont plus capable d'accèder à internet.

Ces ordinateurs ont Linux version 6.8.0-100-generic Ubuntu x86_64 GNU/Linux

Lorsque les employers tentent de consulter internet, une erreur se produit.

## 2. Collecte des symptômes

### _Connection IP exterieur_

Pour tester la connection avec une IP externe au réseau local j'effectue la commmande suivante : "ping 8.8.8.8".

_Résultat :_

```
root@direction:/# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=127 time=39.7 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=127 time=40.1 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=127 time=40.2 ms
^C
--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 39.686/39.983/40.170/0.212 ms
```

Conclusion il n'y a pas de problème pour accèder aux IP externe.

### _Connectivité au site web extérieur_

Pour vérifier si je sais me connecter à un site externe je fait la commande suivante "ping google.com".

_Résultat :_

```
root@direction:/# ping google.com
ping: google.com: Temporary failure in name resolution
```

Conclusion il y a un problème avec la résolution de nom de domain.

### _Fonctionnement du DNS_

Pour tester le fonctionnement du DNS je fais la commande suivante : "dig google.com"

_Résultat :_

```
root@direction:/# dig google.com
;; communications error to 192.168.0.1#53: connection refused
;; communications error to 192.168.0.1#53: connection refused
;; communications error to 192.168.0.1#53: connection refused

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> google.com
;; global options: +cmd
;; no servers could be reached
```

Conclusion le serveur DNS que l'on tente de joindre n'est pas le bon.

### _Verification de l'ip du serveur DNS configurer_

Pour le savoir je fais la commande : "cat /etc/resolve.conf"

_Résultat :_

```
root@direction:/# cat /etc/resolv.conf
search woodytoys.lab
nameserver 192.168.0.1
```

Conclusion l'ip dns n'est pas correctement configurée.

### _Verification des options qu'envoie le serveur DHCP_

Je vais effectuer une capture pendant les échanges entre un ordinateur qui démarre et le serveur DHCP.

![Capture wireshark](Capture_wireshark.png)

## 3. Identification et description du problème

Le problème connectivité semble lier à la configuration du serveur DNS sur les différent ordinateur.

Hypothèse : Le fichier de configuration du serveur DHCP a la mauvaise addresse DNS

## 4. Proposition de solution

Pour régler le problème, il faut changer la configuration du serveur DHCP.

Preuve que cela à fonctionne:

commande "ping google.com"

```
root@direction:/# ping google.com
PING google.com (192.178.24.110) 56(84) bytes of data.
64 bytes from ncamsa-av-in-f14.1e100.net (192.178.24.110): icmp_seq=1 ttl=127 time=41.0 ms
64 bytes from ncamsa-av-in-f14.1e100.net (192.178.24.110): icmp_seq=2 ttl=127 time=41.3 ms
64 bytes from ncamsa-av-in-f14.1e100.net (192.178.24.110): icmp_seq=3 ttl=127 time=51.8 ms
64 bytes from ncamsa-av-in-f14.1e100.net (192.178.24.110): icmp_seq=4 ttl=127 time=43.2 ms
^C
--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3051ms
rtt min/avg/max/mdev = 40.992/44.317/51.766/4.387 ms
```

SUCCES !!
