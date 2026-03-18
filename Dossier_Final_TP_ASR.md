# 📕 Dossier de Synthèse : Administrateur Système et Réseau
> **Parcours complet : Fondamentaux, Infrastructure, Cloud & Sécurité**

---

## 📑 Sommaire
* [Saison A : Fondamentaux & Systèmes](#saison-a)
    * [A1 - Fonctionnement, Histoire & Hardware](#a1-Fondamentaux)
    * [A2 - Support Utilisateurs & ITIL](#a2-support)
    * [A3 - Réseaux Informatiques (L2/L3)](#a3-réseaux)
    * [A4 - Environnement Windows Server](#a4-windows)
    * [A5 - Maîtrise de GNU/Linux](#a5-linux)
* [Saison B : Infrastructure & Automatisation](#saison-b)
    * [B1 - Virtualisation (VMware/Proxmox)](#b1-virtualisation)
    * [B2 - Stockage & Sauvegarde](#b2-stockage)
    * [B3 - Supervision (SNMP/Monitoring)](#b3-supervision)
    * [B4 - Scripting & Automatisation](#b4-scripting)
* [Saison C : Stratégie, Cloud & Cyber-Offensive](#saison-c)
    * [C1 - Gestion de Projet & Risques (EBIOS)](#c1-projet)
    * [C2 - Cloud Computing (IaaS/OpenStack)](#c2-cloud)
    * [C3 - Sécurité Système & Réseau (Hardening)](#c3-sécurité-avancée)
    * [C4 - Conteneurs & Orchestration (Docker)](#c4-conteneurs)
    * [C5 - Pentesting & Sécurité Web](#c5-pentesting)
* [🚀 Conclusion Générale](#conclusion)

---

<a name="saison-a"></a>
# 🟢 SAISON A : Fondamentaux & Systèmes

<a name="a1-fondamentaux"></a>
## A1. Fonctionnement, Histoire et Hardware
* **Architecture :** Modèle de Von Neumann (CPU, Mémoire, Entrées/Sorties).
* **Composants :** Carte mère (Socket, Chipset, BIOS/UEFI), Processeur (Loi de Moore), RAM vs Stockage (SSD NVMe).
* **Unités :** Bit (0/1), Octet (8 bits), distinction multiples SI ($10^3$) vs Binaires ($2^{10}$).

<a name="a2-support"></a>
## A2. Support aux Utilisateurs
* **Diagnostic :** Gestionnaire de tâches, Observateur d'événements, commandes `chkdsk`, `sfc /scannow`.
* **Réparation Boot :** Utilitaire `bootrec` (`/fixmbr`, `/fixboot`, `/rebuildbcd`).
* **Gestion de parc :** GLPI pour l'inventaire et les tickets, conformité RGPD et recyclage DEEE.

<a name="a3-réseaux"></a>
## A3. Réseaux Informatiques
* **Modèles :** OSI (7 couches) vs TCP/IP (4 couches).
* **Commutation (L2) :** Switch, Table d'adresses MAC, protocole ARP et ARP Poisoning.
* **Routage (L3) :** Routeur, Adressage IPv4, Masques, NAT et redirection de ports.
* **VLANs :** Segmentation via 802.1Q (Trunking) pour la sécurité et la QoS.

<a name="a4-windows"></a>
## A4. Windows Server & Active Directory
* **ADDS :** Structure logique (Forêt, Arbre, Domaine, OU) via protocole LDAP (389).
* **Services :** DNS (résolution), DHCP (attribution auto), Serveur de fichiers (Quotas/NTFS).
* **GPO :** Centralisation des configurations (Redirection de dossiers, sécurité, déploiement).

<a name="a5-linux"></a>
## A5. GNU/Linux
* **Système :** Arborescence `/`, permissions Unix (`chmod`, `chown`), gestionnaire de services `systemd`.
* **Administration :** Gestion des paquets (`apt`, `dnf`), élévation de privilèges (`sudo/visudo`), analyse de logs (`journalctl`, `/var/log/`).

---

<a name="saison-b"></a>
# 🟡 SAISON B : Infrastructure & Automatisation

<a name="b1-virtualisation"></a>
## B1. Virtualisation
* **Hyperviseurs :** Type 1 (Proxmox, ESXi) vs Type 2 (VMware Workstation).
* **Proxmox VE :** Basé sur Debian, mixe KVM (VM) et LXC (Conteneurs système).

<a name="b2-stockage"></a>
## B2. Stockage et Sauvegarde
* **RAID :** RAID 0 (performance), RAID 1 (sécurité), RAID 5 (parité), RAID 10.
* **Réseau :** NAS (SMB/NFS) vs SAN (iSCSI/Fibre).
* **Stratégie 3-2-1 :** 3 copies, 2 supports, 1 hors-site. RTO (temps de reprise) / RPO (perte de données).

<a name="b3-supervision"></a>
## B3. Supervision & Monitoring
* **Protocole SNMP :** Manager, Agent et MIB (OID). v2c (communauté) vs v3 (chiffré).
* **Alerting :** Seuils Warning/Critical pour une maintenance proactive.

<a name="b4-scripting"></a>
## B4. Scripting & Automatisation
* **Windows :** Batch (.bat) et PowerShell (.ps1 - orienté objet, pipeline `|`).
* **Linux :** Bash (.sh) avec Shebang `#!/bin/bash`.
* **Python :** Langage polyvalent, idéal pour les APIs et la portabilité.
* **Versioning :** Git pour l'historique local, GitHub pour le partage distant.

---

<a name="saison-c"></a>
# 🔴 SAISON C : Stratégie, Cloud & Cyber-Offensive

<a name="c1-projet"></a>
## C1. Gestion de Projet & Risques
* **Méthodes :** Cycle en V (rigide) vs Agile/Scrum (itératif, Sprints).
* **Risques :** Méthode EBIOS RM, calcul de criticité (Probabilité x Impact), PCA/PRA.

<a name="c2-cloud"></a>
## C2. Cloud Computing
* **Modèles :** IaaS (Infrastructure), PaaS (Plateforme), SaaS (Logiciel).
* **Responsabilité :** Partagée entre le provider (le Cloud) et le client (dans le Cloud).
* **Souveraineté :** Providers EU (OVHcloud, Scaleway) pour éviter le Cloud Act US.

<a name="c3-sécurité-avancée"></a>
## C3. Sécurité Système et Réseau
* **Défense :** Hardening SSH, PAM, Iptables/Nftables, Fail2Ban.
* **Périmètre :** DMZ, Reverse Proxy (Nginx), WAF (ModSecurity), IDS/IPS (Suricata/Wazuh).

<a name="c4-conteneurs"></a>
## C4. Conteneurs et Orchestration
* **Docker :** Isolation applicative via Dockerfile et Docker Compose.
* **Orchestration :** Docker Swarm pour la haute disponibilité et le passage à l'échelle.

<a name="c5-pentesting"></a>
## C5. Pentesting (Sécurité Offensive)
* **Web (OWASP) :** Failles XSS (JS), LFI (Inclusion de fichiers), SQLi (Injection base de données).
* **Réseau :** Scan Nmap agressif (`-sV`, `--script=vuln`), Metasploit, Sniffing Wireshark.
* **Post-Exploitation :** Reverse Shell, Pivoting, Escalade de privilèges (SUID, linPEAS).

---

<a name="conclusion"></a>
# 🚀 Conclusion Générale : Synthèse du Parcours

Ce cursus m'a permis d'acquérir une **vision à 360° de l'infrastructure informatique**, transformant une compréhension technique morcelée en une expertise cohérente et stratégique. 

De la base physique du hardware à la complexité de l'orchestration Cloud, j'ai intégré que l'informatique n'est pas une simple accumulation de logiciels, mais un écosystème interdépendant où la **Sécurité (Security by Design)** et l'**Automatisation** sont les piliers de la fiabilité. 

Maîtriser l'approche offensive (Pentesting) a été la clé de voûte de cette formation : savoir comment on attaque permet de concevoir des défenses réellement résilientes. Je conclus ce cursus avec une posture de **consultant capable de traduire des enjeux techniques en leviers de continuité pour l'entreprise (PCA/PRA)**, tout en restant engagé dans une démarche de veille constante.

*Ce dossier témoigne de ma capacité à piloter, sécuriser et faire évoluer les Systèmes d'Information de demain.*