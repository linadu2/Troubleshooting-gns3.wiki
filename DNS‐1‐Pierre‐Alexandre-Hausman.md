Pierre-Alexandre Hausman \
2TL1 25-11-24 
# Rapport troubleshooting de vm GNS3

  ---  

# Identification du problème
Ping impossible: `ping: google.com: Temporary failure in name resolution`
le resolveur ne repond pas au requete

 --- 

# Collecte des symptôme
capture WireShark sur le lien du resolver
![capture wireshark](https://github.com/linadu2/Troubleshooting-gns3/blob/main/capture_wireshark_dns1.png)
> le resolver refuse les requetes.  

comande `cat`sur le fichier `named.conf` du resolver
 
```bash
root@resolver:/etc/bind# cat named.conf
options {
    directory "/var/cache/bind";
    allow-recursion {
            192.168.1.0/24;     → mauvais range d’ip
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
> la range d'ip du allow-recursion est mauvaise

 --- 

# Description du problème
L'erreur se trouve dans le fichier 'named.conf' du resolveur, la range d'ip n'étant pas bonne il refuse les requêtes

 --- 

# Proposition de solution
corriger la range d'ip du resolver

```bash
root@direction:/# ping google.com
PING google.com (142.251.36.14) 56(84) bytes of data.
64 bytes from ams15s44-in-f14.1e100.net (142.251.36.14): icmp_seq=1 ttl=127 time=14.0 ms
64 bytes from ams15s44-in-f14.1e100.net (142.251.36.14): icmp_seq=2 ttl=127 time=12.8 ms
64 bytes from ams15s44-in-f14.1e100.net (142.251.36.14): icmp_seq=3 ttl=127 time=12.8 ms
^C
--- google.com ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 12.799/13.197/13.985/0.556 ms
```