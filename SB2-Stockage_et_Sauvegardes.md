# Dossier de Cours : Saison B2 - Stockage et Sauvegarde

---

## 1. Enjeux de la Sauvegarde
La sécurité informatique absolue n'existe pas. La sauvegarde est le dernier rempart contre les sinistres majeurs, notamment les **Ransomwares** (rançongiciels).
* **Règle d'or :** Ne jamais payer la rançon (aucune garantie de récupération).
* **Seule solution viable :** Restaurer les données à partir d'une sauvegarde saine et isolée.

---

## 2. Technologies de Stockage Physique (RAID)
Le RAID (Redundant Array of Independent Disks) permet de combiner plusieurs disques pour améliorer la performance et/ou la tolérance aux pannes.

### Les niveaux de RAID les plus courants
* **RAID 0 (Stripping) :** Les données sont réparties sur au moins 2 disques. 
    * *Avantage :* Très rapide. 
    * *Inconvénient :* **Aucune sécurité**. Si un disque meurt, tout est perdu.
* **RAID 1 (Mirroring) :** Les données sont copiées à l'identique sur 2 disques.
    * *Avantage :* Haute sécurité (tolère la panne d'un disque).
    * *Inconvénient :* Capacité totale divisée par deux.
* **RAID 5 (Parité répartie) :** Minimum 3 disques. Utilise un bloc de parité pour reconstruire les données d'un disque défectueux.
    * *Avantage :* Bon équilibre performance/capacité/sécurité. Tolère la panne d'un disque.
* **RAID 10 (1+0) :** Combinaison du miroir et de la répartition (minimum 4 disques).

### RAID Matériel vs Logiciel
* **Matériel :** Géré par une carte contrôleur dédiée (avec batterie de secours). Plus performant, ne consomme pas de ressources CPU.
* **Logiciel :** Géré directement par l'OS (Windows, Linux). Gratuit mais moins performant en cas de reconstruction de disque.

---

## 3. Architectures de Stockage Réseau (NAS vs SAN)
### NAS (Network Attached Storage)
Serveur de fichiers autonome relié au réseau local (LAN).
* **Protocoles :** SMB/CIFS (Windows), NFS (Linux), AFP (Apple).
* **Exemples :** Synology, QNAP, ou serveurs DIY (TrueNAS, OpenMediaVault).
* **Usage :** Partage de fichiers utilisateurs, stockage de sauvegardes.

### SAN (Storage Area Network)
Réseau haute performance dédié au transport de données (souvent via Fibre ou iSCSI).
* **Protocole :** iSCSI, Fibre Channel.
* **Usage :** Stockage pour clusters de virtualisation (VMware/Proxmox) ou bases de données massives. Le serveur voit le stockage comme un disque local.

---

## 4. Stratégies et Bonnes Pratiques de Sauvegarde
### La règle du 3-2-1 (Indispensable)
Pour garantir la survie des données, il faut :
* **3 copies** des données au total (1 originale + 2 sauvegardes).
* **2 supports** différents (ex: un NAS et une Bande LTO ou un Disque externe).
* **1 copie hors site** (Cloud, coffre-fort, ou autre bâtiment) pour parer aux incendies/vols.

### Types de Sauvegardes
* **Complète (Full) :** Copie l'intégralité des données. Long et lourd, mais restauration facile.
* **Incrémentale :** Copie uniquement ce qui a changé depuis la *dernière sauvegarde* (quel qu'en soit le type). Rapide, mais restauration plus longue (il faut tous les morceaux).
* **Différentielle :** Copie ce qui a changé depuis la *dernière sauvegarde complète*. Plus lourde que l'incrémentale, mais plus simple à restaurer.

---

## 5. Indicateurs de Reprise (RTO / RPO)
Ces notions permettent de définir la qualité du plan de sauvegarde d'une entreprise :
* **RPO (Recovery Point Objective) :** La perte de données maximale acceptable (ex: si on sauvegarde toutes les 24h, on accepte de perdre 24h de travail).
* **RTO (Recovery Time Objective) :** Le temps maximum acceptable pour remettre le système en route après une panne.

---

## 6. Logiciels de Sauvegarde réputés
* **Veeam Backup & Replication :** Le standard industriel pour le monde virtuel (VMware/Hyper-V).
* **Duplicati / Rclone :** Solutions légères et open-source pour le cloud.
* **Proxmox Backup Server (PBS) :** Pour les infrastructures sous Proxmox.