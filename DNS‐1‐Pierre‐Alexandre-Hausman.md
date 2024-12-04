Pierre-Alexandre Hausman \
2TL1 25-11-24 
# Rapport troubleshooting de vm GNS3

  ---  

# Identification du problème
```bash
root@direction:/# ping google.com             
ping: google.com: Temporary failure in name resolution
root@direction:/# ping www.woodytoys.lab
ping: www.woodytoys.lab: Temporary failure in name resolution
root@direction:/# dig @192.168.0.3 www.woodytoys.lab

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.3 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 10354
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: fb568966f95e08f40100000067504dc4e7fbda3df981354a (good)
;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; ANSWER SECTION:
www.woodytoys.lab.	86400	IN	A	192.168.0.4

;; Query time: 1 msec
;; SERVER: 192.168.0.3#53(192.168.0.3) (UDP)
;; WHEN: Wed Dec 04 12:40:36 UTC 2024
;; MSG SIZE  rcvd: 90

root@direction:/# dig @192.168.0.3 -x 192.168.0.4   

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.3 -x 192.168.0.4
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 52263
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 6a0a75aac6fa1d120100000067504dcbe0aa022b6ffa90df (good)
;; QUESTION SECTION:
;4.0.168.192.in-addr.arpa.	IN	PTR

;; ANSWER SECTION:
4.0.168.192.in-addr.arpa. 86400	IN	PTR	www.woodytoys.lab.

;; Query time: 0 msec
;; SERVER: 192.168.0.3#53(192.168.0.3) (UDP)
;; WHEN: Wed Dec 04 12:40:43 UTC 2024
;; MSG SIZE  rcvd: 112
```
> le resolveur ne marche pas, mais le serveur SOA n'as pas de problème

 --- 

# Collecte des symptôme
log du serveur Resolver:
```bash
04-Dec-2024 12:40:30.042 client @0x769b501e9a38 192.168.0.10#32987 (www.woodytoys.lab.woodytoys.lab): query (cache) 'www.woodytoys.lab.woodytoys.lab/AAAA/IN' denied (allow-query-cache did not match)
```
> le resolver refuse les requetes, le `allow-querry` est, semble-t-il, mal configuré.  



 --- 

# Identification du problème
le fichier  `named.conf` du resolveur:
```bash 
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
L'erreur se trouve dans ce fichier, comme présentie le `allow-querry` est mal configuré

 --- 

# Proposition de solution
corriger la range d'ip du resolveur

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