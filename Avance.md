A la suite du départ d'un stagiaire incompétent il semble qu'il ai laissé quelque surprise dans les fichiers de configuration du reseau.
un troubleshooting s'impose donc afin de corriger tout ça

# Analyse du problème
le serveur apache ne veux pas démarrée car aucun mods ou sites n'est activée, il convient donc de commencer par réactiver les mods et sites pour lancer le serveru apache2.

Suite a cette manipulation le serveur ne veut toujours pas démarrée car les répertoires nécessaire au bon fonctionnementr du serveur semble inexistant
```bash
root@www:/etc/apache2# apache2ctl start
µAH00112: Warning: DocumentRoot [/var/www/html/www] does not exist
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
(2)No such file or directory: AH02291: Cannot access directory '/var/log/apache2/www/' for error log of vhost defined at /etc/apache2/sites-enabled/www-woodytoys-lab.conf:1
AH00014: Configuration check failed
Action 'start' failed.
The Apache error log may have more information.
```
Ceci est donc notre premier problèm a regler.

Ensuite il semble que le stagiaire et également mis les mains dans le serveur SOA intere, en effet lors d'un ping vers `www.woodytoys.lab`
```bash
root@directeur:/# ping www.woodytoys.lab
PING www.woodytoys.lab (192.168.0.7) 56(84) bytes of data.
^C
--- www.woodytoys.lab ping statistics ---
2 packets transmitted, 0 received, 100% packet loss, time 1049ms
```
Le serveur interne resous `www.woodytoys.lab` avec l'ip `192.168.0.7` ce qui n'est évidemment pas la bonne adresse, il faudra donc également jeter un coup d'oeil dnas le SOA

# Première tentative de resolution
### Serveur SOA
Nous allons commencer par verifier les fichier de configuration du SOA pour corriger l'ip du serveur web:
```bash
$ORIGIN .
$TTL 86400	; 1 day
woodytoys.lab		IN SOA	soa.woodytoys.lab. admin.woodytoys.lab. (
				2024121901 ; serial
				21600      ; refresh (6 hours)
				3600       ; retry (1 hour)
				604800     ; expire (1 week)
				86400      ; minimum (1 day)
				)
			NS	soa.woodytoys.lab.
			MX	10 mail.woodytoys.lab.
$ORIGIN woodytoys.lab.
$TTL 3600	; 1 hour
atelier			A	192.168.0.15
			DHCID	( AAABUo4ExoFSL9f7cDEbveGVbI8zDuJmNr/k6yDb7sDi
				hJw= ) ; 0 1 32
$TTL 86400	; 1 day
dhcp			A	192.168.0.1
$TTL 3600	; 1 hour
directeur		A	192.168.0.12
			DHCID	( AAABGojB/SXESBEfjzjCf03nToyMpYtxMuEEwGlPKQgy
				Zhs= ) ; 0 1 32
$TTL 86400	; 1 day
mail			A	192.168.0.5
resolver		A	192.168.0.2
soa			A	192.168.0.3
www			A	192.168.0.7
blog			CNAME	www
```
Les doutes sont donc fondée l'ip du serveur `www` as bien été modifiée, nous allons donc corriger cette erreur et passée au problème du serveur web.  
```bash
root@directeur:/# ping www.woodytoys.lab
PING www.woodytoys.lab (192.168.0.4) 56(84) bytes of data.
64 bytes from www.woodytoys.lab (192.168.0.4): icmp_seq=1 ttl=64 time=1.94 ms
64 bytes from www.woodytoys.lab (192.168.0.4): icmp_seq=2 ttl=64 time=0.240 ms

--- www.woodytoys.lab ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 0.240/1.090/1.940/0.850 ms
^Croot@directeur:/# 
```
Premier problèm régler, passons au serveur apache2.  
### Serveur `WWW`
verification des rèpertoire lié au log.
```bash
root@www:/var/log/apache2# ls
access.log  error.log  other_vhosts_access.log
```
Les répertoire de log sont bien manquant, corrigons cette erreur et tentons de reloance le serveur apache2.
```
root@www:/var/log/apache2# apache2ctl start 
AH00112: Warning: DocumentRoot [/var/www/html/www] does not exist
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
root@www:/var/log/apache2# 
```
Maintenant le serveur se plaint a propos des réperoitres contenant les pages `html`, allons verifier
```
root@www:/var/www/html# ls
index.html
```
Le stagiare a suprimé les pages web du site interne, creons le répertoire et mettons y temporariement un fichier `index.html` tout simple pour la suite de cette réparation, les dévelopeur web se chargeront de clone le github avec les pages web approprie plus tard.

```bash
root@www:/etc/apache2# apache2ctl start
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
httpd (pid 968) already running
```
Le serveur s'est maintenant lancé correctement verifions si la page interne est accessible.  
La connexion au site `http://www.woodytoys.lab` est refusé, signe d'une configuration incorrect du virtualHost ou du fichier apache2.conf
```
root@www:/etc/apache2# apache2ctl -S
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
VirtualHost configuration:
127.0.0.1:80           www.woodytoys.lab (/etc/apache2/sites-enabled/www-woodytoys-lab.conf:1)
ServerRoot: "/etc/apache2"
Main DocumentRoot: "/var/www/html"
Main ErrorLog: "/var/log/apache2/error.log"
Mutex default: dir="/var/run/apache2/" mechanism=default 
Mutex mpm-accept: using_defaults
Mutex watchdog-callback: using_defaults
PidFile: "/var/run/apache2/apache2.pid"
Define: DUMP_VHOSTS
Define: DUMP_RUN_CFG
User: name="www-data" id=33
Group: name="www-data" id=33
```
Et en effet le site n'est accessible qu'en `localhost` il faut donc corriger ça.
```<VirtualHost 127.0.0.1:80>
	# The ServerName directive sets the request scheme, hostname and port that
	# the server uses to identify itself. This is used when creating
	# redirection URLs. In the context of virtual hosts, the ServerName
	# specifies what hostname must appear in the request's Host: header to
	# match this virtual host. For the default virtual host (this file) this
	# value is not decisive as it is used as a last resort host regardless.
	# However, you must set it for any further virtual host explicitly.
	
	ServerName www.woodytoys.lab

	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html/www

	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
	# error, crit, alert, emerg.
	# It is also possible to configure the loglevel for particular
	# modules, e.g.
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/www/error.log
	CustomLog ${APACHE_LOG_DIR}/www/access.log combined

	# For most configuration files from conf-available/, which are
	# enabled or disabled at a global level, it is possible to
	# include a line for only one particular virtual host. For example the
	# following line enables the CGI configuration for this host only
	# after it has been globally disabled with "a2disconf".
	#Include conf-available/serve-cgi-bin.conf
</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```
Il y a bien une mauvaise configuration du VirtualHost, il n'écoute que sur 127.0.0.1:80, changeons sur `*:80` et continuons.  

Le site n'est toujours aps accessible, verifions sur quelle adresse écoute le serveru apache2:
```
root@www:/etc/apache2/sites-available# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 127.0.0.1:80            0.0.0.0:*               LISTEN      968/apache2
```
Nous avons un autre problème, le serveru n'écoute que sur 127.0.0.1, allons donc vérifier le fichier `ports.conf`
```bash
root@www:/etc/apache2# cat ports.conf 
# If you just change the port or add more ports here, you will likely also
# have to change the VirtualHost statement in
# /etc/apache2/sites-enabled/000-default.conf

Listen 127.0.0.1:80

<IfModule ssl_module>
	Listen 443
</IfModule>

<IfModule mod_gnutls.c>
	Listen 443
</IfModule>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```
Le stagiaire a visiblement également mis les mains ici, corrigons vite fait ce détail
```
root@www:/etc/apache2# cat ports.conf 
# If you just change the port or add more ports here, you will likely also
# have to change the VirtualHost statement in
# /etc/apache2/sites-enabled/000-default.conf

Listen 127.0.0.1:80

<IfModule ssl_module>
	Listen 443
</IfModule>

<IfModule mod_gnutls.c>
	Listen 443
</IfModule>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```
Maintenant le site est accessible, checkons que l'url raccourci marche également.  
L'url raccourci ne marche pas, apres vérification ping vers `www` ne marche pas non plus, utilisons wireshark pour regarder ce qui se passe
![ws1](https://github.com/linadu2/Troubleshooting-gns3/blob/main/ws1%20avance.png)
Au vu de cette trace le resolveur semble avoir un problème de configuration du serveur `dhcp` plus précisement l"option domain-name qui permet la resolution des short url  
```
cat: dhcpd.C: No such file or directory
root@dhcp:/etc/dhcp# cat dhcpd.conf 
ddns-updates on;
ddns-update-style standard;

authoritative;
default-lease-time 7200;
max-lease-time 7200;


key "rndc-key" {
	algorithm hmac-sha256;
	secret "C2iUJY6V+KEtyGYPcvUfK635OjTXrc00ZXtFDEA1y30=";
};


zone woodytoys.lab. {
          primary 192.168.0.3;
          key rndc-key;
}
zone 0.168.192.in-addr.arpa.{
       primary 192.168.0.3;
       key rndc-key;
}

subnet 192.168.0.0 netmask 255.255.255.0 {
	option routers 192.168.0.254;
	option subnet-mask 255.255.255.0;
	range 192.168.0.10 192.168.0.100;
        option domain-name "woodytoys.tab";
	option domain-name-servers 192.168.0.2;
}
```
et comme prévue la directive `domain-name` a été modifié, il faut corriger cela également.  
Maintenant les ping vers `www` marche et le site est accessible via le short url, mission accomplie
```
root@directeur:/# links http://www              

                                                                                
   WWW                                                                          
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
OK
```