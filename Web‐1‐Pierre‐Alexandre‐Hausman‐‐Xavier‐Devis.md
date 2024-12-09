Hausman Pierre-Alexandre 2TL1  
Devis Xavier 2TM1  

06-12-24  

# Rapport troubleshooting

  ---  

# Identification du problème
le site `www.woodytoys.lab` est accessible  
mais le site `blog.woodytoys.lab` renvoie vers le site `www.woodytoys.lab`.

  ---  

# Collecte des symptomes
analyse d'une trace wireshark:
![trace wireshark](https://github.com/linadu2/Troubleshooting-gns3/blob/main/wireshark-web-1.png)
> on ne voit aucune erreur au niveau de la trace, le dns renvoie bien vers le bon serveur contenant `blog.woodytoys.lab`.
 Le problème semble être uniquement dans la configuration du serveur web  

la commande `netstat -nltpu` sur le serveur www:
```bash
root@www:/etc/apache2/sites-enabled# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp6       0      0 :::8000                 :::*                    LISTEN      1004/apache2        
tcp6       0      0 :::80                   :::*                    LISTEN      1004/apache2        
```
> on constate que le serveur apache écoute sur les 2 ports : 80 et 8000. C'est étrange.  

Vérification de l'état du serveur avec la commande `apache2ctl -S`:
```bash
root@www:/etc/apache2/sites-available# apache2ctl -S
VirtualHost configuration:
*:8000                 blog.woodytoys.lab (/etc/apache2/sites-enabled/blog-woodytoys-lab.conf:1)
*:80                   www.woodytoys.lab (/etc/apache2/sites-enabled/www-woodytoys-lab.conf:1)
ServerRoot: "/etc/apache2"
Main DocumentRoot: "/var/www/html"
Main ErrorLog: "/var/log/apache2/error.log"
Mutex watchdog-callback: using_defaults
Mutex default: dir="/var/run/apache2/" mechanism=default 
Mutex mpm-accept: using_defaults
PidFile: "/var/run/apache2/apache2.pid"
Define: DUMP_VHOSTS
Define: DUMP_RUN_CFG
User: name="www-data" id=33
Group: name="www-data" id=33
root@www:/etc/apache2/sites-available# 
```
> on constate bien que le serveur blog écoute sur le port 8000 et non le port 80.  

tester la connexion sur le port 8000:
```bash
root@directeur:/# links http://www.woodytoys.lab:8000

                                                                                
                                      Blog                                      
                                                                                
   Bienvenue!                                                                   
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
OK                                                                             
```
> le site blog est affiché, le virtualHost du serveur blog est donc bien configuré sur le port 8000 et non le port 80, il ne semble pas y avoir d'autre erreur avec sa configuration    

  ---  

# Description du problème 
le problème devrait se trouver dans la configuration du VirtualHost du server blog
verification du port du VirtualHost de serveur blog:
```bash
root@www:/etc/apache2/sites-enabled# cat blog-woodytoys-lab.conf 
<VirtualHost *:8000>
	# The ServerName directive sets the request scheme, hostname and port that
	# the server uses to identify itself. This is used when creating
	# redirection URLs. In the context of virtual hosts, the ServerName
	# specifies what hostname must appear in the request's Host: header to
	# match this virtual host. For the default virtual host (this file) this
	# value is not decisive as it is used as a last resort host regardless.
	# However, you must set it for any further virtual host explicitly.
	
	ServerName blog.woodytoys.lab

	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html/blog/

	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
	# error, crit, alert, emerg.
	# It is also possible to configure the loglevel for particular
	# modules, e.g.
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/blog/error.log
	CustomLog ${APACHE_LOG_DIR}/blog/access.log combined

	# For most configuration files from conf-available/, which are
	# enabled or disabled at a global level, it is possible to
	# include a line for only one particular virtual host. For example the
	# following line enables the CGI configuration for this host only
	# after it has been globally disabled with "a2disconf".
	#Include conf-available/serve-cgi-bin.conf
</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```
> en effet, le serveur blog est configuré sur le mauvais port.
  Il devrait etre sur le port 80.

  ---  

# Proposition du solution
Correction du port du serveur blog de 8000 vers 80

```bash
root@directeur:/# links http://blog.woodytoys.lab

                                                                                
                                      Blog                                      
                                                                                
   Bienvenue!                                                                   
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
OK
root@directeur:/# links http://www.woodytoys.lab

                                                                                
                                      WWW                                       
                                                                                
   Bienvenue!                                                                   
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
OK
```
> le problème est résolu, les 2 page sont accessible sans problème désormais.


