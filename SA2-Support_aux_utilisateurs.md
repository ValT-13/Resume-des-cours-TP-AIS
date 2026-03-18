# Dossier de Cours : Saison A2 - Support aux Utilisateurs

---

## 1. Diagnostic et Résolution d'Incidents
[cite_start]Le diagnostic est crucial pour minimiser l'impact des pannes (interruption de service, perte de productivité)[cite: 5].

### Outils natifs Windows
* [cite_start]**Gestionnaire de tâches :** Surveille les processus, les performances (CPU, RAM) et gère les programmes au démarrage[cite: 10, 11, 12].
* [cite_start]**Observateur d'événements :** Accès aux journaux système pour identifier les erreurs critiques et crashs d'applications[cite: 15, 17].
* [cite_start]**Outil PSR (Problem Steps Recorder) :** Enregistre les actions de l'utilisateur avec captures d'écran pour faciliter le dépannage[cite: 25, 27].
* [cite_start]**Windows Memory Diagnostic :** Vérifie l'intégrité de la RAM au redémarrage[cite: 128, 130].

### Commandes de diagnostic (CMD)
* [cite_start]`netstat` : Affiche les connexions réseau actives, les ports et les statistiques IP[cite: 31, 32].
* [cite_start]`chkdsk /f` : Vérifie le disque et répare les erreurs du système de fichiers[cite: 103, 107].
* [cite_start]`chkdsk /r` : Localise les secteurs défectueux et tente de récupérer les données lisibles[cite: 108].
* [cite_start]`diskpart` : Utilitaire de gestion avancée des disques et partitions (commandes `list disk`, `select disk`, `clean`)[cite: 98, 100].

---

## 2. Dépannage du Démarrage Windows
### Le processus de boot
1. [cite_start]**BootMGR :** Gestionnaire de démarrage qui charge l'OS[cite: 44, 45].
2. [cite_start]**BCD (Boot Configuration Data) :** Base de données contenant les paramètres de démarrage[cite: 63, 65].
3. [cite_start]**Winload.exe :** Charge le noyau (Kernel) et les pilotes critiques[cite: 50].

### Réparation via l'utilitaire `bootrec`
[cite_start]En cas de corruption du démarrage, on utilise les commandes suivantes dans l'invite de commande de récupération[cite: 71, 72]:
* [cite_start]`bootrec /fixmbr` : Répare le Master Boot Record[cite: 73].
* [cite_start]`bootrec /fixboot` : Écrit un nouveau secteur de démarrage sur la partition système[cite: 75].
* [cite_start]`bootrec /rebuildbcd` : Reconstruit intégralement la base BCD[cite: 76].

---

## 3. Contrôle à Distance (Télémaintenance)
### Avantages et Solutions
* [cite_start]**Bénéfices :** Réduction des frais de déplacement, gain de productivité et intervention immédiate[cite: 211, 212, 213].
* [cite_start]**Outils natifs :** Bureau à distance (RDP), Assistance rapide Windows, SSH (pour Linux/Serveurs)[cite: 245, 312, 390].
* [cite_start]**Solutions tierces :** AnyDesk (rapide, chiffrement TLS 1.2), TeamViewer (complet, multiplateforme)[cite: 556, 560, 654, 656].

---

## 4. Hardware : BIOS, UEFI et Stockage
### Firmware : BIOS vs UEFI
* [cite_start]**BIOS (Legacy) :** Mode 16 bits, limité aux disques de 2 To, navigation clavier uniquement[cite: 1207, 1169].
* [cite_start]**UEFI :** Moderne (32/64 bits), supporte le **Secure Boot** (démarrage d'OS signés uniquement) et le **Fast Boot**[cite: 1219, 1232, 1242, 1248].
* [cite_start]**Clear CMOS :** Réinitialise les paramètres en retirant la pile ou via un cavalier (jumper)[cite: 1147].

### Partitionnement et Systèmes de fichiers
* [cite_start]**MBR :** Maximum 4 partitions principales, limite de 2 To[cite: 1259, 1264].
* [cite_start]**GPT :** Jusqu'à 128 partitions, supporte les disques de grande capacité (> 2 To), protection CRC32[cite: 1288, 1291, 1296].
* **Systèmes de fichiers :**
    * [cite_start]**NTFS :** Sécurité, permissions, fichiers > 4 Go[cite: 1314, 1315].
    * [cite_start]**FAT32 :** Très compatible mais limité (fichiers < 4 Go, partition 32 Go sur Windows)[cite: 1326, 1327, 1328].
    * [cite_start]**exFAT :** Idéal pour l'amovible, compatible Windows/Mac sans limite de taille de fichier[cite: 1334, 1335, 1350].

---

## 5. Réglementation et Éthique
### DEEE (Déchets Électroniques)
* [cite_start]**Obligation :** Collecte, recyclage et traçabilité des équipements en fin de vie[cite: 1011, 1037].
* [cite_start]**Action technique :** Destruction certifiée des données sur les supports de stockage (ex: via `DBAN` ou `Eraser`)[cite: 1020, 1038].

### RGPD (Protection des données)
* [cite_start]**Principes :** Minimisation des données, intégrité et confidentialité[cite: 1058, 1061].
* [cite_start]**Violation de données :** Obligation de notifier la **CNIL** sous **72 heures** en cas de perte ou vol de données[cite: 1099].

---

## 6. L'Éditeur de Registre (Regedit)
Base de données des configurations système. [cite_start]Structure en 5 clés majeures[cite: 133, 156]:
* [cite_start]`HKEY_CLASSES_ROOT` (HKCR) : Associations de fichiers (.txt, .pdf, etc.)[cite: 139].
* [cite_start]`HKEY_CURRENT_USER` (HKCU) : Paramètres de l'utilisateur connecté[cite: 146].
* [cite_start]`HKEY_LOCAL_MACHINE` (HKLM) : Paramètres globaux de la machine (pilotes, services)[cite: 152].