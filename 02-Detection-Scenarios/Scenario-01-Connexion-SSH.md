# 🔍 Scénario 01 — Détection d'accès distant SSH et suivi de session (PAM)

## 1. Contexte & Objectif
* **Objectif :** Vérifier la remontée des logs en temps réel entre ma machine cible Debian (`debian-Enzo`) et le serveur Wazuh lors d'une connexion SSH depuis Kali Linux.
* **Technique MITRE ATT&CK :** Remote Services: SSH (`T1021.004`).
* **Date du test :** 5 décembre 2026.

## 2. Ce que j'ai fait (Simulation)
Depuis ma machine attaquante **Kali Linux**, j'ai ouvert une session SSH vers le serveur **Debian** (`192.168.56.20`), puis je l'ai fermée :

```bash
ssh enzo@192.168.56.20
exit
```

## 3. Ce que Wazuh a détecté (Logs & Preuves)
Dans l'interface **Wazuh Dashboard (Threat Hunting)**, trois alertes se sont déclenchées successivement sur l'agent `debian-Enzo` :

| Heure | Agent | Rule ID | Niveau | Description de l'alerte | Signification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `21:22:01` | `debian-Enzo` | **5715** | `3` | `sshd: authentication success.` | Mot de passe accepté par le serveur SSH. |
| `21:22:01` | `debian-Enzo` | **5501** | `3` | `PAM: Login session opened.` | Ouverture de la session utilisateur sur Debian. |
| `21:22:53` | `debian-Enzo` | **5502** | `3` | `PAM: Login session closed.` | Fermeture de la session (52 secondes plus tard). |

![Preuve détection Wazuh SSH](../scenario-01-wazuh.png)

## 4. Rapport d'analyse SOC & Remédiation
* **Analyse :** C'est une alerte de niveau 3 (informationnelle). Si l'adresse IP est celle d'un administrateur connu, c'est normal. En revanche, une connexion très courte (moins d'1 minute) depuis une IP inconnue peut indiquer un script automatisé ou un test d'intrusion.
* **Comment sécuriser le serveur :**
  1. Désactiver la connexion par mot de passe et utiliser uniquement des clés SSH.
  2. Interdire la connexion directe avec le compte `root`.
  3. Limiter l'accès au port 22 aux seules adresses IP autorisées.
