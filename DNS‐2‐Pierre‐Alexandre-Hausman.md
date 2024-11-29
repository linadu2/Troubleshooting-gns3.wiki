Pierre-Alexandre Hausman \
2TL1 25-11-24 
# Rapport troubleshooting de vm GNS3

  ---  

# Identification du problème
![capture wireshark](https://github.com/linadu2/Troubleshooting-gns3/blob/main/capture_wireshark_dns2.png)
> la zone woodytoys.lab n'est pas atteignable

 --- 

# Collecte des symptôme
commande `named-checkconf` sur le  resolver
```bash
root@resolver:/etc/bind# named-checkconf
/etc/bind/named.conf:25: inherited 'forward first;' for rfc1918 zone '0.168.192.in-addr.arpa' - did you want 'forward only;'?
```
> oublie du "forward only" pour les zones "woodytoys.lab" et "0.168.192.in-addr.arpa" 

commande `cat` sur le fichier `named.conf` du SOA
```bash
options {
        directory "/var/cache/bind";
        allow-recursion {
	none;
        };
	recursion no;
        // Configure the IPs to listen on here.
        listen-on { 127.0.0.1; };
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
	allow-query {127.0.0.1; 192.168.0.0/24;};
};
```
> listen-on { 127.0.0.1 }, le SOA ne reponds pas au requete du resolver et oublie du subnet dans le allow-query { 127.0.0.1 } 

  ---  

# Description du problème
Le resolveur a un problème de définition des zones liées au domaine woodytoys.lab  
Le SOA n'est pas configuré pour répondre au requête du resolveur et la définition du `allow-query` est mauvaise.  

  ---  

# Proposition de solution
ajout du `forward only`pour les 2 zones woodytots.lab  
changement des ip autorisées pour le SOA  
correction du `allow-query`  
```bash
root@direction:/# ping mail.woodytoys.lab
PING mail.woodytoys.lab (192.168.0.5) 56(84) bytes of data.
64 bytes from mail.woodytoys.lab (192.168.0.5): icmp_seq=1 ttl=64 time=0.582 ms
64 bytes from mail.woodytoys.lab (192.168.0.5): icmp_seq=2 ttl=64 time=0.270 ms
^C
--- mail.woodytoys.lab ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 0.270/0.426/0.582/0.156 ms
root@direction:/# dig -x 192.168.0.2

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> -x 192.168.0.2
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 6993
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 67f7a73b669471e8010000006741d18849a40a41106107bb (good)
;; QUESTION SECTION:
;2.0.168.192.in-addr.arpa.	IN	PTR

;; ANSWER SECTION:
2.0.168.192.in-addr.arpa. 86400	IN	PTR	resolver.woodytoys.lab.

;; Query time: 1 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Sat Nov 23 12:58:48 UTC 2024
;; MSG SIZE  rcvd: 117
```



