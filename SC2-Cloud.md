# Dossier de Cours : Saison C2 - Cloud 

---

## 1. Modèles de Service et Évolution
Le Cloud a révolutionné l'IT en passant d'un modèle de possession (On-Premises) à un modèle de consommation à l'usage.

### Les 3 modèles principaux (SPI)
* **IaaS (Infrastructure as a Service) :** Fourniture de ressources brutes (VM, stockage, réseau). L'utilisateur gère l'OS et les applis. *Ex: AWS EC2, Azure VM.*
* **PaaS (Platform as a Service) :** Fourniture d'un environnement prêt à l'emploi pour les développeurs. L'utilisateur gère uniquement le code. *Ex: Google App Engine, Clever Cloud.*
* **SaaS (Software as a Service) :** Logiciel complet accessible via navigateur. L'utilisateur ne gère rien techniquement. *Ex: Microsoft 365, Salesforce.*

---

## 2. Responsabilité Partagée et Réversibilité
### Modèle de Responsabilité Partagée
La sécurité dans le cloud est un contrat :
* **Le Cloud Provider :** Responsable de la sécurité **DU** Cloud (physique, serveurs, hyperviseur).
* **Le Client :** Responsable de la sécurité **DANS** le Cloud (données, accès/IAM, configuration de l'OS).
> **Note :** Plus on monte en abstraction (SaaS), plus le provider prend de responsabilités, mais la donnée reste **toujours** sous la responsabilité du client.

### Réversibilité et Lock-in
Le **Vendor Lock-in** est le risque d'être prisonnier d'un fournisseur.
* **Stratégies :** Utiliser des standards ouverts, l'Infrastructure as Code (Terraform), et les conteneurs (Docker/Kubernetes) pour faciliter la migration vers un autre fournisseur.

---

## 3. Garanties Contractuelles (SLA)
Le **SLA (Service Level Agreement)** est le contrat qui définit la disponibilité du service.
* **Calcul de disponibilité :** Souvent exprimé en "neufs". 99,9% (3 neufs) autorise environ 9h d'arrêt par an, alors que 99,999% (5 neufs) n'autorise que 5 minutes.
* **Compensations :** Si le SLA n'est pas respecté, le provider reverse des crédits de consommation.
* **SLI vs SLO :** Le SLI est l'indicateur mesuré (réel), le SLO est l'objectif interne que se fixe l'équipe technique.

---

## 4. Panorama des Cloud Providers
### Les "Big 3" (Américains)
* **AWS :** Pionnier, catalogue de services le plus vaste, idéal pour l'innovation rapide.
* **Azure :** Intégration parfaite avec l'écosystème Microsoft et leader sur le Cloud Hybride (Azure Arc).
* **GCP :** Spécialisé dans la Data, le Machine Learning et Kubernetes (créateur originel).

### Les Providers Européens (Souveraineté)
Ils permettent d'éviter le **Cloud Act** américain.
* **OVHcloud :** Leader européen, champion du prix et du Bare Metal.
* **Scaleway :** Très orienté développeurs et startups.
* **Clever Cloud :** Expert du PaaS pour simplifier les déploiements.

---

## 5. OpenStack : Le Cloud Privé
OpenStack est une plateforme open-source permettant de créer son propre Cloud (IaaS).

### Services "Core" (Les piliers)
* **Keystone :** Gestion des identités (Authentification).
* **Nova :** Gestion du calcul (Instances/VM).
* **Neutron :** Gestion du réseau.
* **Glance :** Gestion des images disque.
* **Cinder / Swift :** Stockage (bloc vs objet).
* **Horizon :** Interface graphique Web (Dashboard).

---

## 6. Suites Collaboratives (SaaS)
* **Microsoft 365 :** Le standard entreprise, complet mais complexe à administrer.
* **Google Workspace :** "Web-first", excellent pour la collaboration en temps réel.
* **Nextcloud :** L'alternative open-source et souveraine (auto-hébergée) pour garder un contrôle total sur ses fichiers.