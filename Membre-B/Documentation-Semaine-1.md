# Semaine 1 – Configuration de l'Attack Lab

## 1. Présentation du projet

L'objectif de l'Attack Lab est de mettre en place un environnement virtuel isolé permettant de simuler des attaques informatiques contrôlées contre une application web vulnérable.

Cet environnement sera ensuite intégré au serveur SIEM Wazuh afin de centraliser les événements de sécurité, analyser les alertes et évaluer la capacité de détection des attaques.

Le laboratoire est composé de deux machines virtuelles :

- **Kali Linux :** machine attaquante.
- **Ubuntu Linux :** machine victime hébergeant DVWA (Damn Vulnerable Web Application).

Toutes les expérimentations doivent être réalisées exclusivement dans cet environnement isolé.

## 2. Environnement de virtualisation et configuration du laboratoire

La plateforme de virtualisation utilisée est Oracle VirtualBox. Deux machines virtuelles ont été créées afin de mettre en place un environnement de test isolé.

| Machine | Système d'exploitation | Rôle | Adresse IP | Interface réseau |
|---|---|---|---|---|
| Attaquant | Kali Linux | Machine d'attaque | 192.168.10.20 | eth0 |
| Victime | Ubuntu Linux | Hébergement de DVWA | 192.168.10.10 | enp0s3 |

Les deux machines virtuelles sont connectées au même réseau **Internal Network**, nommé `SOC-LAB`, permettant leur communication sans accès direct au réseau local physique ni à Internet.

### Captures d'écran : Configuration réseau des machines virtuelles

**Capture 1 : Configuration du réseau interne SOC-LAB sur Kali Linux**

![ip-config-kali](screenshots/kali-isolation.png)

**Capture 2 : Configuration du réseau interne SOC-LAB sur Ubuntu Linux**

![ip-config-kali](screenshots/ubuntu-isolation.png)

---

## 3. Installation et configuration de DVWA

DVWA (Damn Vulnerable Web Application) a été installée sur la machine virtuelle Ubuntu.

### 3.1. Composants nécessaires

Les composants suivants ont été installés :

- **Apache2 :** serveur web permettant d'héberger l'application.
- **PHP :** environnement d'exécution de l'application.
- **MariaDB :** système de gestion de base de données.
- **Git :** outil utilisé pour récupérer le code source de DVWA.

### 3.2. Déploiement de l'application

Le code source de DVWA a été récupéré depuis son dépôt officiel :

https://github.com/digininja/DVWA

Le répertoire d'installation de l'application est :

`/var/www/html/dvwa`

**Capture d'écran 3 : Répertoire d'installation de DVWA sur Ubuntu**

![Répertoire d'installation de DVWA sur Ubuntu](screenshots/DVWA-intalled.png)

---

### 3.3. Configuration de la base de données

Une base de données MariaDB nommée `dvwa` a été créée.

Un utilisateur dédié nommé `dvwa` a également été configuré et autorisé à accéder à cette base de données.

Le fichier de configuration de la connexion à la base de données se trouve dans :

`/var/www/html/dvwa/config/config.inc.php`

L'initialisation de la base de données a ensuite été effectuée depuis la page de configuration de DVWA.

**Capture d'écran 4 : Configuration de la base de données DVWA**

![Configuration de la base de données DVWA](screenshots/db-setup.png)

### 3.4. Accès à l'application

L'application DVWA a été accessible localement depuis Ubuntu à l'adresse suivante :

`http://127.0.0.1/dvwa`

Elle a également été accessible à distance depuis Kali Linux via :

`http://192.168.10.10/dvwa`

Le compte applicatif par défaut de DVWA a été utilisé pour la première connexion.

**Capture d'écran 5 : Page de connexion de DVWA depuis Ubuntu**

![Page de connexion de DVWA depuis Ubuntu](screenshots/DVWA-login-ubuntu.png)

**Capture d'écran 6 : Accès à DVWA depuis Kali Linux**

![Accès à DVWA depuis Kali Linux](screenshots/dvwa-kali.png)

*Remarque : les mots de passe de la base de données et de l'application ne sont volontairement pas inclus dans cette documentation.*

---

## 4. Configuration du réseau

### 4.1. Création du réseau interne

Les deux machines virtuelles ont été connectées au même réseau interne VirtualBox nommé :

`SOC-LAB`

Cette configuration permet aux machines virtuelles de communiquer entre elles sans être directement connectées au réseau physique de l'ordinateur.

**Capture d'écran 7 : Configuration du réseau SOC-LAB sur Kali Linux**

![réseau SOC-LAB sur Kali Linux](screenshots/kali-isolation.png)

**Capture d'écran 8 : Configuration du réseau SOC-LAB sur Ubuntu**

![réseau SOC-LAB sur Ubuntu](screenshots/ubuntu-isolation.png)
### 4.2. Schéma de l'architecture réseau

Le schéma suivant présente l'architecture réseau initiale de l'Attack Lab. Les deux machines virtuelles communiquent à travers le réseau interne `SOC-LAB` de VirtualBox, sans accès direct à Internet ni au réseau physique.

**Figure 1 : Schéma de l'architecture réseau initiale de l'Attack Lab**

![Schéma de l'architecture réseau initiale](screenshots/Schéma%20du%20réseau%20Purple%20SOC%20isolé.png)

Cette architecture permet de réaliser des tests de reconnaissance et des simulations d'attaques dans un environnement contrôlé et isolé.
### 4.3. Configuration des adresses IP statiques

Des adresses IPv4 statiques ont été configurées à travers les paramètres réseau de chaque système d'exploitation.

| Machine | Adresse IP | Masque de sous-réseau |
|---|---|---|
| Kali Linux | 192.168.10.20 | 255.255.255.0 |
| Ubuntu Linux | 192.168.10.10 | 255.255.255.0 |

Aucune passerelle par défaut ni aucun serveur DNS n'a été configuré pour ce réseau interne.

**Capture d'écran 9 : Configuration IP statique sur Kali Linux**

![Configuration IP statique sur Kali Linux](screenshots/kali-ip-config.png)

**Capture d'écran 10 : Configuration IP statique sur Ubuntu**

![Configuration IP statique sur Ubuntu](screenshots/ubuntu-ip-config.png)

### 4.4. Vérification de la connectivité entre les machines

La communication entre les deux machines a été testée dans les deux sens à l'aide de la commande `ping`.

Depuis Kali Linux :

```bash
ping -c 4 192.168.10.10
```

Depuis Ubuntu Linux :

```bash
ping -c 4 192.168.10.20
```

**Résultat :** Les deux tests ont réussi. Les machines peuvent donc communiquer correctement à travers le réseau interne `SOC-LAB`.

**Capture d'écran 11 : Test de connectivité depuis Kali vers Ubuntu**

![Test de connectivité depuis Kali vers Ubuntu](screenshots/connectivity-test-kali.png)

**Capture d'écran 12 : Test de connectivité depuis Ubuntu vers Kali**

![Test de connectivité depuis Ubuntu vers Kali](screenshots/connectivity-test-ubuntu.png)

### 4.5. Vérification de l'isolation Internet

La connectivité Internet a également été testée depuis les deux machines virtuelles à l'aide de la commande :

```bash
ping -c 4 1.1.1.1
```

**Résultat observé :** Les deux machines ont indiqué que le réseau était inaccessible (`Network is unreachable`).

Les adaptateurs réseau VirtualBox étaient configurés exclusivement sur le réseau interne `SOC-LAB`, sans connexion NAT ni accès réseau en mode Bridge.

Cette configuration permet donc aux machines de communiquer entre elles tout en restant isolées du réseau externe.

**Capture d'écran 13 : Vérification de l'absence de connexion Internet depuis Kali**

![Vérification de l'absence de connexion Internet depuis Kali](screenshots/kali-internet-ping.png)

**Capture d'écran 14 : Vérification de l'absence de connexion Internet depuis Ubuntu**

![Vérification de l'absence de connexion Internet depuis Ubuntu](screenshots/ping-internet-ubuntu.png)

---

## 5. Création des snapshots

Des snapshots ont été créés afin de sauvegarder l'état initial des machines virtuelles après leur installation et leur configuration.

| Machine virtuelle | Nom du snapshot |
|---|---|
| Ubuntu Linux | `DVWA-Clean-Installation` |
| Kali Linux | `Kali-Clean-Installation` |

Ces snapshots constituent des points de restauration permettant de retrouver l'état sauvegardé des machines en cas de problème pendant les prochaines expérimentations.

**Capture d'écran 15 : Snapshot de la machine virtuelle Ubuntu**

![](screenshots/ubuntu-snapshot.png)

**Capture d'écran 16 : Snapshot de la machine virtuelle Kali Linux**

![](screenshots/kali-snapshot.png)

---

## 6. Règles de sécurité et d'isolation

Les règles suivantes doivent être respectées pendant toute la durée du projet :

1. Toutes les attaques doivent être réalisées exclusivement contre les machines autorisées du laboratoire.
2. Aucune attaque ne doit être effectuée contre des systèmes externes.
3. Le laboratoire doit rester déconnecté du réseau physique et d'Internet pendant les simulations d'attaques.
4. Des snapshots doivent être créés avant toute modification importante de la configuration.
5. Les identifiants et les mots de passe ne doivent pas être publiés dans les dépôts GitHub.

---

## 7. Bilan de la première semaine

Les objectifs de la première semaine ont été atteints :

- [x] Création de la machine virtuelle Kali Linux.
- [x] Création de la machine virtuelle Ubuntu Linux.
- [x] Installation et initialisation de DVWA.
- [x] Configuration du réseau interne VirtualBox.
- [x] Configuration des adresses IP statiques.
- [x] Vérification de la communication entre les deux machines.
- [x] Accès à DVWA depuis Kali Linux.
- [x] Vérification de l'isolation Internet.
- [x] Création des snapshots initiaux.

**Statut :** Configuration initiale de l'Attack Lab terminée.

---


**Fin du rapport – Semaine 1**

**Projet :** Purple SOC – Attack Lab  
**Environnement :** VirtualBox, Kali Linux, Ubuntu Linux et DVWA  
**Réseau :** SOC-LAB