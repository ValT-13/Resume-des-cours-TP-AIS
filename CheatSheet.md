# 🛠️ Cheat Sheet : Administrateur Système et Réseau
> **Résumé des commandes et concepts critiques pour l'examen.**

---

## 📡 1. Réseau & Diagnostic (A3 / C5)
| Action | Windows (CMD/PS) | Linux (Terminal) |
| :--- | :--- | :--- |
| **Voir l'IP** | `ipconfig /all` | `ip a` ou `ip addr` |
| **Tester la connectivité** | `ping [IP/Nom]` | `ping [IP/Nom]` |
| **Tracer la route** | `tracert [IP]` | `traceroute [IP]` |
| **Table ARP** | `arp -a` | `ip neigh` ou `arp -a` |
| **Ports ouverts** | `netstat -ano` | `ss -tlnp` |

**Nmap (Le couteau suisse) :**
* `nmap -sV [IP]` : Détecte les versions des services.
* `nmap -p- [IP]` : Scanne les 65535 ports.
* `nmap -A [IP]` : Scan agressif (OS, scripts, traceroute).
* `nmap --script=vuln [IP]` : Cherche les vulnérabilités connues.

---

## 🐧 2. Linux : Administration & Sécurité (A5 / C3)
**Gestion du système :**
* `systemctl start/stop/restart/status [service]` : Gérer les démons.
* `journalctl -u [service] -f` : Suivre les logs d'un service en temps réel.
* `df -h` : Voir l'occupation des disques (format lisible).
* `top` ou `htop` : Monitorer les ressources (CPU/RAM).

**Permissions & SSH :**
* `chmod 600 id_rsa` : Droits restrictifs pour clé privée (obligatoire).
* `chown user:group [fichier]` : Changer le propriétaire.
* `ssh-keygen -t ed25519` : Générer une paire de clés robuste.
* `nano /etc/ssh/sshd_config` : Fichier de config pour le hardening (PermitRootLogin no).

**Sécurité active :**
* `iptables -L -n -v` : Lister les règles de filtrage.
* `fail2ban-client status sshd` : Voir les IPs bannies pour SSH.

---

## 🪟 3. Windows Server & AD (A4)
**Active Directory & GPO :**
* `gpupdate /force` : Appliquer immédiatement les nouvelles stratégies.
* `gpresult /r` : Afficher les GPO appliquées à l'utilisateur/ordinateur.
* `dcdiag` : Tester la santé du contrôleur de domaine.

**Réseau Windows :**
* `Get-DhcpServerv4Scope` : (PowerShell) Lister les étendues DHCP.
* `Resolve-DnsName [nom]` : (PowerShell) Diagnostic DNS avancé.

---

## 🐳 4. Virtualisation & Conteneurs (B1 / C4)
**Docker :**
* `docker ps -a` : Lister tous les conteneurs (actifs et éteints).
* `docker logs -f [container]` : Voir ce qui se passe dans l'appli.
* `docker system prune` : Nettoyage complet (images/volumes inutilisés).
* `docker exec -it [container] bash` : Entrer dans un conteneur.

**Proxmox (CLI) :**
* `qm list` : Liste les machines virtuelles (KVM).
* `pct list` : Liste les conteneurs système (LXC).

---

## 🛡️ 5. Méthodologie & Sécurité Globale
**Règles de l'art :**
* **Sauvegarde 3-2-1** : **3** copies, **2** supports différents, **1** copie hors-site.
* **RAID 5** : Minimum 3 disques. Capacité = $(n-1) \times taille\_disque$. Tolère 1 panne.
* **RAID 1** : Miroir. Capacité = 1 seul disque. Tolère 1 panne.
* **SLA (Disponibilité)** : 99.9% = ~9h de coupure/an | 99.99% = ~52min/an.

**Analyse de Risque :**
* **Criticité** = $Probabilité \times Impact$.
* **RTO** : Temps maximum pour relancer le service.
* **RPO** : Perte de données maximum acceptable.

---

## 🕵️ 6. Pentesting Web (C5)
* **XSS (Cross-Site Scripting)** : Injection de JavaScript côté client.
    * *Protection :* Filtrage des entrées, entête `HttpOnly`.
* **SQLi (SQL Injection)** : Manipulation de la base de données.
    * *Protection :* Requêtes préparées (Prepared Statements).
* **LFI (Local File Inclusion)** : Lecture de fichiers système (`/etc/passwd`).
    * *Protection :* Whitelist des fichiers autorisés, pas d'inclusion directe.