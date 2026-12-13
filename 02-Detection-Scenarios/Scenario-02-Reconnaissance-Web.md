# Scénario 02 — Reconnaissance réseau (Nmap) et énumération Web (Apache2)

## 1. Contexte & Objectif
* **Objectif :** Simuler la phase de reconnaissance d'un attaquant qui scanne les ports ouverts pour identifier les versions des services (SSH et Apache), puis tente d'accéder à des dossiers et fichiers sensibles inexistants ou restreints.
* **Techniques MITRE ATT&CK :** Active Scanning (`T1595`), Wordlist Scanning (`T1595.003`).
* **Date du test :** 5 décembre 2026.

## 2. Ce que j'ai fait (Simulation)
Depuis ma machine attaquante **Kali Linux**, j'ai exécuté deux commandes vers la cible **Debian** (`192.168.56.20`) :
1. **Scan de ports et détection de versions :** Identification des services actifs sur les ports `22` et `80` (`OpenSSH 10.0p2` et `Apache httpd 2.4.71`).
2. **Énumération de répertoires sensibles :** Envoi automatisé de requêtes HTTP vers des chemins critiques (`admin`, `login`, `phpmyadmin`, `wp-admin`, `.env`, `backup.zip`, `config.php`).

```bash
nmap -sV -p 22,80 192.168.56.20
for page in admin login phpmyadmin wp-admin .env backup.zip config.php; do curl -s -o /dev/null "[http://192.168.56.20/$page](http://192.168.56.20/$page)"; done
```

![Preuve exécution Nmap et Curl sur Kali](../scenario-02-kali.jpg)

## 3. Ce que Wazuh a détecté (Logs & Preuves)
Dans **Wazuh Dashboard (Threat Hunting)**, le scan et les requêtes HTTP ont généré **11 événements** simultanés sur l'agent `debian-Enzo` à `22:31:22` :

| Heure | Agent | Rule ID | Niveau | Description de l'alerte | Signification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `22:31:22` | `debian-Enzo` | **31101** | `5` | `Web server 400 error code.` | Tentative d'accès à une ressource inexistante ou interdite (erreur HTTP 400/404). |

![Preuve détection Wazuh Web 400](../scenario-02-wazuh.jpg)

## 4. Rapport d'analyse SOC & Remédiation
* **Analyse :** Il s'agit d'un **Vrai Positif (Reconnaissance active)**. Le déclenchement de 11 alertes `31101` en moins d'une seconde depuis une même source indique un script automatisé cherchant des failles ou des interfaces d'administration exposées. De plus, la bannière Apache révèle sa version exacte (`2.4.71`) lors du scan Nmap.
* **Comment sécuriser le serveur :**
  1. **Masquer la version d'Apache :** Ajouter `ServerTokens Prod` et `ServerSignature Off` dans `/etc/apache2/conf-available/security.conf` pour empêcher Nmap de lire la version précise.
  2. **Bloquer les scans automatisés :** Activer l'**Active Response** de Wazuh (ou **Fail2Ban**) pour bannir temporairement toute IP générant plus de 10 erreurs HTTP 400/404 en quelques secondes.
  3. **Protéger les fichiers sensibles :** Interdire l'accès web aux fichiers de configuration (`.env`, `.git`, sauvegardes `.zip`).
