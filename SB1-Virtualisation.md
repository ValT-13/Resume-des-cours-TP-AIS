# Dossier de Cours : Saison B1 - Virtualisation

---

## 1. Découverte de la Virtualisation
La virtualisation est une technologie permettant de créer des versions virtuelles de ressources informatiques (serveurs, OS, stockage, réseaux) sur un matériel physique unique.

### Concepts Clés
* **Hôte (Host) :** La machine physique réelle qui possède les ressources (CPU, RAM, Disque).
* **Invité (Guest) :** La machine virtuelle (VM) qui s'exécute sur l'hôte.
* **Hyperviseur :** La couche logicielle qui gère les VM et distribue les ressources de l'hôte.

### Historique
Contrairement aux idées reçues, la virtualisation ne date pas d'hier :
* **Années 1960 :** Apparition sur les mainframes d'IBM pour permettre l'exécution de plusieurs programmes simultanément.
* **Aujourd'hui :** Pilier du **Cloud Computing**, permettant une efficacité maximale du matériel.

### Avantages
* **Réduction des coûts :** Moins de serveurs physiques = moins d'électricité, de clim et d'espace.
* **Flexibilité :** Déploiement rapide de nouveaux services (clonage).
* **Isolation :** Si une VM plante ou est infectée, les autres VM sur le même hôte ne sont pas impactées.
* **Snapshots :** Possibilité de sauvegarder l'état d'une machine à un instant T et d'y revenir en un clic.

---

## 2. Les Types d'Hyperviseurs
Il existe deux manières principales d'installer un hyperviseur :

### Type 1 : "Bare Metal" (Métal nu)
L'hyperviseur s'installe **directement sur le matériel** physique, sans OS intermédiaire.
* **Exemple :** Proxmox VE, VMware ESXi.
* **Usage :** Serveurs de production en entreprise.
* **Performance :** Optimale, car il n'y a pas de couche logicielle inutile entre le matériel et la VM.

### Type 2 : "Hosted" (Hébergé)
L'hyperviseur s'installe **comme un logiciel** sur un système d'exploitation déjà présent (Windows, Linux, macOS).
* **Exemple :** VMware Workstation, Oracle VirtualBox.
* **Usage :** Test, développement, environnement pédagogique.
* **Performance :** Un peu moins élevée car l'OS hôte consomme lui-même des ressources.

---

## 3. Outils de Virtualisation : VMware & Proxmox

### VMware Workstation (Type 2)
Logiciel professionnel pour tester des infrastructures complexes sur son propre PC.
* **Fonctions avancées :** Clonage lié (économie de place), réseaux virtuels isolés (LAN segments), snapshots multiples.
* **Éthique :** En formation, l'usage des licences est strictement pédagogique (pas de production).

### Proxmox VE (Type 1)
Solution **Open-Source** basée sur Debian, très prisée des PME et des startups.
* **Polyvalence :** Gère à la fois les **VM** (via KVM) et les **Conteneurs** (LXC).
* **Interface :** Gestion via une interface web, permettant de piloter des clusters de serveurs.
* **Avantages :** Pas de coût de licence élevé, grande communauté, sauvegarde intégrée.

---

### 3.1 Focus sur Proxmox VE (Virtual Environment)
Proxmox est une solution complète de virtualisation d'entreprise, open-source (basée sur Debian), qui combine deux technologies de virtualisation sur une seule plateforme.

### Les deux technologies de Proxmox
* **KVM (Kernel-based Virtual Machine) :** Pour la virtualisation complète (VM). Chaque VM a son propre noyau et peut faire tourner n'importe quel OS (Windows, Linux, BSD).
* **LXC (Linux Containers) :** Pour la virtualisation légère. Les conteneurs partagent le noyau de l'hôte Proxmox. C'est beaucoup plus léger et rapide que les VM, mais limité à des distributions Linux.

### Concepts avancés (Source : IT-Connect & Best Practices)
* **Interface Web (GUI) :** Accessible par défaut sur le port **8006** via HTTPS (`https://IP_SERVEUR:8006`).
* **Stockage (Storage) :**
    * **Local :** Stockage sur les disques physiques du serveur.
    * **Shared (Partagé) :** Support du NFS, iSCSI ou Ceph, indispensable pour la migration à chaud.
* **Migration à chaud (Live Migration) :** Déplacer une VM d'un serveur physique à un autre sans aucune interruption de service pour l'utilisateur.
* **Proxmox Backup Server (PBS) :** Solution dédiée pour des sauvegardes dédoublonnées et incrémentales, permettant de restaurer une VM très rapidement.

### Commandes utiles Proxmox (CLI)
Même si tout se fait en interface web, la ligne de commande est puissante :
* `qm list` : Liste toutes les machines virtuelles (KVM).
* `pct list` : Liste tous les conteneurs (LXC).
* `qm start [ID]` : Démarre la VM spécifiée par son ID.
* `pvesh get /nodes` : Affiche les informations sur les nœuds du cluster.
* `pveversion -v` : Affiche les versions détaillées de tous les composants Proxmox.

---

### 3.2 Comparatif rapide : VMware Workstation vs Proxmox

| Caractéristique | VMware Workstation | Proxmox VE |
| :--- | :--- | :--- |
| **Type d'hyperviseur** | Type 2 (Hébergé) | Type 1 (Bare Metal) |
| **Système de base** | Windows ou Linux | Debian Linux |
| **Coût** | Payant (Licence pédagogique ici) | Gratuit / Open-Source |
| **Usage type** | Tests, Lab local, Etudiant | Serveur de production, Datacenter |
| **Gestion** | Logiciel installé sur le PC | Interface Web distante |
| **Conteneurs** | Via vSphere (complexe) | Natif via LXC |

---


## 4. Virtualisation des Réseaux
Les hyperviseurs recréent des composants réseaux virtuels pour faire communiquer les VM :
* **Pont (Bridged) :** La VM est sur le même réseau que l'hôte (elle a sa propre IP sur ta box).
* **NAT :** La VM partage l'IP de l'hôte pour sortir sur Internet, mais est isolée de l'extérieur.
* **Host-Only :** Réseau privé entre l'hôte et les VM, pas d'accès Internet.

### 4.1 Virtualisation des Réseaux sous Proxmox
Proxmox utilise des **Linux Bridges** (ponts) pour connecter les VM au réseau :
* **vmbr0 :** Le pont par défaut, souvent relié à la carte réseau physique de l'hôte.
* **VLAN Tagging :** Proxmox permet d'assigner très facilement un ID de VLAN à une carte réseau virtuelle d'une VM directement depuis l'interface web.