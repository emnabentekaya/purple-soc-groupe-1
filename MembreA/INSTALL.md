# INSTALL.md — Serveur SIEM Wazuh (Groupe 1)

> Responsable : Membre A (serveur SIEM)
> Dernière mise à jour : 21 décembre 2026
> Objectif : permettre à une personne extérieure au groupe de refaire l'installation seule.

---

## 1. Versions utilisées

| Élément | Version |
|---|---|
| Hyperviseur | Oracle VirtualBox 7.x |
| Système de la VM | Ubuntu Server 24.04.5 LTS (installateur 24.04.4) |
| ISO | `ubuntu-24.04.4-live-server-amd64.iso` |
| Wazuh | 4.14 (installation tout-en-un) |
| Machine hôte | Windows |

> ⚠️ Ne pas utiliser Kali ni Ubuntu Desktop pour le serveur : Wazuh ne recommande pas Kali, et la version Desktop est trop lourde.
> ⚠️ Ne pas passer en Ubuntu 26.04 (`do-release-upgrade`) : Wazuh supporte officiellement Ubuntu jusqu'à 24.04.

---

## 2. Création de la machine virtuelle

1. Télécharger l'ISO **Ubuntu Server** (fichier `live-server`) sur `releases.ubuntu.com/24.04`.
2. VirtualBox → **Nouvelle** :
   - Nom : `wazuh-server`
   - Image ISO : l'ISO Ubuntu Server
   - **Décocher « Proceed with Unattended Installation »** (sinon VirtualBox installe Ubuntu automatiquement, sans contrôle)
3. Matériel :
   - RAM : **4096 Mo** minimum
   - CPU : **2**
4. Disque : **50 Go**
5. Configuration → Affichage : mémoire vidéo **128 Mo**, contrôleur **VMSVGA**.

---

## 3. Installation d'Ubuntu Server

1. Démarrer la VM → GRUB : **Try or Install Ubuntu Server**.
2. Installer update available → **Continue without updating**.
3. Guided storage configuration :
   - Use an entire disk
   - **Décocher « Set up this disk as an LVM group »** (avec LVM, Ubuntu n'utilise que ~la moitié du disque)
   - Vérifier dans le résumé : `/` = ~50 Go en ext4
4. Profile : nom du serveur `wazuh-server`, utilisateur au choix.
5. Ubuntu Pro → **Skip for now**.
6. SSH : **cocher « Install OpenSSH server »**.
7. Featured snaps : ne rien cocher.
8. Fin : **Reboot Now**.

---

## 4. Mise à jour du système

```bash
sudo apt update && sudo apt upgrade -y
sudo reboot
```

> Pendant la mise à jour, une fenêtre demande la disposition du clavier : choisir celle du clavier réel (French pour AZERTY).

📸 **Instantané :** `ubuntu-propre-avant-wazuh`

---

## 5. Accès SSH depuis Windows (pour copier-coller les commandes)

1. VirtualBox → Configuration → Réseau → Adaptateur 1 (**NAT**) → Avancé → **Redirection de ports** :

| Nom | Protocole | Port hôte | Port invité |
|---|---|---|---|
| ssh | TCP | 2222 | 22 |

2. Dans la VM, s'assurer que SSH tourne :
```bash
sudo systemctl enable --now ssh
```
3. Depuis **PowerShell sur Windows** (pas dans la VM) :
```
ssh -p 2222 <utilisateur>@127.0.0.1
```

---

## 6. Vérification des ressources

```bash
free -h    # Mem total ≈ 3,8 Gi ou plus
nproc      # 2 ou plus
```

---

## 7. Installation de Wazuh (tout-en-un)

Commande officielle (Wazuh Quickstart, version 4.14) :

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

- `-a` = serveur + indexeur + tableau de bord sur la même machine.
- Durée observée : environ **___ minutes** *(à compléter)*.
- À la fin, le script affiche l'utilisateur `admin` et son mot de passe.

> 🔒 Le mot de passe **ne doit jamais** être écrit dans ce fichier ni dans le dépôt. Il est partagé en privé dans le groupe.

Retrouver les mots de passe si besoin :
```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

📸 **Instantané :** `wazuh-installe-ok`

---

## 8. Accès au tableau de bord

1. Ajouter une redirection de port :

| Nom | Protocole | Port hôte | Port invité |
|---|---|---|---|
| wazuh-web | TCP | 8443 | 443 |

2. Sur Windows, ouvrir : `https://127.0.0.1:8443`
3. Avertissement de certificat (auto-signé, normal) → Paramètres avancés → Continuer.
4. Connexion : utilisateur `admin` + mot de passe.

Résultat attendu : page **Overview**, « no agents registered », alertes du serveur lui-même (normal).

---

## 9. Accès à distance avec Tailscale (membres A et C)

Le serveur tourne sur le PC du membre A. Pour que C (et les autres) le joignent à distance **sans l'exposer sur Internet**, on utilise **Tailscale**, un VPN privé et chiffré : seules les personnes invitées accèdent au serveur.

> Remarque : l'adresse IP privée en mode pont (ex. `192.168.1.85`) ne fonctionne que sur le réseau local du membre A. Elle ne suffit pas pour un accès à distance.

### 9.1 Côté serveur (membre A)

1. Installer Tailscale dans la VM serveur :
```bash
curl -fsSL https://tailscale.com/install.sh | sh
```
> Clavier AZERTY : le `|` se tape avec **AltGr + 6**.

2. Connecter le serveur au compte Tailscale :
```bash
sudo tailscale up
```
Un lien `https://login.tailscale.com/a/...` s'affiche : l'ouvrir dans un navigateur sur le PC, se connecter, puis valider l'appareil **wazuhh-server**.
(Variante : `sudo tailscale up --qr` affiche un QR code à scanner avec un téléphone.)

3. Récupérer l'adresse Tailscale du serveur :
```bash
tailscale ip -4
```
Résultat attendu : une adresse en `100.x.x.x` (ici `100.67.141.107`).

4. Sur `login.tailscale.com/admin/machines`, ligne **wazuhh-server**, menu **⋯** :
   - **Disable key expiry** (sinon le serveur se déconnecte après un certain temps) ;
   - **Share…** → générer un lien d'invitation, **un lien par personne**, envoyé **en privé**.

> 🔒 Les liens d'invitation ne doivent jamais être mis dans le dépôt. Un lien qui a fuité se révoque depuis **Share…**.

Tailscale redémarre automatiquement avec la VM : l'adresse `100.x.x.x` reste la même.

### 9.2 Côté membre C (machine de l'agent)

1. Installer Tailscale :
   - dans la **VM Linux** qui portera l'agent :
     ```bash
     curl -fsSL https://tailscale.com/install.sh | sh
     sudo tailscale up
     ```
   - sur son **PC** (tailscale.com/download) pour ouvrir le tableau de bord.
2. Ouvrir le lien d'invitation reçu du membre A et l'accepter.
3. Vérifier que le serveur répond :
```bash
ping -c 3 100.67.141.107
```
4. Accès :
   - tableau de bord : `https://100.67.141.107` (certificat auto-signé → Paramètres avancés → Continuer) ;
   - agent Wazuh : version **4.14**, adresse du manager `100.67.141.107`, ports **1514/1515**.

### 9.3 Contraintes

- Le serveur n'est joignable que si **le PC du membre A et la VM sont allumés** : fixer des créneaux.
- Pour laisser tourner la VM sans fenêtre : VirtualBox → flèche à côté de **Démarrer** → **Démarrage sans affichage**.
- Désactiver la mise en veille du PC pendant les créneaux.

---

## 10. Arrêt et redémarrage

Arrêter proprement :
```bash
sudo poweroff
```
(ou VirtualBox → fermer → « Envoyer le signal d'extinction », jamais « Éteindre la machine »)

Redémarrer : démarrer la VM, **attendre 2 à 3 minutes** que Wazuh démarre, puis SSH et navigateur.

---

## 11. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Écran noir puis `Failed to start gdm.service` | ISO **Desktop** utilisée + installation automatique de VirtualBox | Télécharger l'ISO **live-server** et décocher l'installation automatique |
| `Login incorrect` après la mise à jour | Disposition du clavier changée pendant `apt upgrade` | Retaper le mot de passe avec la bonne disposition |
| `Connection refused` en SSH | Commande tapée dans la VM au lieu de Windows / redirection non enregistrée | Taper `ssh` dans PowerShell ; cliquer OK dans les deux fenêtres de configuration |
| Message « New release 26.04.1 available » | Ubuntu propose la mise à niveau | **Ignorer** : rester en 24.04 |
| IP `10.0.2.15` inutilisable par les autres membres | Mode NAT : adresse interne à VirtualBox | Passage en **Bridged Adapter** (IP `192.168.x.x`), puis Tailscale pour l'accès à distance |
| `ssh` vers l'IP en mode pont : *Connection timed out* | Liaison hôte ↔ VM en pont sur Wi-Fi | Travailler dans la fenêtre VirtualBox, ou passer par l'adresse Tailscale |
| `ip` non reconnu | Commande tapée dans Windows | Taper les commandes Linux après le prompt `chahd@wazuhh-server:~$` |

---

## 12. Prochaines étapes

- [x] Accès à distance par Tailscale
- [ ] Enregistrer le premier agent Linux (agent version 4.14, manager `100.67.141.107`)
- [ ] Créer un compte API en lecture seule pour le groupe 3
- [ ] Semaine 3 : exporter la VM (`.ova`) pour le groupe 3 + page « ajouter un agent / interroger l'API »
