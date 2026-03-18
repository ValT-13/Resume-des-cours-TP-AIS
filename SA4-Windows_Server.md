# Dossier de Cours : Saison SA4 - Windows Server

---

## 1. Introduction à Windows Server
[cite_start]Windows Server est la solution de Microsoft conçue pour les infrastructures en entreprise[cite: 17, 23]. [cite_start]Présent depuis 1993 (Windows NT 3.1), il détient environ 70% de parts de marché mondial, notamment grâce à son intégration cloud et hybride[cite: 17, 23].

### Évolutions et Installation
* [cite_start]**Versions majeures** : 2000, 2003, 2008, 2012, 2016, 2019 et 2022[cite: 17, 23].
* [cite_start]**Processus d'installation** : Nécessite la configuration de la langue, le choix de l'édition et le partitionnement via `diskpart`[cite: 17].
* [cite_start]**Configuration initiale** : Définition du mot de passe administrateur, nom du serveur et activation du pare-feu[cite: 17].

---

## 2. Active Directory Domain Services (ADDS)
[cite_start]ADDS est un service d'annuaire centralisé basé sur le protocole **LDAP** (Lightweight Directory Access Protocol)[cite: 16, 22]. [cite_start]Il gère les identités (utilisateurs, ordinateurs) et les ressources du réseau[cite: 16, 22].

### Concepts de structure logique
* [cite_start]**Forêt** : La limite de sécurité et de schéma la plus haute[cite: 22].
* [cite_start]**Arbre** : Regroupement de domaines partageant un espace de noms DNS commun[cite: 22].
* [cite_start]**Domaine** : Unité de base pour l'administration et la sécurité[cite: 22].
* [cite_start]**Unité d'Organisation (OU)** : Conteneur permettant de structurer les objets et d'appliquer des **GPO** (Stratégies de groupe)[cite: 22].

### Éléments techniques clés
* [cite_start]**LDAP** : Protocole standard pour interroger l'annuaire (ports 389/636)[cite: 22].
* [cite_start]**SYSVOL** : Dossier partagé sur chaque contrôleur de domaine (DC) contenant les scripts de logon et les GPO[cite: 22].
* [cite_start]**DNS** : Indispensable pour la résolution de noms et l'identification des services AD[cite: 16, 22].

---

## 3. Services de Rôles et Infrastructure
### Serveur de Fichiers
[cite_start]Permet le stockage centralisé et le partage de données sécurisé[cite: 25].
* [cite_start]**Gestion des Quotas** : Limitation de l'espace disque par utilisateur ou groupe pour maîtriser le stockage[cite: 25].
* [cite_start]**Sécurité** : Définition de permissions NTFS fines pour contrôler l'accès aux dossiers[cite: 25].

### Windows Deployment Services (WDS)
[cite_start]Outil permettant de déployer des images système (fichiers **.WIM**) via le réseau[cite: 24].
* [cite_start]**Avantages** : Gain de temps massif, automatisation des installations et gestion centralisée des pilotes[cite: 24].

---

## 4. Services Applicatifs et Cloud
### Remote Desktop Services (RDS)
[cite_start]Anciennement "Terminal Services", RDS permet d'héberger des sessions de bureau virtuel ou des applications sur un serveur central[cite: 18].
* [cite_start]**RD Session Host** : Le serveur où les applications sont installées et exécutées pour les utilisateurs[cite: 18].
* [cite_start]**Protocole RDP** : Utilisé pour la communication entre le client et le serveur[cite: 18].

### Microsoft Exchange 2019
[cite_start]Solution de messagerie collaborative gérant les emails, calendriers, contacts et l'intégration avec Teams[cite: 19].
* [cite_start]**Autodiscover** : Service permettant la configuration automatique des clients de messagerie (nécessite des enregistrements DNS de type **SRV** et **MX**)[cite: 19].

### Microsoft Azure
[cite_start]Plateforme Cloud de Microsoft offrant des services de calcul (VM), de stockage et de mise en réseau[cite: 20].
* [cite_start]**Modèle PAYG (Pay-As-You-Go)** : Facturation à l'utilisation réelle des ressources sans engagement[cite: 20].
---
## 5. Services d'Infrastructure Réseau
Ces services sont les piliers qui permettent aux clients de communiquer et de se retrouver sur le réseau.

### Serveur DHCP (Dynamic Host Configuration Protocol)
[cite_start]Le rôle DHCP automatise l'attribution des adresses IP, évitant les configurations manuelles et les erreurs de doublons[cite: 23].
* [cite_start]**Fonctionnement** : Il distribue non seulement l'IP, mais aussi le masque, la passerelle par défaut et les serveurs DNS[cite: 24].
* [cite_start]**Baux DHCP** : L'adresse est prêtée pour une durée limitée (le bail) ; le client doit demander un renouvellement avant l'expiration[cite: 23].
* [cite_start]**Intégration** : Sur Windows Server, il peut être intégré à l'Active Directory pour autoriser uniquement les serveurs approuvés à distribuer des adresses[cite: 23].

### Serveur DNS (Domain Name System)
[cite_start]Le DNS est le "répertoire" du réseau qui traduit les noms de domaine (ex: `serveur01.mondomaine.local`) en adresses IP[cite: 21].
* [cite_start]**Zones** : Il gère des zones de recherche directe (nom vers IP) et inversée (IP vers nom)[cite: 21].
* [cite_start]**Sécurité** : Windows Server supporte des protocoles comme DNSSEC pour sécuriser les requêtes contre les interceptions[cite: 21].

---

## 6. Administration Avancée : Les GPO
[cite_start]Les **Stratégies de Groupe (GPO)** sont l'outil principal de configuration centralisée dans un environnement Active Directory[cite: 22].

* [cite_start]**Objectif** : Appliquer des paramètres standards (sécurité, bureau, réseaux) à des milliers d'utilisateurs ou d'ordinateurs en une seule action[cite: 22].
* **Exemples d'applications** :
    * [cite_start]Redirection des dossiers utilisateurs (Documents, Bureau) vers un serveur central pour faciliter les sauvegardes[cite: 22].
    * [cite_start]Déploiement automatique d'imprimantes selon l'unité d'organisation (OU)[cite: 22].
    * [cite_start]Définition de paramètres de sécurité comme la complexité des mots de passe ou le verrouillage de session[cite: 22].
* [cite_start]**Hiérarchie** : Grâce à leur structure, les GPO peuvent être appliquées de manière globale à l'entreprise ou très finement à une division spécifique[cite: 22].

---

## 7. Publication Web et Virtualisation
### IIS (Internet Information Services)
[cite_start]IIS est le serveur web de Microsoft intégré à Windows Server pour héberger des sites et des applications web[cite: 21].
* [cite_start]**Sécurité** : Il permet la gestion des certificats SSL/TLS (via Let's Encrypt par exemple) pour proposer du HTTPS[cite: 21].
* [cite_start]**Haute disponibilité** : IIS peut être configuré en cluster avec un équilibreur de charge pour garantir que le site reste accessible même si un serveur tombe en panne[cite: 21].

### Microsoft Hyper-V
[cite_start]Hyper-V est un hyperviseur de type 1 qui permet de faire fonctionner plusieurs machines virtuelles (VM) sur un seul serveur physique[cite: 20].
* [cite_start]**Consolidation** : Permet de réduire les coûts matériels et d'énergie en regroupant plusieurs serveurs virtuels sur une seule machine puissante[cite: 20].
* [cite_start]**Isolation** : Chaque VM est totalement isolée des autres, ce qui garantit que le plantage d'une application dans une VM n'impacte pas les autres[cite: 20].
* [cite_start]**Usage** : Idéal pour créer des environnements de test, isoler des applications critiques ou mettre en place un cloud hybride avec Azure[cite: 20].