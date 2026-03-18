# Dossier de Cours : Saison C3 - Sécurité Système et Réseau

---

## 1. Gouvernance et Fondamentaux
La sécurité n'est pas qu'une affaire de pare-feu ; elle commence par des règles et une stratégie de défense globale.

### Les Piliers (CIA / DIC)
* **Disponibilité (Availability) :** Le système doit fonctionner sans interruption.
* **Intégrité (Integrity) :** La donnée ne doit pas être modifiée illégalement.
* **Confidentialité (Confidentiality) :** Seules les personnes autorisées ont accès.

### Modèle PDR (Prevent, Detect, Respond)
1.  **Prévenir :** Murs, serrures, pare-feux (limiter les chances d'intrusion).
2.  **Détecter :** Caméras, alarmes, logs (savoir qu'une intrusion a lieu).
3.  **Répondre :** Équipes d'intervention, PRA/PCA (arrêter l'attaque et restaurer).

---

## 2. Attaques et Sécurisation de la Couche 2 (Liaison)
La couche 2 est souvent la moins protégée, car on considère le réseau local comme "sûr". C'est une erreur.

### ARP Poisoning / Spoofing
* **Principe :** L'attaquant envoie de fausses réponses ARP pour associer son adresse MAC à l'adresse IP de la passerelle (le routeur).
* **Conséquence :** Attaque de l'homme du milieu (Man-in-the-Middle) permettant d'espionner ou de modifier tout le trafic.
* **Protection :** Dynamic ARP Inspection (DAI) sur les switches, utilisation de HTTPS/VPN.

### VLAN Hopping
* **Switch Spoofing :** Exploite le protocole DTP (Dynamic Trunking Protocol) pour forcer un port en mode "Trunk" et accéder à tous les VLANs.
* **Double Tagging :** Ajout de deux balises 802.1Q pour sortir de son VLAN via le VLAN natif.
* **Protection :** * `switchport mode access` (forcer le mode accès).
    * `switchport nonegotiate` (désactiver DTP).
    * Changer le VLAN natif par défaut (ne pas utiliser le VLAN 1).
    * Éteindre les ports inutilisés (`shutdown`).

---

## 3. Sécurité Périmétrique : La DMZ
La **Zone Démilitarisée (DMZ)** est un sous-réseau isolé qui contient les serveurs exposés à Internet (Web, Mail, VPN).

### Principe du "Deny by Default"
* Toute communication est interdite par défaut.
* On n'ouvre que le strict nécessaire (ex: Port 443 vers le serveur Web).
* **Flux critiques :** Un serveur en DMZ ne doit jamais pouvoir initier une connexion vers le LAN interne, sauf cas très spécifique (ex: port SQL précis vers la DB).

---

## 4. Sécurité Sans-Fil (WiFi)
L'évolution des protocoles de chiffrement :
* **WEP :** Obsolète, cassable en quelques minutes.
* **WPA / WPA2 :** Standard actuel, vulnérable aux attaques par dictionnaire si le mot de passe est faible.
* **WPA3 :** Protection renforcée contre le brute-force et chiffrement individualisé sur les réseaux publics.
* **Cadre légal :** En France (Art. 323-1 du Code Pénal), l'accès frauduleux ou le maintien dans un système est passible de 2 ans de prison et 60 000€ d'amende.

---

## 5. Surveillance Avancée : SOC et SIEM
Parce que la prévention ne suffit pas, il faut être capable de détecter les intrusions en temps réel.

### Les acronymes de la défense
* **SOC (Security Operations Center) :** Le centre de commandement (les humains et les processus).
* **SIEM (Security Information and Event Management) :** L'outil qui centralise et analyse les logs de toute l'infra (ex: Wazuh, Splunk, ELK).
* **CTI (Cyber Threat Intelligence) :** Base de données des menaces connues (IP de hackers, signatures de malwares).
* **EDR / XDR (Endpoint/Extended Detection and Response) :** Antivirus intelligent installé sur les postes qui détecte des comportements suspects et bloque l'attaque automatiquement.

### Équipes de réponse
* **CSIRT / CERT :** Équipes spécialisées qui interviennent pour analyser et résoudre un incident de sécurité majeur.

---

## 6. Pare-feu Linux : Netfilter et Iptables
Netfilter est le moteur de filtrage intégré au noyau Linux. On le manipule via des outils comme `iptables` ou `nftables`.

### Concepts Clés
* **Les Tables :** `filter` (par défaut), `nat` (pour le routage), `mangle` (modification de paquets).
* **Les Chaînes :** * `INPUT` : Trafic entrant vers le serveur.
    * `OUTPUT` : Trafic sortant du serveur.
    * `FORWARD` : Trafic traversant le serveur (mode routeur).
* **Les Actions (Targets) :** `ACCEPT`, `DROP` (rejette silencieusement), `REJECT` (répond avec une erreur).

### Commandes utiles
* `iptables -L -v -n` : Liste les règles avec détails.
* `iptables -A INPUT -p tcp --dport 22 -j ACCEPT` : Autorise le SSH.
* `iptables -P INPUT DROP` : Définit la politique par défaut à "Tout bloquer" (**White Listing**).
* **Astuce de survie :** Toujours garder une session console ouverte ou utiliser un script qui vide les règles après 5 min lors de tests pour éviter de s'auto-bannir.

---

## 7. Authentification Forte et SSH Hardening
SSH est la cible n°1 des bots. Sécuriser cet accès est la base du métier.

### SSH Hardening (Fichier `/etc/ssh/sshd_config`)
* `PermitRootLogin no` : Interdire la connexion directe en root.
* `PasswordAuthentication no` : Désactiver les mots de passe (force l'usage des clés).
* `Port [UN_AUTRE_PORT]` : Changer le port 22 pour éviter le bruit des scans automatiques.
* `AllowUsers [NOM]` : Limiter l'accès à certains comptes précis.

### Authentification par Clés
1. `ssh-keygen -t ed25519` : Génère une paire de clés robuste.
2. `ssh-copy-id user@serveur` : Envoie la clé publique sur le serveur.
3. Restreindre une clé : Dans `authorized_keys`, on peut préfixer par `command="..."` pour limiter l'utilisateur à une seule action (ex: rsync).

---

## 8. PAM (Pluggable Authentication Modules)
PAM est une brique invisible qui centralise l'authentification de tous les services (SSH, sudo, login) sur Linux.

### Les 4 types de modules
1. **auth** : Vérifie l'identité (Mot de passe, MFA).
2. **account** : Vérifie les conditions (Le compte est-il expiré ? Est-ce l'heure autorisée ?).
3. **password** : Gère le changement de mot de passe (Complexité).
4. **session** : Gère l'ouverture/fermeture (Logs, montage de dossiers).

### Commande de secours
* `faillock --user [nom]` : Voir les tentatives infructueuses.
* `faillock --user [nom] --reset` : Déverrouiller un compte bloqué par PAM après trop d'échecs.

---

## 9. Détection et Réaction : Fail2Ban et Port-Knocking
### Fail2Ban
Analyse les logs en temps réel et bannit les IP suspectes via le pare-feu.
* **Jail** : Association d'un filtre (quoi chercher) et d'une action (combien de temps bannir).
* `fail2ban-client status sshd` : Vérifier l'état et les IP bannies.

### Port-Knocking
Consiste à laisser les ports (comme le 22) fermés. Ils ne s'ouvrent que si l'on envoie une séquence de paquets précise sur d'autres ports cachés (un "code secret" réseau).

---

## 10. IDS et IPS : Suricata & Wazuh
* **IDS (Intrusion Detection System)** : La caméra de surveillance (Alerte).
* **IPS (Intrusion Prevention System)** : Le vigile (Alerte + Bloque).

### Outils
* **Suricata (NIDS)** : Analyse le trafic réseau pour détecter des signatures d'attaques connues.
* **Wazuh (HIDS)** : Installé sur l'hôte, il surveille l'intégrité des fichiers (FIM), les logs système et les configurations (SCA).

---

## 11. Reverse Proxy, Load Balancing et HTTPS
### Concepts
* **Reverse Proxy (Nginx/Apache)** : Point d'entrée unique. Il cache l'IP des serveurs réels et gère la **terminaison TLS** (le certificat HTTPS est ici).
* **Load Balancer (HAProxy)** : Répartit la charge entre plusieurs serveurs pour garantir la haute disponibilité.
* **HTTPS/TLS** : Assure la confidentialité et l'intégrité des échanges (Port 443).

### Diagnostic
* `ss -tlnp | grep ':80\|:443'` : Vérifier quel service écoute sur les ports web.
* Erreur **502 Bad Gateway** : Le proxy fonctionne mais le serveur derrière (Backend) est éteint ou inaccessible.

---

## 12. IAM et SSO : Keycloak
Le **SSO (Single Sign-On)** permet à un utilisateur de ne se connecter qu'une seule fois pour accéder à toutes ses applications.

* **Keycloak** : Solution d'Identity & Access Management (IAM) open-source.
* **Protocoles** : OIDC (OpenID Connect) et SAML.
* **Avantage** : Centralise la politique de mots de passe et le MFA (Multi-Factor Authentication) pour toute l'entreprise.

---

## 13. Protection Web : WAF et Anti-DDoS
### WAF (Web Application Firewall)
Filtre le trafic HTTP au niveau applicatif (Couche 7).
* Protège contre le **Top 10 OWASP** : Injections SQL, XSS (Cross-Site Scripting), etc.
* Outil : **ModSecurity**.

### Anti-DDoS et Rate-Limiting
* **SynFlood** : Attaque qui sature la table de connexions TCP. 
    * *Protection* : Activer les **SYN Cookies** (`sysctl -w net.ipv4.tcp_syncookies=1`).
* **Rate-Limiting** : Limite le nombre de requêtes par seconde par IP pour éviter qu'un seul utilisateur ne sature le serveur.
* **Burst** : Autorise des petits pics légitimes de trafic tout en bloquant les attaques massives.