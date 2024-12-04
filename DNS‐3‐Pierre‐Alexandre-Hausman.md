Pierre-Alexandre Hausman \
2TL1 25-11-24 
# Rapport troubleshooting de vm GNS3

  ---  

# Identification du problème  

```bash
root@direction:/# ping google.com
PING google.com (142.251.39.110) 56(84) bytes of data.
64 bytes from 142.251.39.110: icmp_seq=1 ttl=127 time=18.3 ms
64 bytes from 142.251.39.110: icmp_seq=2 ttl=127 time=12.5 ms
^C
--- google.com ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 12.456/15.366/18.276/2.910 ms
root@direction:/# ping www.woodytoys.lab
ping: www.woodytoys.lab: Name or service not known
root@direction:/# dig @192.168.0.3 www.woodytoys.lab

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.3 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 9708
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 69949d05ec3c67c901000000675052de07f63e0dad2af7ce (good)
;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; ANSWER SECTION:
www.woodytoys.lab.	86400	IN	A	192.168.0.4

;; Query time: 1 msec
;; SERVER: 192.168.0.3#53(192.168.0.3) (UDP)
;; WHEN: Wed Dec 04 13:02:22 UTC 2024
;; MSG SIZE  rcvd: 90

root@direction:/# dig @192.168.0.3 -x 192.168.0.4   

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.3 -x 192.168.0.4
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 15639
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 69ff1efca1a0bda001000000675052e51f8323617684e6ea (good)
;; QUESTION SECTION:
;4.0.168.192.in-addr.arpa.	IN	PTR

;; ANSWER SECTION:
4.0.168.192.in-addr.arpa. 86400	IN	PTR	www.woodytoys.lab.

;; Query time: 0 msec
;; SERVER: 192.168.0.3#53(192.168.0.3) (UDP)
;; WHEN: Wed Dec 04 13:02:29 UTC 2024
;; MSG SIZE  rcvd: 112

root@direction:/# 
```
> la zone woodytoys.lab est inatteignable mais le SOA semble fonctionner correctement

  ---  

# Collecte des symptômes
capture wiresahrk sur le lien du resolveur pendant un ping sur www.woodytoys.lab depuis la direction  
![capture wiresahrk](https://github.com/linadu2/Troubleshooting-gns3/blob/main/wireshark-gns3.png)
> le resolveur demande la resolution du domain woowytoys.lab au root serveur ce qui indiquerait un oubli des definitions des zones woodytoys vers le SOA

  ---  

# Description du problème
fichier `named.conf` du resolver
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
```
> en effet les zones woodytoys.lab n'ont pas été forwader vers le serveur SOA

 ---  

# Proposition de solution
ajout des 2 zones pour woodytoys.lab  

```bash
root@direction:/# ping mail.woodytoys.lab
PING mail.woodytoys.lab (192.168.0.5) 56(84) bytes of data.
64 bytes from mail.woodytoys.lab (192.168.0.5): icmp_seq=1 ttl=64 time=0.906 ms
^C
--- mail.woodytoys.lab ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.906/0.906/0.906/0.000 ms
```