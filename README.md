# Purple SOC – Groupe 1

**Basic SIEM Setup, puis Attack & Detect Lab**

Nous installons un SIEM Wazuh qui centralise les journaux de plusieurs machines et génère des alertes. Nous attaquons ensuite une application vulnérable (DVWA) dans un réseau isolé, pour vérifier que chaque attaque est détectée.

Projet de 12 semaines, du 9 décembre 2026 au 2 mars 2027. Notre SIEM et notre laboratoire servent de base aux groupes 2 et 3.

## Équipe

| Membre | Nom | Rôle (semaines 1 à 5) |
|---|---|---|
| A | Chahd Chalghoum | Serveur SIEM |
| B | Emna Ben Tekaya | Laboratoire et attaques |
| C | Anas Souissi | Agents et tableau de bord |

Les rôles tournent en semaine 6.

## Architecture

Trait plein : en place. Pointillés : prévu.

```mermaid
flowchart LR
    subgraph LAB["Réseau interne isolé SOC-LAB (192.168.10.0/24)"]
        KALI["Kali Linux<br/>192.168.10.20<br/>attaquant"]
        DVWA["Ubuntu + DVWA<br/>192.168.10.10<br/>cible"]
    end
    WAZUH["Serveur Wazuh 4.14<br/>Ubuntu Server 24.04"]
    LINUX["anas-ubuntu (Linux)<br/>agent Wazuh 4.14.11"]
    WIN["Machine Windows<br/>agent Wazuh"]

    KALI -->|"scans et attaques"| DVWA
    DVWA -.->|"journaux, semaine 3"| WAZUH
    LINUX -->|"agent actif"| WAZUH
    WIN -.->|"journaux, semaine 3"| WAZUH
```

Le serveur Wazuh est pour l'instant en dehors du réseau isolé. Il rejoindra `SOC-LAB` en semaine 3.

## Documentation

| Document | Contenu | Membre |
|---|---|---|
| [INSTALL.md](MembreA/INSTALL.md) | Installer le serveur Wazuh, ouvrir le tableau de bord, dépanner | A |
| [Documentation, semaine 1](Membre-B/Documentation-Semaine-1.md) | Laboratoire, réseau isolé, DVWA, instantanés | B |
| [Fiche de tests, semaine 2](Membre-B/test-scan-semaine-2.md) | Scans Nmap et analyse Wireshark | B |
| [Capture réseau](Membre-B/nmap_DVWA.pcapng) | Trafic du scan, à ouvrir avec Wireshark | B |
| [Rapport d'avancement](documentation/Membre%20c) | Agents Wazuh et éléments à surveiller | C |

## Par où commencer

1. **Serveur SIEM :** suivre [INSTALL.md](MembreA/INSTALL.md), puis ouvrir `https://127.0.0.1:8443` sur le PC où tourne la machine virtuelle.
2. **Laboratoire :** suivre la [documentation de la semaine 1](Membre-B/Documentation-Semaine-1.md), puis vérifier l'isolement avant tout test.
3. **Tests :** remplir la [fiche de tests](Membre-B/test-scan-semaine-2.md) à chaque attaque.

## Avancement

Mis à jour le 20 décembre 2026 (check-up n°1).

- [x] Serveur Wazuh installé, tableau de bord accessible ([capture](MembreA/captures/2026-12-12_dashboard-wazuh.png.png))
- [x] Réseau isolé avec Kali et DVWA
- [x] Premiers scans Nmap et capture Wireshark
- [x] Premier agent Linux actif ([capture](documentation/Screenshot%20from%202026-12-20%2016-23-23.png))
- [ ] Agent Windows (semaine 3)
- [ ] Wazuh relié à `SOC-LAB` (semaine 3)
- [ ] Export de la machine virtuelle et page sur l'API pour le groupe 3 (semaine 3)
- [ ] Attaques : scan Nmap et force brute (semaine 3), injection SQL et XSS (semaine 4)
- [ ] Tableau de bord personnalisé et guide utilisateur (semaine 4)
- [ ] Rapport attaque → alerte et passation au groupe 2 (semaine 5)

## Règles de sécurité

- Aucune attaque en dehors du laboratoire.
- Le laboratoire reste coupé d'Internet et du réseau local pendant les tests.
- Aucun mot de passe ni clé dans ce dépôt.
- Un instantané avant toute modification importante.
- Un seul membre modifie la configuration de Wazuh à la fois.

## Outils

Wazuh 4.14, Ubuntu Server 24.04 LTS, VirtualBox, Kali Linux, DVWA, Nmap, Wireshark, Windows (version d'évaluation).
