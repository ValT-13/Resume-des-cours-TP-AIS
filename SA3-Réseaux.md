# Dossier de Cours : Saison A3 - Réseaux Informatiques

---

## 1. Introduction et Bases de la Communication
### Les fondamentaux
[cite_start]Toute communication nécessite trois éléments : une **source** (expéditeur), une **destination** (destinataire) et un **canal** (support de transmission)[cite: 19]. [cite_start]Les échanges sont régis par des **protocoles**, qui définissent les règles, la langue et la vitesse de transmission[cite: 20].

### Types de transmission
* [cite_start]**Simplex :** Communication à sens unique (ex: radio)[cite: 21].
* [cite_start]**Half-Duplex :** Communication bidirectionnelle mais pas simultanée (ex: talkie-walkie)[cite: 21].
* [cite_start]**Full-Duplex :** Communication bidirectionnelle simultanée (ex: téléphone)[cite: 21].

### Architectures réseau
* [cite_start]**Client/Serveur :** Un serveur fournit un service (ex: page web) consommé par un client[cite: 22].
* **Pair-à-pair (P2P) :** Chaque machine est à la fois client et serveur. [cite_start]Pas de gestion centralisée[cite: 22].

---

## 2. Matériel et équipements (Couche 1 & 2)
### Le Serveur
[cite_start]Désigne soit un ordinateur (**Hardware**) souvent au format "rack" 19 pouces, soit un logiciel (**Software**) dont le but est de rendre un service (Web, Fichiers, Impression, Annuaire)[cite: 23, 24].

### Ethernet et Connectique
* [cite_start]**Protocoles :** 10BASE-T (10 Mb/s), Fast Ethernet (100 Mb/s), Gigabit Ethernet (1 Gb/s)[cite: 25].
* **Câblage :** Utilisation de connecteurs RJ45. [cite_start]L'**Auto MDI-X** permet aux cartes modernes de s'adapter automatiquement aux câbles droits ou croisés[cite: 26].

### Hub vs Switch
* **Hub (Concentrateur) :** Renvoie les données reçues sur un port vers **tous** les autres ports. [cite_start]Très inefficace[cite: 27].
* [cite_start]**Switch (Commutateur) :** Analyse l'adresse MAC de destination et envoie les données **uniquement** au port concerné grâce à sa **table d'adresses MAC**[cite: 27, 28].

---

## 3. Adressage Physique et Logique
### L'Adresse MAC (Couche 2)
* [cite_start]Identifiant physique unique stocké dans la carte réseau[cite: 29].
* [cite_start]Composée de **6 octets** (48 bits) écrits en hexadécimal (ex: `24:4B:FE:DE:96:80`)[cite: 29].
* [cite_start]Les 3 premiers octets identifient le fabricant (attribués par l'IEEE)[cite: 29].

### Le Protocole ARP (Address Resolution Protocol)
[cite_start]Permet de déterminer l'**adresse MAC** d'une machine à partir de son **adresse IPv4**[cite: 30].
* [cite_start]**Fonctionnement :** Envoi d'une requête en **broadcast** ("Qui a l'IP X.X.X.X ?")[cite: 30].
* [cite_start]**Sécurité :** L'**ARP Poisoning** est une attaque de type "Man-in-the-middle" où un attaquant usurpe l'identité d'une machine en envoyant de fausses réponses ARP[cite: 31].

---

## 4. Modèles de Référence (OSI & TCP/IP)
### Modèle OSI (7 couches)
[cite_start]Cadre théorique pour la normalisation des communications[cite: 32].
1. [cite_start]**Physique :** Transmission binaire (câbles, ondes)[cite: 32].
2. [cite_start]**Liaison :** Adressage physique (MAC), trames Ethernet[cite: 32].
3. [cite_start]**Réseau :** Adressage logique (IP), routage, paquets[cite: 32].
4. [cite_start]**Transport :** Connexion de bout en bout (TCP/UDP), segments[cite: 32].
5. [cite_start]**Session / 6. Présentation / 7. Application :** Gestion des données utilisateur et des applications[cite: 32].

### Modèle TCP/IP (4 couches)
[cite_start]Le modèle réel utilisé par Internet[cite: 33].
* [cite_start]**Application :** (Regroupe Application, Présentation, Session de l'OSI)[cite: 33].
* [cite_start]**Transport :** TCP (fiable, avec accusé de réception) ou UDP (rapide, sans garantie)[cite: 33].
* [cite_start]**Internet :** Gestion de l'IP[cite: 33].
* [cite_start]**Accès Réseau :** Liaison physique et MAC[cite: 33].

---

## 5. Services Réseau Automatiques
### DHCP (Dynamic Host Configuration Protocol)
[cite_start]Permet à une machine de récupérer automatiquement sa configuration réseau (IP, Masque, Passerelle, DNS)[cite: 34].
* **Processus DORA :**
    1. [cite_start]**Discover :** Le client cherche un serveur en broadcast[cite: 34].
    2. [cite_start]**Offer :** Le serveur propose une IP[cite: 34, 35].
    3. [cite_start]**Request :** Le client demande à utiliser cette IP[cite: 35].
    4. [cite_start]**Acknowledge (ACK) :** Le serveur valide et donne la durée du **bail DHCP**[cite: 35].

### Notions de Ports
[cite_start]Les numéros de ports permettent de distinguer les applications sur une même machine[cite: 36].
* [cite_start]**HTTP :** 80 / **HTTPS :** 443[cite: 36].
* [cite_start]**FTP :** 21 / **SSH :** 22 / **Telnet :** 23[cite: 36].# Dossier de Cours : Saison A3 - Réseaux (Partie 2)

---

## 6. Administration des équipements Cisco (IOS)
[cite_start]Cisco IOS est le système d'exploitation utilisé sur la majorité des équipements Cisco[cite: 17]. [cite_start]L'interface en ligne de commande (CLI) est accessible via le port **Console** (liaison série RS-232), ou à distance via **Telnet/SSH**[cite: 17].

### Modes de commande
* **Mode Utilisateur (`Switch>`) :** Consultation basique.
* **Mode Privilégié (`Switch#`) :** Pour voir la configuration. [cite_start]Accès via la commande `enable`[cite: 17].
* **Mode Configuration Globale (`Switch(config)#`) :** Pour modifier les paramètres. [cite_start]Accès via `configure terminal` (ou `conf t`)[cite: 17].

### Commandes de base et sécurité
* [cite_start]`hostname [NOM]` : Donne un nom à l'équipement[cite: 17].
* [cite_start]`enable secret [MOT_DE_PASSE]` : Sécurise l'accès au mode privilégié[cite: 17].
* [cite_start]`service password-encryption` : Chiffre les mots de passe dans le fichier de configuration[cite: 17].
* [cite_start]`no ip domain-lookup` : Désactive la recherche DNS inutile en cas de faute de frappe[cite: 17].
* [cite_start]**Raccourci :** `Ctrl+Shift+6` pour interrompre une recherche DNS ou une commande en cours[cite: 17].

---

## 7. Routage et Interconnexion (Couche 3)
[cite_start]Le routeur permet de faire communiquer des réseaux différents en faisant transiter des paquets d'une interface à une autre[cite: 19].

### Concepts clés
* [cite_start]**Passerelle par défaut (Default Gateway) :** Adresse IP du routeur vers laquelle une machine envoie le trafic destiné à un autre réseau[cite: 19].
* [cite_start]**Table de routage :** Base de données utilisée par le routeur pour déterminer le meilleur chemin vers une destination[cite: 19].
* [cite_start]**NAT (Network Address Translation) :** Permet à plusieurs machines d'un réseau privé d'utiliser une seule adresse IP publique pour accéder à Internet[cite: 21].
* [cite_start]**Redirection de port (Port Forwarding) :** Ouvre un "trou" dans le pare-feu pour diriger un trafic externe spécifique vers une machine interne[cite: 21].

---

## 8. VLANs et Commutation Avancée
### VLAN (Virtual LAN)
[cite_start]Réseau local virtuel permettant de cloisonner logiquement des flux sur un même switch physique pour plus de sécurité et de performance[cite: 22].
* [cite_start]**Segmentation :** Réduit les domaines de diffusion (broadcast)[cite: 22].
* [cite_start]**QoS (Qualité de Service) :** Permet de prioriser certains trafics, comme la voix (VoIP)[cite: 22].

### Commandes VLAN (Cisco)
* [cite_start]`vlan [ID]` : Crée un VLAN[cite: 23].
* [cite_start]`name [NOM]` : Nomme le VLAN[cite: 23].
* [cite_start]`switchport mode access` / `switchport access vlan [ID]` : Assigne un port à un VLAN[cite: 23].
* [cite_start]**Trunking :** Permet de faire passer plusieurs VLANs sur un seul câble entre deux switchs (protocole **802.1Q** ou `dot1q`)[cite: 23].

### Switch de Niveau 3
[cite_start]Certains switchs peuvent effectuer du **routage inter-VLAN** sans avoir besoin d'un routeur externe[cite: 23].
* [cite_start]Commande pour activer le routage : `ip routing`[cite: 23].

---

## 9. Sécurité et Services Réseau
### Protocoles d'administration
* [cite_start]**Telnet :** Obsolète car les données circulent en clair (Port 23)[cite: 20].
* [cite_start]**SSH :** À privilégier, chiffre toutes les communications (Port 22)[cite: 20].

### Sécurisation des accès
* **Filtrage MAC :** Contrôle d'accès basé sur l'adresse physique. [cite_start]Inconvénient : facile à falsifier[cite: 26].
* [cite_start]**Portail Captif :** Force l'affichage d'une page d'authentification avant d'autoriser l'accès au réseau (courant en WiFi public)[cite: 26].
* [cite_start]**Proxy :** Intermédiaire (couche 7) pour le cache, le filtrage de sites ou la journalisation (ex: Squid sur pfSense)[cite: 25].

### WiFi (802.11)
[cite_start]Ensemble de protocoles de communication sans fil par ondes radio[cite: 24].
* **Sécurité :**
    * [cite_start]**WEP :** Obsolète et facile à pirater[cite: 24].
    * [cite_start]**WPA2 / WPA3 :** Normes actuelles sécurisées[cite: 24].
* [cite_start]**Législation :** Fournir un accès WiFi public impose des obligations légales de conservation des logs[cite: 24].