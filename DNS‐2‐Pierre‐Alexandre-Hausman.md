Pierre-Alexandre Hausman \
2TL1 25-11-24 
# Rapport troubleshooting de vm GNS3

  ---  

# Identification du problème
```bash
root@direction:/# ping google.com
PING google.com (142.251.39.110) 56(84) bytes of data.
64 bytes from ams15s48-in-f14.1e100.net (142.251.39.110): icmp_seq=1 ttl=127 time=34.5 ms
^C
--- google.com ping statistics ---
2 packets transmitted, 1 received, 50% packet loss, time 1318ms
rtt min/avg/max/mdev = 34.541/34.541/34.541/0.000 ms
root@direction:/# ping www.woodytoys.lab
ping: www.woodytoys.lab: Name or service not known
root@direction:/# dig @192.168.0.3 www.woodytoys.lab
;; communications error to 192.168.0.3#53: connection refused
;; communications error to 192.168.0.3#53: connection refused
;; communications error to 192.168.0.3#53: connection refused

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.3 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; no servers could be reached

root@direction:/# 
```
> la zone woodytoys.lab n'est pas accessible, le serveur SOA ne réponds c'est sans doute la cause du problèm de zone non-accessible

 --- 

# Collecte des symptôme
commande `named-checkconf` sur le  resolver
```bash
root@resolver:/etc/bind# named-checkconf
/etc/bind/named.conf:25: inherited 'forward first;' for rfc1918 zone '0.168.192.in-addr.arpa' - did you want 'forward only;'?
```
> oublie du "forward only" pour les zones "woodytoys.lab" et "0.168.192.in-addr.arpa" 

command `netstat -nltu` sur le serveru SOA
```bash
 # netstat -nltu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      
tcp        0      0 ::1:953                 :::*                    LISTEN      
tcp        0      0 ::1:953                 :::*                    LISTEN      
tcp        0      0 ::1:953                 :::*                    LISTEN      
tcp        0      0 ::1:953                 :::*                    LISTEN      
udp        0      0 127.0.0.1:53            0.0.0.0:*                           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           
/ # 
```
> le serveur n'écoute pas sur la bonne addresse (127.0.0.1) il n'écoute que sa loop-back  

test d'un dig depuis le SOA sur son addresse de loop-back
```bash
/ # dig @127.0.0.1 www.woodytoys.lab

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @127.0.0.1 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 13420
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: d5d16f53cd9b32c101000000675050d145483e60de56ff5a (good)
;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; ANSWER SECTION:
www.woodytoys.lab.	86400	IN	A	192.168.0.4

;; Query time: 1 msec
;; SERVER: 127.0.0.1#53(127.0.0.1) (UDP)
;; WHEN: Wed Dec 04 12:53:37 UTC 2024
;; MSG SIZE  rcvd: 90
```
> réponse valide, le `listen-on` doit être le seul problmème du SOA


  ---  

# Description du problème
fichier `named.conf` du resolveur:
```bash
options {
	directory "/var/cache/bind";
	allow-recursion {
			192.168.0.0/24;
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

> Le resolveur a un problème de définition des zones liées au domaine woodytoys.lab la directive `forward-only` as été oublié  

fichier `named.conf`du SOA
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
zone "woodytoys.lab" IN {
    type master;
    file "/etc/bind/woodytoys.lab";
};

zone "0.168.192.in-addr.arpa" IN {
	type master;
	file "/etc/bind/woodytoys-reverse.lab";
};
```
> en effet le SOA n'écoute que sur son addresse de loop-back 

  ---  

# Proposition de solution
ajout du `forward only`pour les 2 zones woodytots.lab  
changement du `listen-on` pour le SOA  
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



