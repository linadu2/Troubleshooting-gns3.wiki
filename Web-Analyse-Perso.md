# Analyse d'une trace HTTP1.1  
Voici la trace que je vais analyser, cette trace représente la communication pour récuperé des assets d'un server local sur le port 8123
![Capture http1.1](https://github.com/linadu2/Troubleshooting-gns3/blob/main/Capture%20http1.png)

### **1. Établissement de la connexion TCP (3-Way Handshake)**

Le protocole HTTP repose sur TCP pour garantir une communication fiable entre client et serveur. La connexion TCP suit le processus **3-Way Handshake** :

- **Étape 1 (SYN)** :
   - Ligne 1 :  
     `192.168.0.36 → 192.168.0.102`, **SYN**  
     → Le client initie la connexion en envoyant un segment TCP avec le drapeau **SYN** activé.  
     - Paramètres : `Seq=0, Win=64240` (numéro de séquence initial, fenêtre).  

- **Étape 2 (SYN-ACK)** :
   - Ligne 2 :  
     `192.168.0.102 → 192.168.0.36`, **SYN, ACK**  
     → Le serveur répond avec **SYN** pour confirmer sa volonté de connexion et **ACK** pour accuser réception du SYN client.  
     - Paramètres : `Seq=0, Ack=1`.  

- **Étape 3 (ACK)** :
   - Ligne 3 :  
     `192.168.0.36 → 192.168.0.102`, **ACK**  
     → Le client envoie un accusé de réception final (**ACK**) pour établir la connexion.  
     - Paramètres : `Seq=1, Ack=1`.  

---

### **2. Envoi de la requête HTTP GET**

Après l’établissement de la connexion TCP, le client envoie une requête HTTP **GET** pour demander une ressource au serveur(le css pour la page).

- **Requête GET** :
   - Ligne 4 :  
     `192.168.0.36 → 192.168.0.102`, **HTTP**  
     → Requête GET pour récupérer `/local/asset_server/css/style.css`.  
     - Paramètres :  
       - Méthode HTTP : **GET**  
       - Ressource demandée : `/local/asset_server/css/style.css`  
       - Version HTTP : `HTTP/1.1`  
     - Longueur totale des données TCP : **424 octets**  

---

### **3. Réponse du serveur HTTP**

Le serveur répond à la requête avec un statut HTTP et les données demandées.

- **Réponse HTTP 200 OK (style.css)** :
   - Ligne 8 :  
     `192.168.0.102 → 192.168.0.36`, **HTTP/1.1 200 OK**  
     → Le serveur répond avec un statut **200 OK**, indiquant que la requête a réussi.  
     - Contenu renvoyé : Le fichier CSS (indiqué par le texte `(text/css)`).  
     - Longueur totale des données TCP : **208 octets**  

---

### **4. Envoi d’une autre requête HTTP**

Une deuxième requête HTTP GET est faite pour récupérer une autre ressource(l'image de fond de la page).

- **Requête GET (img/carbon.gif)** :
   - Ligne 10 :  
     `192.168.0.36 → 192.168.0.102`, **HTTP**  
     → Requête GET pour récupérer `/local/asset_server/img/carbon.gif`.  
     - Paramètres :  
       - Méthode HTTP : **GET**  
       - Ressource : `/local/asset_server/img/carbon.gif`  
       - Version : `HTTP/1.1`  
     - Longueur totale des données TCP : **442 octets**  

- **Réponse HTTP 200 OK (img/carbon.gif)** :
   - Ligne 12 :  
     `192.168.0.102 → 192.168.0.36`, **HTTP/1.1 200 OK**  
     → Le serveur répond avec un statut **200 OK**.  
     - Contenu : Image `carbon.gif` renvoyée avec succès.  
     - Longueur totale des données TCP : **407 octets**  

---

### **5. Fermeture de la connexion TCP**

Après avoir transféré les données, les parties peuvent fermer la connexion TCP.

- **Segments ACK** (pour confirmer la fin de transmission) :
   - Ligne 13-14 :  
     → Échange de segments TCP **ACK** pour finaliser la communication.  

---

### **Résumé des étapes du protocole HTTP 1.1 observées dans cette trace :**

1. **Établissement de la connexion TCP** via un **3-Way Handshake** : SYN → SYN-ACK → ACK.  
2. **Requête HTTP GET** : Le client demande une ressource (ex. style.css, carbon.gif).  
3. **Réponse HTTP 200 OK** : Le serveur répond avec un statut 200 et envoie les données demandées.  
4. **Fermeture de la connexion TCP** : Après l’échange des données, la connexion est terminée proprement.  

---

### **Éléments clés du protocole HTTP dans cette trace :**

1. **Méthode HTTP** : `GET` (pour demander des ressources).  
2. **Ressource demandée** : `/local/asset_server/css/style.css` et `/local/asset_server/img/carbon.gif`.  
3. **Version HTTP** : `HTTP/1.1`.  
4. **Statut HTTP** : `200 OK` (succès de la requête).  
5. **Type de contenu** : CSS (`text/css`), image (`img`).  
6. **Taille des paquets** : Les longueurs des segments TCP sont visibles pour chaque échange.  

Ainsi, cette trace illustre parfaitement un échange HTTP/1.1 typique, depuis la connexion TCP jusqu’à la récupération des ressources demandées.  

  ---  

# Analyse d'une trace HTTP2
Cette trace provient du wiki wireshark, c'est l'exemple pour illustrer le protocole http2 (https://wiki.wireshark.org/http2)
![trace http2](https://github.com/linadu2/Troubleshooting-gns3/blob/main/Capture%20http2.png)

### **1. Demande d'un ressources au serveur**  

le client demande une ressources au serveur en utilisant le protocole http1.1