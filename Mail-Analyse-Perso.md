# Analyse d'un envoie et reception de mail

  ---  

## **1. Schéma explicatif de l'échange de mail**

![Illustration envoie mail](https://github.com/linadu2/Troubleshooting-gns3/blob/main/Mail.png)
> Crédits : https://vvandenschrieck.github.io/syllabus-admin-I/img/mail/Mail.png

### **Processus illustré**
Le schéma montre les étapes nécessaires pour l'envoi et la réception d'un e-mail :
1. **Alice (alice@a.net)** utilise le protocole **SMTP** pour envoyer un e-mail destiné à **Bob (bob@b.net)**.
2. Le serveur de mail (MX) d'Alice interroge le **DNS** pour résoudre le domaine **b.net** et trouver le serveur MX responsable.
3. Le serveur MX d'Alice transmet l'e-mail via **SMTP** au serveur MX de **b.net**.
4. Le serveur MX de Bob dépose l'e-mail dans la **mailbox** de Bob.
5. Bob utilise un client de messagerie pour consulter ses e-mails via le protocole **IMAP**.

---

## **2. Traces Wireshark pour SMTP (envoi de mail)**

![Trace SMTP](https://github.com/linadu2/Troubleshooting-gns3/blob/main/wireshark%20smtp.png)

### **Extraits clés des échanges SMTP :**
La capture montre les étapes de la communication SMTP entre **192.168.10.11** (client) et **192.168.10.5** (serveur SMTP) :
1. **Handshake TCP**  
   - SYN, SYN-ACK et ACK pour établir la connexion TCP (ligne 1-3).

2. **Établissement de la session SMTP**  
   - Le serveur répond avec un message **"220 mail.woodytoys.lab"** (ligne 5).
   - Le client envoie **HELO** pour initier la session (ligne 7).
   - Le serveur confirme avec **"250 OK"**.

3. **Envoi du mail**  
   - **MAIL FROM** : Identification de l'expéditeur (ligne 9).  
   - **RCPT TO** : Identification du destinataire (ligne 11).  
   - **DATA** : Transmission du contenu de l'e-mail (ligne 15-17).  
   - Le serveur répond avec **"250 2.0.0 OK"** après réception (ligne 23).

4. **Fermeture de la connexion SMTP**  
   - Le client envoie **QUIT** pour terminer la session SMTP (ligne 26-29).

5. **Fermeture de la connexion TCP**
   - Le serveur ferme la connexion tcp avec le flag **FIN** (ligne 30-33)

---

## **3. Traces Wireshark pour IMAP (consultation de mail)**

![Trace IMAP](https://github.com/linadu2/Troubleshooting-gns3/blob/main/wiresahrk%20imap.png)
> Crédits : https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/imap.cap  


Cette image ne représente qu'une partie de la communication, celle-ci étant trop grande pour rentre sur mon écran

### **Extraits clés des échanges IMAP :**
La capture montre la consultation d'e-mails via IMAP entre **131.151.37.122** (client) et **131.151.37.21** (serveur IMAP) :
1. **Handshake TCP**  
   - SYN, SYN-ACK, et ACK pour établir la connexion.

2. **Authentification et sélection de la boîte de réception**  
   - Le client envoie des commandes **LOGIN** et **SELECT INBOX** (ligne 6-9).

3. **Récupération des e-mails**  
   - Le client utilise la commande **FETCH** pour récupérer les en-têtes et contenus des e-mails.  
   - Les réponses incluent les sujets, expéditeurs et contenus (texte/plain).

4. **Maintien et fermeture de la session**  
   - Le client envoie des **NOOP** pour maintenir la connexion active.  
   - La session se termine avec la commande **CLOSE**.

5. **Fermeture de la connexion TCP**
   - Le serveur ferme la connexion tcp avec le flag **FIN**.

---

## **4. Conclusion**

- Le **schéma** illustre clairement les services nécessaires (**DNS**, **SMTP**, **IMAP**) pour le fonctionnement du mail.  
- Les **traces Wireshark** détaillent l'envoi via **SMTP** et la consultation via **IMAP** avec des échanges protocolaires bien expliqués.  
- Les étapes principales (établissement de connexion, transfert de données, fermeture de session) sont visibles dans les captures.
