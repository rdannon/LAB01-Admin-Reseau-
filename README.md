# 🏢 Réseau d'entreprise haute disponibilité — VLAN, HSRP, RSTP, DHCP, EtherChannel, sécurité d'accès

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)
![Topologie](https://img.shields.io/badge/Topologie-3%20couches-blue)
![Redondance](https://img.shields.io/badge/Redondance-HSRP%20%2B%20EtherChannel-success)
![Routage](https://img.shields.io/badge/Routage-OSPF-orange)
![Statut](https://img.shields.io/badge/Statut-Termin%C3%A9-brightgreen)

> Conception et mise en place d'un réseau d'entreprise **hiérarchique et redondant** (cœur / distribution / accès) : segmentation en VLAN, passerelles haute disponibilité, agrégation de liens, DHCP centralisé et durcissement de la couche accès. Chaque configuration est prouvée par une capture issue des équipements.

---

## 📑 Sommaire

1. [Contexte et objectifs](#-contexte-et-objectifs)
2. [Compétences démontrées](#-compétences-démontrées)
3. [Architecture](#-architecture)
4. [Plan d'adressage et VLAN](#-plan-dadressage-et-vlan)
5. [Configurations réalisées](#-configurations-réalisées)
6. [Tests et validation](#-tests-et-validation)
7. [Pistes d'amélioration](#-pistes-damélioration)
8. [Auteur](#-auteur)

---

## 🎯 Contexte et objectifs

Une entreprise de taille moyenne dispose de trois services : **Ressources Humaines**, **Comptabilité** et **IT**. Chaque service est isolé dans son propre VLAN, tout en pouvant communiquer avec les autres et accéder à Internet (un serveur FTP hébergé côté ISP).

Le réseau doit rester opérationnel **malgré la panne d'un équipement ou d'un lien**. L'architecture suit le modèle Cisco à trois couches.

**Objectifs du projet**

- Segmenter le réseau en VLAN et propager leur configuration avec VTP
- Assurer le routage inter-VLAN sur les switchs de distribution (couche 3)
- Garantir la redondance de la passerelle avec HSRP et répartir la charge entre D1 et D2
- Agréger les liens avec EtherChannel (LACP, PAgP et mode statique)
- Automatiser l'adressage des postes avec DHCP
- Sécuriser la couche accès (port-security, PortFast, BPDU Guard, ports inutilisés neutralisés)
- Accélérer la convergence du spanning-tree avec RSTP
- Valider le fonctionnement nominal puis le basculement en cas de panne

---

## 🧰 Compétences démontrées

| Domaine | Technologies |
|---|---|
| **Commutation** | VLAN, trunking 802.1Q, VTP (server / client), RSTP (Rapid-PVST) |
| **Agrégation de liens** | EtherChannel LACP (`active`), PAgP (`desirable`), mode statique (`on`) |
| **Routage** | Routage inter-VLAN par SVI, routage dynamique OSPF, ports routés |
| **Haute disponibilité** | HSRP : priorités, preempt, adresse IP virtuelle, répartition de charge par VLAN |
| **Services réseau** | DHCP sur switchs multilayer, plages exclues, passerelle virtuelle |
| **Sécurité couche 2** | Port-security (sticky MAC, violation shutdown), PortFast, BPDU Guard, VLAN de quarantaine |
| **Méthodologie** | Conception hiérarchique, plan d'adressage, tests de bascule, documentation |

---

## 🗺️ Architecture

### Schéma logique

```mermaid
graph TB
    FTP["🖥️ Server-FTP<br/>120.165.1.0/24"] --- ISP(("ISP"))
    ISP -- "10.10.10.0/30" --- C1["Core1 - 3560"]
    ISP -- "11.11.11.0/30" --- C2["Core2 - 3560"]
    C1 -- "LACP - Po1 - 1.1.1.0/30" --- C2
    C1 -- "EtherChannel on - Po2 - 3.33.3.0/30" --- D1["D1 - 3560<br/>HSRP Active VLAN 10 et 20"]
    C2 -- "EtherChannel on - Po4 - 4.44.4.0/30" --- D2["D2 - 3560<br/>HSRP Active VLAN 30"]
    D1 -- "PAgP - Po3 - 2.2.2.0/30" --- D2

    subgraph ACCES["Couche accès - 2960"]
        SW0["Switch0"]
        SW1["Switch1"]
        SW2["Switch2"]
    end

    D1 --- SW0
    D1 --- SW1
    D1 --- SW2
    D2 --- SW0
    D2 --- SW1
    D2 --- SW2

    SW0 --- PC0["PC VLAN 10 - RH<br/>PC VLAN 20 - Compta<br/>PC VLAN 30 - IT"]
    SW1 --- PC1["PC VLAN 10 - RH<br/>PC VLAN 20 - Compta<br/>PC VLAN 30 - IT"]
    SW2 --- PC2["PC VLAN 10 - RH<br/>PC VLAN 20 - Compta<br/>PC VLAN 30 - IT"]
```

### Topologie Packet Tracer

<!-- 📸 CAPTURE 01 — Vue d'ensemble de la topologie
     Action : capture complète de l'espace de travail Packet Tracer (avec les notes de configuration)
     Fichier : images/01-topologie-complete.png -->
![Topologie complète du lab](images/01-topologie-complete.png)
<img width="850" height="410" alt="Capture d&#39;écran 2026-12-08 095700" src="https://github.com/user-attachments/assets/51d2c40e-5861-4a37-b695-12984661adf9" />


### Rôle de chaque couche

| Couche | Équipements | Rôle |
|---|---|---|
| **Internet / ISP** | Routeur ISP, Server-FTP | Simule le fournisseur d'accès et une ressource externe |
| **Cœur (Core)** | Core1, Core2 (3560-24PS) | Commutation rapide et routage entre le campus et l'ISP, liés en LACP |
| **Distribution** | D1, D2 (3560-24PS) | Routage inter-VLAN, HSRP, DHCP, VTP server |
| **Accès** | Switch0, Switch1, Switch2 (2960) | Connexion des postes, sécurité de port |

### Répartition des EtherChannels

| Liaison | Protocole | Mode | Groupe |
|---|---|---|---|
| Core1 ↔ Core2 | LACP | `active` | 1 |
| Core1 ↔ D1 | Statique | `on` | 2 |
| D1 ↔ D2 | PAgP | `desirable` | 3 |
| Core2 ↔ D2 | Statique | `on` | 4 |

### Répartition de charge HSRP

| VLAN | Service | D1 | D2 | IP virtuelle |
|---|---|---|---|---|
| 10 | RH | **Active** (priorité 110) | Standby | 192.168.10.254 |
| 20 | Comptabilité | **Active** (priorité 110) | Standby | 192.168.20.254 |
| 30 | IT | Standby | **Active** (priorité 110) | 192.168.30.254 |

---

## 🔢 Plan d'adressage et VLAN

### VLAN

| ID | Nom | Réseau | IP D1 (SVI) | IP D2 (SVI) | Passerelle (HSRP) |
|---|---|---|---|---|---|
| 10 | RH | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.2 | 192.168.10.254 |
| 20 | COMPTA | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.2 | 192.168.20.254 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.2 | 192.168.30.254 |
| 99 | INUTILISES | — | — | — | Ports inutilisés (désactivés) |

### Liens d'infrastructure (routés)

| Lien | Réseau | Extrémité A | Extrémité B |
|---|---|---|---|
| ISP ↔ Core1 | 10.10.10.0/30 | ISP : .1 | Core1 : .2 |
| ISP ↔ Core2 | 11.11.11.0/30 | ISP : .1 | Core2 : .2 |
| ISP ↔ Server-FTP | 120.165.1.0/24 | ISP : .1 | Server-FTP |
| Core1 ↔ Core2 (Po1) | 1.1.1.0/30 | Core1 : .1 | Core2 : .2 |
| D1 ↔ D2 (Po3) | 2.2.2.0/30 | D1 : .1 | D2 : .2 |
| Core1 ↔ D1 (Po2) | 3.33.3.0/30 | Core1 : .1 | D1 : .2 |
| Core2 ↔ D2 (Po4) | 4.44.4.0/30 | Core2 : .1 | D2 : .2 |

---

## 🛠️ Configurations réalisées

Cette section présente, pour chaque fonctionnalité, ce qui a été mis en place et la **preuve issue des équipements**.

### 1. Agrégation de liens (EtherChannel)

Trois technologies d'agrégation ont été utilisées pour comparer leur comportement :

- **LACP** (`active`) entre Core1 et Core2 : groupe 1
- **PAgP** (`desirable`) entre D1 et D2 : groupe 3
- **Mode statique** (`on`) entre Core1 et D1 (groupe 2) et entre Core2 et D2 (groupe 4)

Les port-channels sont des liens **routés** (couche 3) qui portent les réseaux d'infrastructure.

<!-- 📸 CAPTURE 02 — EtherChannel sur Core1 (Po1 LACP, Po2 mode on)
     Équipement : Core1
     Commande : show etherchannel summary
     Fichier : images/02-core1-etherchannel-summary.png -->
![EtherChannel sur Core1](images/02-core1-etherchannel-summary.png)
<img width="1053" height="470" alt="Capture d&#39;écran 2026-12-08 103854" src="https://github.com/user-attachments/assets/e8b38f12-1cc0-4384-8a16-14e4dc294219" />


<!-- 📸 CAPTURE 03 — EtherChannel sur Core2 (Po1 LACP, Po4 mode on)
     Équipement : Core2
     Commande : show etherchannel summary
     Fichier : images/03-core2-etherchannel-summary.png -->
![EtherChannel sur Core2](images/03-core2-etherchannel-summary.png)
<img width="1043" height="471" alt="Capture d&#39;écran 2026-12-08 104223" src="https://github.com/user-attachments/assets/72ee7d11-f630-4a60-8265-e9244939d901" />



<!-- 📸 CAPTURE 04 — EtherChannel sur D1 (Po2 mode on, Po3 PAgP)
     Équipement : D1
     Commande : show etherchannel summary
     Fichier : images/04-d1-etherchannel-summary.png -->
![EtherChannel sur D1](images/04-d1-etherchannel-summary.png)
<img width="906" height="443" alt="Capture d&#39;écran 2026-12-08 104326" src="https://github.com/user-attachments/assets/a5de7692-1b60-4c35-85c7-dea60b825eb3" />


<!-- 📸 CAPTURE 05 — EtherChannel sur D2 (Po3 PAgP, Po4 mode on)
     Équipement : D2
     Commande : show etherchannel summary
     Fichier : images/05-d2-etherchannel-summary.png -->
![EtherChannel sur D2](images/05-d2-etherchannel-summary.png)
<img width="891" height="473" alt="Capture d&#39;écran 2026-12-08 104422" src="https://github.com/user-attachments/assets/c629fca4-536d-4b3c-8bec-261b7869994e" />


> Les ports doivent apparaître avec le drapeau **(P)** (bundled in port-channel) et le port-channel avec **(RU)**.

---

### 2. VLAN et VTP

D1 et D2 sont en **VTP server** : les VLAN 10 (RH), 20 (Account), 30 (IT) et 99 (port_inutiliser) sont créés une seule fois sur la distribution. Les switchs d'accès sont en **VTP client** et reçoivent automatiquement la base de VLAN.

<!-- 📸 CAPTURE 06 — VTP server sur D1
     Équipement : D1
     Commande : show vtp status
     Fichier : images/06-d1-vtp-status.png -->
![VTP server sur D1](images/06-d1-vtp-status.png)
<img width="1053" height="400" alt="Capture d&#39;écran 2026-12-08 104806" src="https://github.com/user-attachments/assets/ef061f9d-10fc-4d75-bad8-9be75978ab32" />


<!-- 📸 CAPTURE 07 — VTP client sur un switch d'accès
     Équipement : Switch0
     Commande : show vtp status
     Fichier : images/07-switch0-vtp-status.png -->
![VTP client sur A2](images/07-switch0-vtp-status.png)
<img width="880" height="434" alt="Capture d&#39;écran 2026-12-08 105236" src="https://github.com/user-attachments/assets/b32f02ba-7260-4821-b820-1afc3e0a53bc" />


<!-- 📸 CAPTURE 08 — VLAN appris automatiquement par le switch d'accès
     Équipement : Switch0
     Commande : show vlan brief
     Fichier : images/08-switch0-vlan-brief.png -->
![VLAN propagés sur A1](images/08-switch0-vlan-brief.png)
<img width="1042" height="445" alt="Capture d&#39;écran 2026-12-08 105119" src="https://github.com/user-attachments/assets/83687520-4f01-4dcb-ab21-90ee9f6f2c14" />

---

### 3. Trunks et RSTP

Les liaisons distribution ↔ accès sont des **trunks 802.1Q**. Le mode **Rapid-PVST (RSTP)** est activé sur tous les switchs pour une convergence rapide du spanning-tree.

<!-- 📸 CAPTURE 09 — Trunks actifs sur D1
     Équipement : D1
     Commande : show interfaces trunk
     Fichier : images/09-d1-interfaces-trunk.png -->
![Trunks sur D1](images/09-d1-interfaces-trunk.png)
<img width="999" height="497" alt="Capture d&#39;écran 2026-12-08 105431" src="https://github.com/user-attachments/assets/93c25885-c443-4c73-b257-7b8b3078ca9c" />


<!-- 📸 CAPTURE 10 — Mode RSTP actif
     Équipement : D1
     Commande : show spanning-tree summary
     Fichier : images/10-d1-spanning-tree-summary.png -->
![RSTP sur D1](images/10-d1-spanning-tree-summary.png)
<img width="1193" height="510" alt="Capture d&#39;écran 2026-12-08 105534" src="https://github.com/user-attachments/assets/eb6d54b1-8fd7-4889-93b7-e9f860d7b698" />


---

### 4. Routage inter-VLAN (SVI)

Chaque switch de distribution porte une **interface virtuelle (SVI)** par VLAN : D1 en `.1` et D2 en `.2`, ce qui permet aux VLAN de communiquer entre eux.

<!-- 📸 CAPTURE 11 — SVI et liens routés de D1
     Équipement : D1
     Commande : show ip interface brief
     Fichier : images/11-d1-ip-interface-brief.png -->
![Interfaces de D2](images/11-d1-ip-interface-brief.png)
<img width="1154" height="457" alt="Capture d&#39;écran 2026-12-08 105659" src="https://github.com/user-attachments/assets/b536d093-efff-452a-9aca-d4edd307fbc9" />


<!-- 📸 CAPTURE 12 — SVI et liens routés de D2
     Équipement : D2
     Commande : show ip interface brief
     Fichier : images/12-d2-ip-interface-brief.png -->
![Interfaces de D1](images/12-d2-ip-interface-brief.png)
<img width="1089" height="326" alt="Capture d&#39;écran 2026-12-08 105755" src="https://github.com/user-attachments/assets/6367e3f5-4b4a-4b97-b447-113bfa21a248" />


---

### 5. Serveur DHCP sur les switchs de distribution

D1 et D2 jouent le rôle de serveur DHCP pour les trois VLAN, avec des **plages distinctes** pour éviter les conflits d'adresses. La passerelle distribuée aux postes est l'**IP virtuelle HSRP** (.254) et non l'IP physique d'un switch : les postes restent joignables même si un switch tombe.

<!-- 📸 CAPTURE 13 — Pools DHCP configurés sur D1
     Équipement : D1
     Commande : show ip dhcp pool
     Fichier : images/13-d1-dhcp-pool.png -->
![Pools DHCP de D1](images/13-d1-dhcp-pool.png)
<img width="1005" height="515" alt="Capture d&#39;écran 2026-12-08 105938" src="https://github.com/user-attachments/assets/e67211c1-1e8e-4889-b7c9-f5496fab27a9" />


<!-- 📸 CAPTURE 14 — Pools DHCP configurés sur D2
     Équipement : D2
     Commande : show ip dhcp pool
     Fichier : images/14-d2-dhcp-pool.png -->
![Pools DHCP de D2](images/14-d2-dhcp-pool.png)
<img width="959" height="517" alt="Capture d&#39;écran 2026-12-08 110024" src="https://github.com/user-attachments/assets/55188b4d-d450-4628-9725-ff059498d04b" />


<!-- 📸 CAPTURE 15 — Baux DHCP attribués
     Équipement : D1
     Commande : show ip dhcp binding
     Fichier : images/15-d1-dhcp-binding.png -->
![Baux DHCP](images/15-d1-dhcp-binding.png)
<img width="1000" height="259" alt="Capture d&#39;écran 2026-12-08 110157" src="https://github.com/user-attachments/assets/f6247e83-2bbe-4444-ab3d-f7615b6e6dc8" />


<!-- 📸 CAPTURE 16 — Adresse obtenue par un poste (passerelle = IP virtuelle .254)
     Équipement : PC VLAN10-RH (onglet Command Prompt)
     Commande : ipconfig /all
     Fichier : images/16-pc-rh-ipconfig.png -->
![Configuration IP d'un poste RH](images/16-pc-rh-ipconfig.png)
<img width="1141" height="242" alt="Capture d&#39;écran 2026-12-08 110247" src="https://github.com/user-attachments/assets/5b3a57f7-1d0c-4955-9fa4-58f15c8ee68a" />

<img width="1189" height="293" alt="Capture d&#39;écran 2026-12-08 110341" src="https://github.com/user-attachments/assets/c70fe870-cf59-49f9-9fcd-a606574ac909" />

<img width="1127" height="289" alt="Capture d&#39;écran 2026-12-08 110423" src="https://github.com/user-attachments/assets/8f596dfc-9117-4cc2-b857-401d47d13ca5" />




---

### 6. Haute disponibilité de la passerelle (HSRP)

Les rôles sont répartis pour équilibrer la charge :

- **D1** : Active pour les VLAN 10 et 20 (priorité 110), Standby pour le VLAN 30
- **D2** : Active pour le VLAN 30 (priorité 110), Standby pour les VLAN 10 et 20
- **Preempt** activé : le switch prioritaire reprend son rôle dès son retour

<!-- 📸 CAPTURE 17 — États HSRP sur D1 (Active VLAN 10 et 20, Standby VLAN 30)
     Équipement : D1
     Commande : show standby brief
     Fichier : images/17-d1-standby-brief.png -->
![HSRP sur D1](images/17-d1-standby-brief.png)
<img width="1039" height="179" alt="Capture d&#39;écran 2026-12-08 110646" src="https://github.com/user-attachments/assets/9cf7ce8a-7758-4448-b63c-6e04ec198e9e" />


<!-- 📸 CAPTURE 18 — États HSRP sur D2 (Standby VLAN 10 et 20, Active VLAN 30)
     Équipement : D2
     Commande : show standby brief
     Fichier : images/18-d2-standby-brief.png -->
![HSRP sur D2](images/18-d2-standby-brief.png
<img width="888" height="173" alt="Capture d&#39;écran 2026-12-08 110722" src="https://github.com/user-attachments/assets/bf53e5b9-21df-4c7b-b400-727c61375b02" />


---

### 7. Routage dynamique OSPF

OSPF (processus 1, aire 0) est activé sur tous les équipements de couche 3. Les interfaces SVI sont déclarées **passives** : leurs réseaux sont annoncés sans émettre de paquets OSPF vers les postes. Les VLAN deviennent ainsi joignables depuis l'ISP.

<!-- 📸 CAPTURE 20 — Voisins OSPF de Core1
     Équipement : Core1
     Commande : show ip ospf neighbor
     Fichier : images/20-core1-ospf-neighbor.png -->
![Voisins OSPF de Core1](images/20-core1-ospf-neighbor.png)
<img width="999" height="175" alt="Capture d&#39;écran 2026-12-08 111259" src="https://github.com/user-attachments/assets/e21aa198-213d-4644-9952-5f56d142b756" />


<!-- 📸 CAPTURE 21 — Table de routage OSPF de D1
     Équipement : D1
     Commande : show ip route ospf
     Fichier : images/21-d1-route-ospf.png -->
![Table de routage OSPF de D2](images/21-d1-route-ospf.png)
<img width="935" height="398" alt="Capture d&#39;écran 2026-12-08 111335" src="https://github.com/user-attachments/assets/d2a2d34f-7ac1-4ccd-bc27-2c18376a2843" />


<!-- 📸 CAPTURE 22 — Table de routage de l'ISP (réseaux internes appris)
     Équipement : ISP
     Commande : show ip route
     Fichier : images/22-isp-ip-route.png -->
![Table de routage de l'ISP](images/22-isp-ip-route.png)
<img width="917" height="477" alt="Capture d&#39;écran 2026-12-08 111420" src="https://github.com/user-attachments/assets/b2dcc61b-e5c5-4300-98b6-088d21e4ac11" />

---

### 8. Sécurisation de la couche accès

Appliquée sur **chaque switch d'accès** :

- **Port-security** : 2 adresses MAC maximum par port (accès + voix), adresses apprises mémorisées (sticky), port coupé en cas de violation (`shutdown`)
- **PortFast** : passage immédiat des ports d'accès en forwarding
- **BPDU Guard** : coupe le port si un switch non autorisé y est branché
- **Ports inutilisés** : placés dans le VLAN 99 et désactivés

<!-- 📸 CAPTURE 23 — Configuration complète d'un port d'accès (VLAN, port-security, PortFast, BPDU Guard)
     Équipement : Switch0
     Commande : show running-config interface fa0/1
     Fichier : images/23-switch0-running-config-fa01.png -->
![Configuration du port fa0/1](images/23-switch0-running-config-fa01.png)
<img width="1047" height="173" alt="Capture d&#39;écran 2026-12-08 111808" src="https://github.com/user-attachments/assets/c04cd5e2-0d8a-4d21-8ed2-0fade54bb3b7" />


<!-- 📸 CAPTURE 24 — Résumé de la sécurité de port
     Équipement : Switch0
     Commande : show port-security
     Fichier : images/24-switch0-port-security.png -->
![Résumé port-security](images/24-switch0-port-security.png)
<img width="953" height="216" alt="Capture d&#39;écran 2026-12-08 111853" src="https://github.com/user-attachments/assets/2a45c7f1-f69b-49d4-9a6f-1f8b5dd1a68c" />


<!-- 📸 CAPTURE 25 — Détail du port-security sur un port PC (max 2, violation shutdown, MAC sticky)
     Équipement : Switch0
     Commande : show port-security interface fa0/1
     Fichier : images/25-switch0-port-security-fa01.png -->
![Port-security sur fa0/1](images/25-switch0-port-security-fa01.png)
<img width="859" height="326" alt="Capture d&#39;écran 2026-12-08 112004" src="https://github.com/user-attachments/assets/a905cd34-f5de-4d4c-9300-7475d1e05d43" />

<!-- 📸 CAPTURE 26 — PortFast et BPDU Guard actifs sur un port d'accès
     Équipement : Switch0
     Commande : show spanning-tree interface fa0/1 detail
     Fichier : images/26-switch0-portfast-bpduguard.png -->
![PortFast et BPDU Guard sur fa0/1](images/26-switch0-portfast-bpduguard.png)
<img width="921" height="323" alt="Capture d&#39;écran 2026-12-08 112106" src="https://github.com/user-attachments/assets/5911285e-2351-48b0-ad32-a997c36db483" />


<!-- 📸 CAPTURE 27 — Ports inutilisés désactivés et placés en VLAN 99
     Équipement : Switch0
     Commande : show interfaces status
     Fichier : images/27-switch0-interfaces-status.png -->
![État des ports de A1](images/27-switch0-interfaces-status.png)
<img width="1009" height="489" alt="Capture d&#39;écran 2026-12-08 112159" src="https://github.com/user-attachments/assets/0705b06a-cc73-44e5-aa4c-84579c2ea487" />


---

## ✅ Tests et validation

### Test 1 — Communication inter-VLAN

Depuis un PC09 du VLAN 10 vers  PC10 du VLAN 20 puis du PC11 VLAN 30.

<!-- 📸 CAPTURE 28 — Ping RH → Comptabilité
     Équipement : PC VLAN10-RH (Command Prompt)
     Commande : ping <IP_PC_VLAN20>
     Fichier : images/28-ping-rh-compta.png -->
![Ping RH vers Account](images/28-ping-rh-compta.png)
<img width="990" height="322" alt="Capture d&#39;écran 2026-12-08 112519" src="https://github.com/user-attachments/assets/a9554e70-c314-4b3c-b7ee-278f5287f9f7" />


<!-- 📸 CAPTURE 29 — Ping RH → IT
     Équipement : PC VLAN10-RH (Command Prompt)
     Commande : ping <IP_PC_VLAN30>
     Fichier : images/29-ping-rh-it.png -->
![Ping RH vers IT](images/29-ping-rh-it.png)
<img width="934" height="318" alt="Capture d&#39;écran 2026-12-08 112634" src="https://github.com/user-attachments/assets/7a9f151f-c0ec-4c67-a4a5-c70495207747" />


### Test 2 — Accès au serveur FTP (Internet)

<!-- 📸 CAPTURE 30 — Ping vers le Server-FTP
     Équipement : PC VLAN30-IT (Command Prompt)
     Commande : ping <IP_Server-FTP>
     Fichier : images/30-ping-server-ftp.png -->
![Ping vers le serveur FTP](images/30-ping-server-ftp.png)
<img width="916" height="320" alt="Capture d&#39;écran 2026-12-08 112732" src="https://github.com/user-attachments/assets/b35b5a33-d80b-417e-a11b-40a818222f32" />


<!-- 📸 CAPTURE 31 — Chemin emprunté jusqu'au serveur
     Équipement : PC VLAN10-RH (Command Prompt)
     Commande : tracert <IP_Server-FTP>
     Fichier : images/31-tracert-server-ftp.png -->
![Traceroute vers le serveur FTP](images/31-tracert-server-ftp.png)
<img width="1020" height="243" alt="Capture d&#39;écran 2026-12-08 112835" src="https://github.com/user-attachments/assets/0301bc7e-096f-4ac6-a61d-d6d49aaeb4b9" />


### Test 3 — Basculement HSRP (panne de D1)

1. Ping continu depuis un PC09 du VLAN 10 vers le serveur FTP
2. Simulation de panne de D1 (arrêt de ses interfaces VLAN)
3. Vérifier que D2 devient **Active** et que le trafic reprend

<!-- 📸 CAPTURE 32 — Ping continu pendant la panne
     Équipement : PC VLAN10-RH (Command Prompt)
     Commande : ping -t <IP_Server-FTP>
     (laisse tourner pendant la coupure de D1, puis capture l'écran)
     Fichier : images/32-ping-continu-bascule.png -->
![Ping continu pendant la bascule](images/32-ping-continu-bascule.png)

<img width="940" height="495" alt="Capture d&#39;écran 2026-12-08 113853" src="https://github.com/user-attachments/assets/364627c6-20d3-46a5-a13f-8d40579e3a8b" />


<!-- 📸 CAPTURE 33 — D2 devient Active pour le VLAN 10
     Équipement : D2
     Commande : show standby brief
     Fichier : images/33-d2-standby-apres-panne.png -->
![D2 devient Active](images/33-d2-standby-apres-panne.png)

<img width="750" height="233" alt="Capture d&#39;écran 2026-12-08 113933" src="https://github.com/user-attachments/assets/384ec09b-8dd7-4c3a-8e8f-d6bce5aafd2b" />


### Test 4 — Retour de D1 (preempt)

Une fois D1 rétabli, il reprend automatiquement le rôle Active grâce à `preempt`.

<!-- 📸 CAPTURE 34 — D1 reprend le rôle Active
     Équipement : D1
     Commande : show standby brief
     Fichier : images/34-d1-preempt-retour.png -->
![D1 reprend la main](images/34-d1-preempt-retour.png)

<img width="926" height="228" alt="Capture d&#39;écran 2026-12-08 114016" src="https://github.com/user-attachments/assets/05720c61-c355-4a1c-a75b-2d394ddfeaf2" />

### Démonstation en vidéo 

https://github.com/user-attachments/assets/12d76aba-d906-494c-9b92-3771952db6bb






### Test 5 — Violation de port-security

Un troisième appareil (MAC différente) est branché sur un port d'accès déjà limité à 2 adresses : le port passe en **err-disabled**.

<!-- 📸 CAPTURE 35 — Port coupé après violation
     Équipement : Switch0
     Commande : show interfaces status err-disabled
     Fichier : images/35-switch0-err-disabled.png -->
![Port en err-disabled](images/35-switch0-err-disabled.png)
<img width="945" height="319" alt="Capture d&#39;écran 2026-12-08 115802" src="https://github.com/user-attachments/assets/ad2d845d-9aa4-4af5-ae39-89cdc3f0ab74" />


### Synthèse des résultats

| Test | Résultat attendu | Statut |
|---|---|---|
| Inter-VLAN RH / Account / IT | Ping réussi | ✅ |
| Accès au serveur FTP | Ping réussi | ✅ |
| Bascule HSRP (panne de D1) | D2 prend le relais, reprise du trafic | ✅ |
| Retour de D1 (preempt) | D1 reprend le rôle Active | ✅ |
| Violation port-security | Port en err-disabled | ✅ |

---

## 🚀 Pistes d'amélioration

- Aligner la racine du spanning-tree sur le rôle HSRP (D1 racine des VLAN 10 et 20, D2 racine du VLAN 30)
- Ajouter **DHCP Snooping** et **Dynamic ARP Inspection** contre le rogue DHCP et l'ARP spoofing
- Mettre en place **SSH**, une authentification centralisée **AAA** et des mots de passe chiffrés
- Authentifier OSPF (MD5 / SHA) entre les équipements
- Mettre en place du NAT/PAT vers l'ISP et des ACL de filtrage inter-VLAN
- Superviser avec SNMP et centraliser les journaux avec Syslog

---

## 👤 Auteur

**Rock Dannon** — Ingénieur Réseaux & Télécommunications
🔗 [LinkedIn](https://www.linkedin.com/in/rock-dannon)

---

⭐ *Ce projet fait partie de ma série de labs d'administration réseau et de cybersécurité.*
