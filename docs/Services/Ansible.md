# Automatisation de l'administration des postes Windows avec Ansible

**Ansible** est un outil d'automatisation permettant d'effectuer différentes opérations sur des machines distantes sans avoir besoin d'intervenir directement sur chacune d'entre elles.

---

## 1. Installation d'Ansible

Pour commencer, il faut installer Ansible sur le serveur Linux qui servira à administrer les postes Windows à distance :

```bash
sudo apt install ansible -y
```

Il est également nécessaire d'installer la collection Ansible dédiée à l'administration de Windows (si elle n'est pas déjà présente sur le serveur) :

```bash
ansible-galaxy collection install ansible.windows
```

> **Prérequis :** Pour permettre la communication avec Ansible, le service **WinRM** (*Windows Remote Management*) doit être activé et correctement configuré sur les postes Windows cibles.

---

## 2. Création de l'inventaire (`hosts.ini`)

Une fois l'installation terminée, créez un fichier d'inventaire nommé `hosts.ini`. Ce fichier renseigne les machines Windows ciblées ainsi que les informations de connexion via le protocole **WinRM**.

```ini
[postes_windows]
ORL-PC-001.orl.orleans.sportludique.fr

[postes_windows:vars]
ansible_user=administrateur@orl.orleans.sportludique.fr
ansible_password=VOTRE_MOT_DE_PASSE
ansible_connection=winrm
ansible_port=5985
ansible_winrm_transport=ntlm
ansible_winrm_server_cert_validation=ignore
```

* **`[postes_windows]` :** Regroupe les machines Windows ciblées.
* **`[postes_windows:vars]` :** Définit les paramètres de connexion communs (compte administrateur, mot de passe, protocole, port `5985` et méthode d'authentification `ntlm`).

---

## 3. Création des Playbooks

Un **Playbook** est un fichier au format **YAML** permettant d'enchaîner plusieurs tâches automatisées sur les machines déclarées dans l'inventaire.

### A. Déploiement d'un certificat racine Artica (`deploy_certificat.yml`)

Ce Playbook permet de déployer un certificat racine sur l'ensemble des postes cibles :

```yaml
---
- name: Déployer le certificat racine Artica sur le domaine
  hosts: postes_windows

  tasks:
    - name: Copier le certificat Artica sur le poste cible
      ansible.windows.win_copy:
        src: /etc/ansible/artica.crt
        dest: 'C:\Windows\Temp\artica.crt'

    - name: Importer le certificat dans les autorités racines de confiance
      ansible.windows.win_certificate_store:
        path: 'C:\Windows\Temp\artica.crt'
        store_location: LocalMachine
        store_name: Root
        state: present
```

#### Détail des opérations :
1. **Copie du fichier (`ansible.windows.win_copy`) :** Transfère le fichier `artica.crt` depuis le serveur Linux vers le répertoire temporaire de chaque poste Windows.
2. **Importation (`ansible.windows.win_certificate_store`) :** Installe le certificat dans le magasin Windows.
   * `LocalMachine` : Applique le certificat à toute la machine (tous les utilisateurs).
   * `Root` : Cible le magasin des *Autorités de certification racines de confiance*.
   * `state: present` : Garantit la présence du certificat.

---

### B. Configuration automatique du proxy Windows (`configuration_proxy.yml`)

Ce Playbook modifie directement le registre Windows pour imposer une configuration proxy globale :

```yaml
---
- name: Configurer le proxy Windows
  hosts: postes_windows
  gather_facts: false

  tasks:
    - name: Appliquer le proxy à toute la machine
      ansible.windows.win_regedit:
        path: HKLM:\SOFTWARE\Policies\Microsoft\Windows\CurrentVersion\Internet Settings
        name: ProxySettingsPerUser
        data: 0
        type: dword

    - name: Activer le proxy
      ansible.windows.win_regedit:
        path: HKLM:\SOFTWARE\Policies\Microsoft\Windows\CurrentVersion\Internet Settings
        name: ProxyEnable
        data: 1
        type: dword

    - name: Définir l'adresse du proxy
      ansible.windows.win_regedit:
        path: HKLM:\SOFTWARE\Policies\Microsoft\Windows\CurrentVersion\Internet Settings
        name: ProxyServer
        data: "172.28.141.6:3128"
        type: string
```

#### Détail des tâches (`ansible.windows.win_regedit`) :
* **`ProxySettingsPerUser` (`0`) :** Définit une configuration commune au niveau de la machine plutôt que par utilisateur.
* **`ProxyEnable` (`1`) :** Active l'utilisation du serveur proxy.
* **`ProxyServer` (`172.28.141.6:3128`) :** Renseigne l'adresse IP et le port du proxy.

> **Remarque :** Ces paramètres s'appliquent à l'ensemble des postes ciblés, sous réserve que les applications utilisent les paramètres système de Windows et qu'aucune stratégie de groupe (**GPO**) ne les écrase.

---

## 4. Exécution et tests

### Tester la communication
Avant de lancer un Playbook, vérifiez que le serveur Ansible communique bien avec les postes Windows :

```bash
ansible postes_windows -i hosts.ini -m ansible.windows.win_ping
```
*Si la connexion est fonctionnelle, Ansible retourne le statut **`pong`**.*

### Lancer les Playbooks
* **Pour déployer le certificat :**
  ```bash
  ansible-playbook -i hosts.ini deploy_certificat.yml
  ```
* **Pour configurer le proxy :**
  ```bash
  ansible-playbook -i hosts.ini configuration_proxy.yml
  ```

---

## Conclusion

L'utilisation d'Ansible permet de **centraliser et d'automatiser** l'administration d'un parc Windows intégré à un domaine Active Directory. Qu'il s'agisse de déployer des certificats ou de modifier le registre, les Playbooks assurent un déploiement homogène et un gain de temps considérable en limitant les interventions manuelles.

> **Bonne pratique de sécurité :** Pour éviter de stocker les mots de passe en clair dans le fichier `hosts.ini`, il est fortement recommandé de chiffrer les identifiants à l'aide d'**Ansible Vault**.