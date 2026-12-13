# ⚙️ Configuration de l'Infrastructure & Déploiement Wazuh

## 1. Topologie Réseau (VMware Workstation Pro)
Pour isoler les simulations d'attaques tout en permettant la mise à jour des paquets, les machines virtuelles utilisent une double configuration réseau :
* **Carte 1 (NAT) :** Accès Internet pour les mises à jour système et l'installation des paquets Wazuh.
* **Carte 2 (Host-Only - VMnet1) :** Réseau interne dédié aux communications entre l'attaquant (Kali), les endpoints et le serveur Wazuh.

## 2. Déploiement du serveur central (Wazuh All-in-One)
* Installation des composants centraux : **Wazuh Indexer**, **Wazuh Server (Manager)** et **Wazuh Dashboard**.
* Vérification de l'état des services :
  ```bash
  sudo systemctl status wazuh-manager
  sudo systemctl status wazuh-indexer
  sudo systemctl status wazuh-dashboard
