# FICHE DE TESTS – SEMAINE 2
## Projet Purple SOC – Attack Lab

### 1. Informations sur l'environnement

| Élément | Configuration |
|---|---|
| Machine attaquante | Kali Linux |
| Adresse IP attaquante | 192.168.10.20 |
| Machine cible | Ubuntu Linux |
| Adresse IP cible | 192.168.10.10 |
| Application cible | DVWA |
| Réseau | SOC-LAB (Internal Network) |
| Interface de capture | eth0 |

---
## 2. Schéma de l'architecture réseau

Le schéma suivant présente l'architecture réseau utilisée durant les tests de la deuxième semaine.

L'environnement comprend deux machines virtuelles connectées au réseau interne `SOC-LAB` de VirtualBox :

- Kali Linux (`192.168.10.20`) : machine attaquante.
- Ubuntu Linux (`192.168.10.10`) : machine cible hébergeant DVWA.

Le réseau est isolé d'Internet afin de garantir que les expérimentations restent limitées à l'environnement du laboratoire.

**Figure 1 : Schéma de l'architecture réseau initiale de l'Attack Lab**

![Schéma de l'architecture réseau](screenshots/Schéma%20du%20réseau%20Purple%20SOC%20isolé.png)

*Remarque : cette architecture est identique à celle mise en place et documentée durant la première semaine. Wazuh n'est pas encore intégré à cette étape.*
### TEST 01 – Scan des ports TCP

| Champ | Description |
|---|---|
| Date | 13/12/2026 |
| Heure | 11:51 (17:51 heure réelle) |
| Attaque / Test | Reconnaissance réseau – Scan des ports TCP |
| Commande | `nmap 192.168.10.10` |
| Résultat attendu | Identifier les ports TCP ouverts et fermés de la machine cible. |
| Résultat observé | La machine cible est accessible. Le port 80/tcp est ouvert. Les 999 autres ports analysés sont fermés. |
| Alerte observée | Non applicable : Wazuh n'est pas encore intégré au laboratoire. |
| Sévérité | Non évaluée. |

**Preuve :** capture d'écran du premier scan Nmap.

![Capture nmap 192.168.10.10](screenshots/nmap-vm-up.png)

---

### TEST 02 – Identification des versions des services

| Champ | Description |
|---|---|
| Date | 13/12/2026 |
| Heure | 12:00 (18:00 heure réelle) |
| Attaque / Test | Identification des services et de leurs versions |
| Commande | `nmap -sV 192.168.10.10` |
| Résultat attendu | Identifier les services actifs et leurs versions sur les ports ouverts. |
| Résultat observé | Le service HTTP a été identifié sur le port 80/tcp. Le serveur web détecté est Apache httpd 2.4.58 (Ubuntu). |
| Alerte observée | Non applicable : Wazuh n'est pas encore intégré au laboratoire. |
| Sévérité | Non évaluée. |

**Preuve :** capture d'écran du résultat Nmap avec identification de version.

![Capture nmap -sV 192.168.10.10](screenshots/nmap%20-sV.png)

---

### TEST 03 – Observation du trafic TCP avec Wireshark

| Champ | Description |
|---|---|
| Date | 13/12/2026 |
| Heure | 12:05 (18:05 heure réelle) |
| Attaque / Test | Capture et analyse du trafic généré par le scan Nmap |
| Commande | `nmap -sV 192.168.10.10` |
| Résultat attendu | Observer les échanges TCP entre Kali et Ubuntu, notamment les paquets SYN, SYN/ACK et RST/ACK. |
| Résultat observé | Un Three-Way Handshake complet a été observé pour le port 80. Pour les ports fermés, Ubuntu a répondu aux demandes SYN avec des paquets RST/ACK. |
| Alerte observée | Non applicable : Wazuh n'est pas encore intégré au laboratoire. |
| Sévérité | Non évaluée. |

**Informations sur la capture :**

- Interface : `eth0`
- Adresse source : `192.168.10.20`
- Adresse cible : `192.168.10.10`
- Fichier : `nmap_scan_semaine2.pcapng`

**Preuve :** capture d'écran Wireshark montrant les échanges TCP.

![](screenshots/wireshark.png)

---

## 3. Bilan des tests

Les premiers tests ont permis de :

- Identifier les ports ouverts et fermés de la machine Ubuntu.
- Détecter le serveur Apache et sa version.
- Observer le fonctionnement du Three-Way Handshake TCP.
- Identifier les réponses RST/ACK correspondant aux ports fermés.
- Enregistrer le trafic réseau dans un fichier PCAPNG pour une analyse ultérieure.

**Remarque :** la détection et la classification des alertes de sécurité seront étudiées après l'intégration de Wazuh.

## 4. Analyse des paquets TCP avec Wireshark

### 4.1. Objectif

Analyser les échanges TCP générés lors des scans Nmap afin de comprendre comment la machine cible réagit aux tentatives de connexion sur ses différents ports.

### 4.2. Analyse de la communication TCP

L'observation des paquets dans Wireshark montre deux comportements distincts :

**Cas 1 : Port 80 ouvert**

Le port 80 (HTTP) est le seul port qui accepte la connexion TCP. L'établissement de la connexion suit les trois étapes du *Three-Way Handshake* :

1. **SYN** : Kali (`192.168.10.20`) envoie une demande de connexion au port 80 de la machine Ubuntu (`192.168.10.10`).
2. **SYN, ACK** : Ubuntu répond pour accepter la demande de connexion.
3. **ACK** : Kali confirme la réception de la réponse.

La connexion TCP est alors établie avec succès.

**Cas 2 : Autres ports fermés**

Pour les autres ports testés, Ubuntu répond par un paquet **RST, ACK** (*Reset, Acknowledgment*).

Cette réponse signifie que le port ciblé est fermé et qu'aucun service n'accepte la connexion. La connexion TCP n'est donc pas établie.

### 4.3. Interprétation des résultats

L'analyse confirme les résultats du scan Nmap :

- Le port 80 est ouvert et accepte les connexions TCP.
- Les autres ports testés sont fermés et rejettent les tentatives de connexion avec des paquets RST, ACK.
- Le comportement observé est cohérent avec le fonctionnement normal du protocole TCP.

**Conclusion :** L'analyse Wireshark permet de confirmer visuellement que seul le port 80 établit une connexion TCP complète avec la machine cible, tandis que les autres ports répondent par une réinitialisation de la connexion (RST, ACK).

### 4.4. Preuves

- Fichier de capture : `nmap_scan_semaine2.pcapng`
- Interface réseau observée : `eth0`
- Adresse IP source : `192.168.10.20`
- Adresse IP destination : `192.168.10.10`
- Filtre Wireshark : `ip.addr == 192.168.10.10`

![](screenshots/3-way-handshake-80.png)

![](screenshots/wireshark-ip-filtered.png)
