Hausman Pierre-Alexandre 2TL1
Devis Xavier 2TM1
08-12-24
# Rapport d'analyse du serveur apache2
Suite à une maintenance d'un stagiaire peu doué, la page d'index (http://www.woodytoys.lab) n'est pas renvoyée par le serveur
```bash
                                                                  404 Not Found 
                                   Not Found                                    
                                                                                
   The requested URL was not found on this server.                              
```

# Identification du problème
Après vérification, la page `index.html` existe toujours et est accessible en l’appelant explicitement :

```bash
root@directeur:/# links http://www.woodytoys.lab/index.html








                                                                                
                                      WWW                                       
                                                                                
   Bienvenue!                                                                   
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
OK                                                                             
```

Le stagiaire n'a donc pas supprimé la page d'accueil du site, le site http://blog.woodytoys.lab/ étant accessible, le problème doit résider dans la configuration du VirtualHost du serveur www

```bash
root@directeur:/# links http://blog.woodytoys.lab







                                                                                
                                      Blog                                      
                                                                                
   Bienvenue!                                                                   
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
OK
```
Au vu des symptômes susmentionnés, le problème doit se situer dans la configuration du VirtualHost du serveur www

  ---  

# Résolution du problème
En effet, le problème se situe bien dans la configuration du DirectoryIndex du serveur www
```bash
<VirtualHost *:80>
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
	DirectoryIndex home.html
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
La page home.html n'existant pas, il est normal d'avoir une erreur au chargement de la page par défaut

# Proposition de solution
Renommer le fichier `index.html` en `home.html` ou changer le DirtectoryIndex pour renvoyer le fichier `index.html`
```bash
root@directeur:/# links http://www.woodytoys.lab





                                                                                
                                      WWW                                       
                                                                                
   Bienvenue!                                                                   
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
                                                                                
OK  
```
Le problème est résolu et pour éviter des erreurs similaires dans le futur, je propose de ne plus laisser les stagiaires toucher au serveur de prod et d'appliquer des tests unitaires après toute modification effectuée par un stagiaire