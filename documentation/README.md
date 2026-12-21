# Membre C – Wazuh Agents

## 1. Objectif
Installation, configuration et vérification des agents Linux et Windows dans le serveur Wazuh du Groupe 1.

## 2. Environnement
- Wazuh version : 4.14
- Linux : Ubuntu 24.04.5 LTS
- Windows : Windows 11
- Agent Linux : anas-ubuntu
- Agent Windows : anas-win

## 3. Communication
- Port TCP 1514 : communication Agent / Manager.
- Port TCP 1515 : enregistrement des agents.

L'adresse IP du Manager et les informations d'accès sont communiquées séparément au Groupe 3 par un canal sécurisé.

## 4. Tests réalisés

| Test | Résultat |
|---|---|
| Connexion Linux Agent | Réussi |
| Connexion Windows Agent | Réussi |
| Windows Successful Login (4624) | Vérifié |
| File Integrity Monitoring (Rule 550) | Réussi |
| Process Creation (4688) | Vérifié |
| Failed Login (4625) | À confirmer |

## 5. File Integrity Monitoring
Un dossier de test `C:\Wazuh-Test` a été ajouté à la configuration Syscheck du Windows Agent.

Une modification du fichier `test.txt` a généré l'alerte :
- Rule ID : 550
- Description : Integrity checksum changed
- Level : 7

## 6. Process Monitoring
L'audit Windows Process Creation a été activé avec AuditPol.

L'événement 4688 a ensuite été vérifié dans Wazuh Threat Hunting.

## 7. Conclusion
Les agents Linux et Windows sont connectés au serveur Wazuh et transmettent leurs événements.

Les preuves des tests sont disponibles dans le dossier Screenshots.

La création du Dashboard personnalisé et la documentation utilisateur seront réalisées dans la prochaine phase.
