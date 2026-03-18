# Dossier de Cours : Saison A1 - Savoir de base

---

## 1. Fonctionnement d'un Ordinateur
Un ordinateur est un système programmable de traitement de l'information qui exécute des opérations logiques et arithmétiques par la lecture séquentielle d'instructions.

### Types d'ordinateurs personnels (PC)
* **Ordinateur fixe (Desktop) :** Unité centrale + périphériques externes.
* **Ordinateur portable (Laptop) :** Tout-en-un mobile avec batterie.
* **SBC (Single Board Computer) :** Ordinateur complet sur une seule carte (ex: Raspberry Pi).

### Concepts clés
* **Hardware :** Matériel physique.
* **Software :** Logiciels et système d'exploitation.
* **Périphériques :** * Entrée (Clavier, Souris, Scanner).
    * Sortie (Écran, Imprimante).
    * Entrée/Sortie (Disque dur, Clé USB, Écran tactile).

---

## 2. Histoire de l'Informatique
### Pionniers
* **Ada Lovelace (1840) :** Premier programme informatique (Machine de Babbage).
* **Alan Turing (1936) :** Père de l'informatique moderne et de l'IA.
* **John von Neumann (1945) :** Architecture de processeur encore utilisée aujourd'hui.

### Inventions majeures
* **ENIAC (1946) :** Premier ordinateur entièrement électronique.
* **Transistor (1947) :** Permet la miniaturisation (remplace les tubes à vide).
* **Microprocesseur (1971) :** Intel 4004, le premier "ordinateur sur une puce".

---

## 3. Composants Hardware
### La Carte Mère
C'est le "système nerveux". Elle contient :
* **Le Socket :** Réceptacle du CPU.
* **Le Chipset :** Contrôleur des flux de données.
* **Le BIOS/UEFI :** Programme de démarrage (firmware).
* **Connecteurs :** ATX 24 pins (énergie), Slots RAM, Ports PCI-Express.

### Le Processeur (CPU)
* Mesuré en **Hertz (Hz)** pour la vitesse et en nombre de **Cœurs** pour le parallélisme.
* Nécessite un refroidissement (Ventirad) et de la pâte thermique.

### Mémoire et Stockage
* **RAM :** Mémoire vive, rapide mais volatile (s'efface sans courant).
* **Stockage :** HDD (mécanique, lent) ou SSD (électronique, rapide). Le format **M.2 NVMe** est le plus performant actuellement.

---

## 4. Systèmes d'Exploitation (OS)
L'OS sert d'interface entre le matériel et l'utilisateur.
* **Noyau (Kernel) :** Gère la mémoire, les processus et les pilotes (drivers).
* **Systèmes courants :** Windows, macOS, GNU/Linux.
* **Mobile :** Android, iOS.

---

## 5. Sécurité Informatique
### Les 5 piliers (C.I.D.A.N)
1. **Confidentialité :** Seules les personnes autorisées voient la donnée.
2. **Intégrité :** La donnée n'est pas modifiée par accident ou malveillance.
3. **Disponibilité :** Le système doit fonctionner quand on en a besoin.
4. **Authentification :** Vérifier l'identité de l'utilisateur.
5. **Non-répudiation :** Impossibilité de nier une action effectuée.

---

## 6. Réseaux et Adressage IP
### Types de réseaux
* **LAN :** Réseau local (maison, bureau).
* **WAN :** Réseau étendu (Internet).
* **Topologies :** Étoile (la plus courante), Bus, Maillée.

### Adressage IPv4
* Composée de 32 bits (4 octets). Exemple : `192.168.1.1`.
* **Masque de sous-réseau :** Sert à séparer la partie "Réseau" de la partie "Hôte".
* **Adresse de Réseau :** La première adresse de la plage.
* **Adresse de Broadcast :** La dernière adresse de la plage (pour parler à tout le monde).

---

## 7. Mathématiques de l'Informatique
* **Bit :** Plus petite unité (0 ou 1).
* **Octet (Byte) :** 8 bits.
* **Binaire (Base 2) :** Langage machine.
* **Hexadécimal (Base 16) :** Utilisé pour simplifier la lecture du binaire (0-9, A-F).