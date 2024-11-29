Pierre-Alexandre Hausman \
2TL1 25-11-24 
# Rapport troubleshooting de vm GNS3

  ---  

# Identification du problème  

![capture console direction](https://github.com/linadu2/Troubleshooting-gns3/blob/main/capture_console_dns3.png)
> la zone woodytoys.lab est inatteignable  

  ---  

# Collecte des symptômes
commande `cat` sur le fichier `named.conf` du resolveur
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

root@resolver:/etc/bind# 

```
> oubli de définitions des zones woodytoys.lab  

commande `cat`sur le fichier `named.conf` du SOA
```bash
options {
        directory "/var/cache/bind";
        allow-recursion {
	none;
        };
	recursion no;
        // Configure the IPs to listen on here.
        listen-on { any; };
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
> oubli du subnet dans le allow-query pour 127.0.0.1


  ---  

# Description du problème
oubli des définitions des zones woodytoys.lab  
option allow-query malformer

 ---  

# Proposition de solution
ajout des 2 zones pour woodytoys.lab  
correction du allow-query du SOA  

```bash
root@direction:/# ping mail.woodytoys.lab
PING mail.woodytoys.lab (192.168.0.5) 56(84) bytes of data.
64 bytes from mail.woodytoys.lab (192.168.0.5): icmp_seq=1 ttl=64 time=0.906 ms
^C
--- mail.woodytoys.lab ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.906/0.906/0.906/0.000 ms
root@direction:/# dig -x 192.168.0.2

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> -x 192.168.0.2
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 38815
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 4557059c1b1df848010000006741d52b92961ff77ebbe4e0 (good)
;; QUESTION SECTION:
;2.0.168.192.in-addr.arpa.	IN	PTR

;; ANSWER SECTION:
2.0.168.192.in-addr.arpa. 86400	IN	PTR	resolver.woodytoys.lab.

;; Query time: 1 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Sat Nov 23 13:14:19 UTC 2024
;; MSG SIZE  rcvd: 117
```