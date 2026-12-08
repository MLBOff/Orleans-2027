# Documentation Technique : Centralisation des Logs avec Syslog-ng

Ce document détaille l'architecture, la configuration pas à pas, les commandes de vérification ainsi que les problèmes rencontrés et leurs résolutions pour la mise en place du serveur central de journaux (`servlog`).

---

## 1. Architecture Globale

* **Serveur central (`servlog` - `172.28.141.7`)** : Héberge le service `syslog-ng`. Il écoute sur le port **514** (en **TCP** et **UDP**) et classe automatiquement les logs reçus dans `/var/log/distants/<NOM_MACHINE>/<AAAA-MM-JJ>.log`.
* **Clients Linux (ex. serveur DNS)** : Utilisent `rsyslog` pour transférer leurs journaux locaux vers `servlog` en TCP (`@@`).
* **Équipements réseau Cisco (ex. `ORLEANS-SW`)** : Envoient leurs alertes système et les changements d'état de toutes leurs interfaces vers `servlog` en UDP (`514`).

---

## 2. Configuration du Serveur Central (`servlog`)

### A. Principe de fonctionnement de `syslog-ng`
La configuration repose sur l'assemblage de 3 blocs principaux (comparables à un réseau de tuyauterie) :
1. **`source`** : Définit le point d'entrée des messages (ici, l'écoute réseau sur le port 514).
2. **`destination`** : Définit où et comment stocker les logs sur le disque dur.
3. **`log`** : Relie la `source` à la `destination` pour activer le flux.

### B. Fichier de configuration dédié
Afin de ne pas altérer le fichier principal `/etc/syslog-ng/syslog-ng.conf`, une configuration dédiée est placée dans `/etc/syslog-ng/conf.d/serveur.conf` :

```text
# 1. Écoute réseau en TCP (serveurs Linux) et UDP (équipements réseau) sur le port 514
source s_reseau {
    network(transport("tcp") port(514));
    network(transport("udp") port(514));
};

# 2. Stockage dynamique par nom d'hôte et par date avec création automatique des dossiers
destination d_fichiers_distants {
    file("/var/log/distants/${HOST}/${YEAR}-${MONTH}-${DAY}.log" create-dirs(yes));
};

# 3. Liaison entre la source et la destination
log {
    source(s_reseau);
    destination(d_fichiers_distants);
};
```

### C. Validation et activation
```bash
# 1. Vérifier que le fichier principal inclut bien le dossier conf.d
grep "conf.d" /etc/syslog-ng/syslog-ng.conf

# 2. Tester la syntaxe (aucun retour signifie que la syntaxe est valide)
sudo syslog-ng -s

# 3. Redémarrer le service pour charger la nouvelle configuration
sudo systemctl restart syslog-ng

# 4. Vérifier que syslog-ng écoute bien sur le port 514 (TCP et UDP)
sudo ss -tulnp | grep 514
```

*(Note : Si un pare-feu UFW est actif sur `servlog`, ouvrir les ports avec `sudo ufw allow 514/tcp` et `sudo ufw allow 514/udp`).*

---

## 3. Configuration des Clients Linux (ex. Serveur DNS)

Sur les distributions Linux récentes (Debian 12+, Ubuntu récent), `rsyslog` n'est plus installé par défaut (remplacé par `systemd-journald` qui ne gère pas l'envoi réseau natif).

### Installation et paramétrage de `rsyslog`
```bash
# 1. Installer le paquet rsyslog
sudo apt update && sudo apt install rsyslog -y

# 2. Configurer l'envoi vers servlog en TCP (@@ = TCP, @ = UDP)
echo "*.* @@172.28.141.7:514" | sudo tee /etc/rsyslog.d/envoi.conf

# 3. Redémarrer le service
sudo systemctl restart rsyslog

# 4. Envoyer un log de test
logger "TEST DE COMMUNICATION SYSLOG"
```

---

## 4. Configuration des Équipements Cisco (`ORLEANS-SW`)

### A. Activation de l'envoi Syslog et surveillance des interfaces
Par défaut, Cisco surveille l'ensemble de ses ports physiques et VLANs dès que le niveau de journalisation (`trap`) est configuré.

```cisco
enable
configure terminal

! 1. Définir l'IP du serveur central syslog-ng (UDP 514 par défaut)
logging host 172.28.141.7

! 2. Définir le niveau de gravité des logs envoyés (niveau 6 = informational)
logging trap informational

! 3. Forcer la remontée des changements d'état (UP/DOWN) sur tous les ports
logging event link-status global

! 4. Inclure la date et l'heure précises sur chaque message
service timestamps log datetime msec localtime show-timezone

end
write memory
```

### B. Configuration du fuseau horaire et de l'heure (sans serveur NTP)
```cisco
! 1. Configurer le fuseau horaire français (CET = UTC+1) et l'heure d'été (CEST)
configure terminal
clock timezone CET 1 0
clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
end

! 2. Régler l'heure en UTC (soit 1 heure de moins que l'heure d'hiver française)
clock set 15:53:00 8 Dec 2026

! 3. Vérifier l'heure affichée et sauvegarder
show clock
write memory
```

---

## 5. Problèmes Rencontrés et Résolutions (Troubleshooting)

Cette section récapitule les blocages survenus lors de la mise en place et la manière dont ils ont été résolus.

### Problème 1 : Absence de `rsyslog` sur les serveurs clients Linux
* **Symptôme** : Le dossier `/etc/rsyslog.d/` n'existait pas sur le serveur DNS.
* **Cause** : Les versions récentes de Debian/Ubuntu utilisent uniquement `systemd-journald` par défaut, qui ne peut pas envoyer de logs sur le réseau.
* **Résolution** : Installation du paquet `rsyslog` (`sudo apt install rsyslog -y`) pour relayer automatiquement les logs de `journald` vers `servlog`.

### Problème 2 : Dossier `/var/log/distants` inexistant sur `servlog`
* **Symptôme** : Aucun dossier créé dans `/var/log/` malgré la configuration en place sur les clients et le serveur.
* **Causes multiples** :
  1. Le dossier `/var/log/distants` est créé dynamiquement uniquement à la réception du **premier message valide**.
  2. La commande `sudo ss -tulnp | grep 514` ne renvoyait rien : `syslog-ng` n'avait pas été redémarré après la création du fichier `/etc/syslog-ng/conf.d/serveur.conf`.
* **Résolution** :
  1. Exécution de `sudo systemctl restart syslog-ng` pour forcer le chargement de `serveur.conf` et ouvrir l'écoute sur `0.0.0.0:514` (TCP et UDP).
  2. Génération d'un événement de test (`logger "TEST"` côté Linux ou entrée/sortie du mode `conf t` côté Cisco).

### Problème 3 : Doute sur la portée de la surveillance des ports Cisco
* **Symptôme** : Crainte que le switch ne surveille que le `Vlan1` à cause de la commande optionnelle `logging source-interface Vlan1`.
* **Explication & Résolution** : `logging source-interface` définit uniquement l'adresse IP d'expédition des paquets Syslog (utile sur un équipement multi-IP), et non les interfaces surveillées. La vérification via `show logging` a confirmé que les événements `%LINK-3-UPDOWN` et `%LINEPROTO-5-UPDOWN` de tous les ports (`FastEthernet1/0/x`, `2/0/x`) étaient bien journalisés. L'ajout de `logging event link-status global` garantit la remontée sur 100 % des ports.

### Problème 4 : Décalage d'une heure sur le switch Cisco (`+1h` de trop)
* **Symptôme** : `show clock` affichait `17:51 CET` au lieu de `16:51 CET`, et les logs portaient une date erronée (`*Apr 10`).
* **Cause** : En l'absence de serveur NTP, l'horloge interne était désynchronisée (`*`). De plus, sur Cisco IOS, la commande `clock set` attend toujours l'heure **UTC** et ajoute automatiquement `+1h` lorsque `clock timezone CET 1 0` est configuré.
* **Résolution** : Saisie de l'heure UTC (`clock set 15:53:00 8 Dec 2026`), permettant au switch d'afficher l'heure locale exacte (`16:53 CET`).

---

## 6. Aide-Mémoire des Commandes de Vérification

| Équipement | Action | Commande |
| :--- | :--- | :--- |
| **Serveur `servlog`** | Tester la syntaxe `syslog-ng` | `sudo syslog-ng -s` |
| **Serveur `servlog`** | Vérifier l'écoute sur le port 514 | `sudo ss -tulnp | grep 514` |
| **Serveur `servlog`** | Suivre les logs distants en direct | `tail -f /var/log/distants/*/*.log` |
| **Client Linux** | Envoyer un message de test | `logger "TEST"` |
| **Client Linux** | Vérifier l'état de `rsyslog` | `sudo systemctl status rsyslog` |
| **Switch Cisco** | Vérifier l'état de l'envoi Syslog | `show logging` |
| **Switch Cisco** | Vérifier l'heure et le fuseau horaire | `show clock` |
