# 🛡️ Home Lab SOC / SIEM — Détection & Réponse aux Incidents avec Wazuh

Bienvenue sur mon portfolio technique dédié à la **cybersécurité défensive (Blue Team / SOC)**.  
Ce dépôt documente la conception de mon laboratoire virtualisé, le déploiement d'un SIEM **Wazuh**, mes scénarios de simulation d'attaques et d'analyse de logs, ainsi que mes synthèses de challenges CTF.

---

## 🎯 Objectifs du laboratoire
* Déployer et administrer une architecture SIEM opérationnelle en environnement virtualisé (**VMware Workstation Pro**).
* Simuler des techniques d'attaque courantes depuis **Kali Linux** (cartographiées sur le framework **MITRE ATT&CK**).
* Analyser la télémétrie, identifier les alertes critiques dans **Wazuh** et rédiger des règles de détection personnalisées (`local_rules.xml`).
* Appliquer une méthodologie d'analyste SOC (qualification d'alerte, investigation, remédiation).

---

## 🏗️ Architecture du Lab

L'infrastructure repose sur un réseau isolé (*Host-Only / NAT*) hébergé sur **VMware Workstation Pro** :

| Machine | Système d'Exploitation | Rôle dans le Lab | Composants clés |
| :--- | :--- | :--- | :--- |
| **Wazuh Server** | Ubuntu / Debian Server | Collecte, indexation et corrélation des logs | Wazuh Manager, Wazuh Indexer, Wazuh Dashboard |
| **Endpoint Cible** | Debian Linux / Windows | Machine surveillée (victime des simulations) | Wazuh Agent, SSH, Apache2 / Auditd |
| **Attaquant** | Kali Linux | Simulation d'intrusions et tests offensifs | Nmap, Hydra, Metasploit, scripts Python/Bash |

```mermaid
flowchart LR
    subgraph VMware["🖥️ VMware Workstation Pro (Réseau Host-Only : 192.168.56.0/24)"]
        direction LR
        Kali["🐉 Kali Linux 2026.3<br/>(Machine Attaquante)<br/>Nmap • Curl • SSH"]
        Debian["🐧 debian-Enzo<br/>(Endpoint Cible : 192.168.56.20)<br/>Apache2 • OpenSSH • Wazuh Agent"]
        Wazuh["🛡️ Ubuntu-SIEM<br/>(Serveur Central)<br/>Wazuh Manager • Indexer • Dashboard"]

        Kali -- "1. Attaques / Scans<br/>(Ports 22 & 80)" --> Debian
        Debian -- "2. Envoi des logs<br/>(Port 1514/TCP)" --> Wazuh
    end
```
Voir les détails de la configuration et de l'installation dans [01-Architecture-Setup/installation-notes.md](./01-Architecture-Setup/installation-notes.md).

---

## 📂 Structure du dépôt

* **[`01-Architecture-Setup/`](./01-Architecture-Setup/)** : Schéma réseau et notes de configuration des agents et du serveur Wazuh.
* **[`02-Detection-Scenarios/`](./02-Detection-Scenarios/)** : Rapports détaillés des scénarios d'attaques testés, logs associés et mesures de remédiation.
* **[`03-CTF-Writeups/`](./03-CTF-Writeups/)** : Notes techniques et enseignements tirés de mes challenges CTF (*TryHackMe Advent of Cyber*, *Root-Me*).

---

## 🔍 Scénarios de détection documentés

| # | Scénario d'attaque | Technique MITRE ATT&CK | Outils utilisés | Règles Wazuh (`Rule ID`) | Rapport complet |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **Accès distant SSH & suivi de session (PAM)** | `T1021.004` (Remote Services: SSH) | SSH / Kali Linux | `5715`, `5501`, `5502` | [Voir le rapport](./02-Detection-Scenarios/Scenario-01-Connexion-SSH.md) |
| **02** | **Reconnaissance réseau & énumération Web** | `T1595` / `T1595.003` (Active Scanning) | Nmap, Curl | `31101` (HTTP 400/404) | [Voir le rapport](./02-Detection-Scenarios/Scenario-02-Reconnaissance-Web.md) |

---

## 👤 À propos
**Moudassir Enzo ADJIBADE** — Étudiant en Cycle Ingénieur du Numérique (Cybersécurité & Monétique) à l'**ESAIP** (Angers).  
En recherche d'une **alternance Analyste SOC / Ingénieur Cybersécurité pour septembre 2027**.  
📫 [Mon profil LinkedIn](https://www.linkedin.com/in/enzo-adjibade-7243ba398/)
