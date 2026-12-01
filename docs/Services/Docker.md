# Documentation Technique : Conteneurisation et Déploiement Docker — Projet SportLudique

---

## 1. Contexte et Objectifs
Cette documentation détaille la mise en place, l'installation et le déploiement de l'application web **SportLudique** (interface web PHP et serveur temps réel Socket.IO sous Node.js) via **Docker** et **Docker Compose**.

* **Répertoire de travail sur la VM :** `/opt/socket.io-eleve`
* **Utilisateur système :** `adminma` (`vmdocker`)
* **Ports exposés :**
  * `8000` : Interface web front-end (PHP)
  * `3000` : Serveur temps réel / multijoueur (Node.js / Socket.IO)

---

## 2. Installation de Docker Engine et Docker Compose

Avant de déployer l'application, il est nécessaire d'installer le moteur Docker ainsi que le plugin Docker Compose sur le serveur Linux (Debian / Ubuntu).

### 2.1. Prérequis et ajout du dépôt officiel Docker
```bash
# Mise à jour des paquets et installation des dépendances
sudo apt update
sudo apt install -y ca-certificates curl gnupg

# Ajout de la clé GPG officielle de Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Ajout du dépôt Docker aux sources APT (remplacer 'debian' par 'ubuntu' si nécessaire)
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### 2.2. Installation des paquets Docker
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 2.3. Gestion des droits utilisateur et vérification
Pour éviter d'utiliser `sudo` à chaque commande Docker avec l'utilisateur `adminma` :
```bash
sudo usermod -aG docker adminma
newgrp docker

# Vérification des versions installées
docker --version
docker compose version
```

---

## 3. Architecture de l'Application

L'infrastructure repose sur une architecture **multi-conteneurs** orchestrée par Docker Compose, construite à partir d'un **Dockerfile multi-stage** unique :

| Service | Image de base | Rôle | Port Hôte : Conteneur |
| :--- | :--- | :--- | :--- |
| **`web`** | `php:8.5-cli-alpine` | Serveur web embarqué PHP hébergeant l'interface utilisateur (`index.php`, `style.css`, `script.js`). | `8000:8000` |
| **`socket`** | `node:24-alpine` | Serveur Node.js exécutant le backend multijoueur temps réel (`multijoueur/server.js`). | `3000:3000` |

---

## 4. Fichiers de Configuration

> **Note sur l'organisation des rôles (Dev / Ops) :**  
> Dans un workflow professionnel standard, les fichiers `Dockerfile` et `compose.yaml` sont **fournis directement par l'équipe de développement** avec le code source de l'application. L'administrateur système et réseau a pour mission de préparer l'environnement d'accueil, de vérifier la sécurité et la cohérence des configurations (ports exposés, utilisateurs non-root, variables d'environnement), puis d'assurer le déploiement et le maintien en condition opérationnelle.

### 4.1. Arborescence du projet (`/opt/socket.io-eleve`)
```text
/opt/socket.io-eleve/
├── compose.yaml
├── Dockerfile
├── index.php
├── style.css
├── script.js
├── package.json
├── package-lock.json
└── multijoueur/
    └── server.js
```

### 4.2. Le `Dockerfile` (Multi-stage)
Ce fichier définit deux cibles (`AS web` et `AS socket`) basées sur des images **Alpine Linux** légères afin de réduire la surface d'attaque et l'empreinte disque :

```dockerfile
# --- Étape 1 : Service Web (PHP) ---
FROM php:8.5-cli-alpine AS web
WORKDIR /app
COPY index.php style.css script.js ./
ENV SOCKET_IO_SAME_ORIGIN=1
EXPOSE 8000
CMD ["php", "-S", "0.0.0.0:8000"]

# --- Étape 2 : Service Temps Réel (Node.js / Socket.IO) ---
FROM node:24-alpine AS socket
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY multijoueur/server.js ./multijoueur/server.js
USER node
EXPOSE 3000
CMD ["node", "multijoueur/server.js"]
```

**Points clés de sécurité et d'optimisation :**
* **`npm ci --omit=dev`** : Installe uniquement les dépendances de production de manière déterministe via `package-lock.json`.
* **`USER node`** : Le processus Node.js s'exécute avec un utilisateur restreint (`node`) et non en `root`.
* **`0.0.0.0:8000`** : Le serveur PHP écoute sur toutes les interfaces réseau du conteneur pour permettre la redirection de port depuis l'hôte.

### 4.3. Le fichier d'orchestration (`compose.yaml`)
Ce fichier orchestre le build et le lancement simultané des deux conteneurs en ciblant chaque *stage* du `Dockerfile` :

```yaml
services:
  web:
    build:
      context: .
      target: web
    ports:
      - "8000:8000"

  socket:
    build:
      context: .
      target: socket
    ports:
      - "3000:3000"
```

---

## 5. Déploiement et Exploitation

Se placer dans le répertoire du projet avant d'exécuter les commandes suivantes :
```bash
cd /opt/socket.io-eleve
```

### 5.1. Construction et démarrage des services
```bash
# Construire les images et démarrer les conteneurs en arrière-plan (mode détaché)
docker compose up -d --build
```

### 5.2. Supervision et maintenance courante
* **Vérifier l'état des conteneurs et les redirections de ports :**
  ```bash
  docker compose ps
  ```
* **Consulter les logs en temps réel (débogage PHP ou Socket.IO) :**
  ```bash
  docker compose logs -f
  # Ou pour un service spécifique :
  docker compose logs -f socket
  ```
* **Arrêter et supprimer les conteneurs (sans supprimer les images) :**
  ```bash
  docker compose down
  ```
* **Redémarrer un service après modification :**
  ```bash
  docker compose restart web
  ```

---

## 6. Validation et Tests Réseau

Une fois les conteneurs démarrés (`Up`), vérifier l'accessibilité depuis le poste client ou le réseau local en utilisant l'adresse IP de la VM (`<IP_VMDOCKER>`) :

1. **Test de l'interface Web (Port 8000) :**
   * Navigateur : `http://<IP_VMDOCKER>:8000`
   * Ligne de commande : `curl -I http://localhost:8000` (doit retourner un code HTTP `200 OK`).
2. **Test du serveur Socket.IO (Port 3000) :**
   * Vérifier que le port est en écoute sur la machine hôte : `ss -tulpn | grep -E '8000|3000'`
   * Vérifier dans la console développeur du navigateur (onglet *Réseau / WS*) que la connexion WebSocket s'établit sans erreur sur le port `3000`.