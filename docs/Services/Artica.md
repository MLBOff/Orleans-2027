# Installation et configuration d'Artica 4.5 sous Debian

## Table des matières
1. [Présentation](#1-présentation)
2. [Importation des listes noires (Blacklist)](#2-importation-des-listes-noires-blacklist)
   * [Méthode 1 : Mise à jour automatique](#21-méthode-1--mise-à-jour-automatique-des-catégories)
   * [Méthode 2 : Importation manuelle](#22-méthode-2--importation-manuelle)
3. [Création des règles de filtrage web](#3-création-des-règles-de-filtrage-web)
   * [Créer une nouvelle règle](#31-créer-une-nouvelle-règle)
   * [Différence entre Blacklist et Whitelist](#32-différence-entre-blacklist-et-whitelist)
   * [Construire les règles de filtrage web](#33-construire-les-règles-de-filtrage-web)
   * [Vérifier les bases utilisées](#34-vérifier-les-bases-utilisées)
   * [Tester les règles de filtrage](#35-tester-les-règles-de-filtrage)
4. Configuration SSL / HTTPS *(à compléter)*
5. Configuration des ports du proxy *(à compléter)*

---

## 1. Présentation

Artica est une solution permettant notamment de gérer un serveur proxy, de contrôler l'accès à Internet et de filtrer les sites web consultés par les utilisateurs.

Cette documentation présente les principales étapes de configuration d'Artica 4.5 sous Debian.

Les opérations abordées sont les suivantes :
* Importation de listes noires (Blacklist).
* Création de règles de filtrage web.
* Configuration du filtrage HTTPS avec déchiffrement SSL/TLS.
* Configuration des ports du proxy.
* Vérification du bon fonctionnement du filtrage.

> **Remarque :** Les notes initiales concernent principalement la configuration d'Artica 4.5. Les commandes d'installation du logiciel sous Debian ne sont pas détaillées dans cette documentation. Elles devront être ajoutées afin d'obtenir une procédure d'installation complète.

---

## 2. Importation des listes noires (Blacklist)

Une **Blacklist** est une liste contenant des sites web dont l'accès doit être interdit aux utilisateurs. Il est possible d'utiliser les listes fournies par l'**Université Toulouse Capitole (UT Capitole)**.

Deux méthodes permettent d'importer ces listes dans Artica :
* La mise à jour automatique des catégories.
* L'importation manuelle des catégories.

### 2.1. Méthode 1 : Mise à jour automatique des catégories

Cette méthode consiste à demander directement à Artica de récupérer les listes depuis le serveur de l'université.

#### Procédure
1. Accéder aux paramètres de mise à jour des listes.
2. Rechercher la configuration des mises à jour des catégories.
3. Renseigner l'URL suivante :
   ```text
   http://ut-capitole.fr
   ```
4. Enregistrer la configuration.
5. Lancer ou programmer la mise à jour.
6. Vérifier que les catégories ont bien été récupérées.

#### Explication
Le fichier `all.tar.gz` est une archive compressée contenant plusieurs catégories de sites web. Ces catégories permettent de classer les sites selon leur contenu :
* Publicité.
* Jeux.
* Réseaux sociaux.
* Contenus pour adultes.
* Autres catégories de sites web.

L'intérêt de cette méthode est d'automatiser la récupération et l'actualisation des listes.

> **Point important :** Il faut vérifier que la version d'Artica utilisée prend bien en charge ce format et cette URL dans son mécanisme de mise à jour.

### 2.2. Méthode 2 : Importation manuelle

Cette méthode consiste à télécharger les listes depuis le site de Toulouse, puis à les importer manuellement dans Artica.

#### Étape 1 : Télécharger les listes
Récupérer l'archive contenant les différentes catégories depuis le site de l'Université Toulouse Capitole.

#### Étape 2 : Extraire l'archive
Sous Debian, utiliser la commande suivante si l'archive est au format **ZIP** :
```bash
unzip fichier.zip
```

Si l'archive téléchargée est au format **.tar.gz**, utiliser plutôt :
```bash
tar -xzf fichier.tar.gz
```
Cette opération permet de récupérer les fichiers et les dossiers contenant les différentes catégories.

#### Étape 3 : Préparer les catégories
Les notes initiales indiquent qu'il faut déplacer ou convertir les fichiers vers un fichier **CSV**.

> **Attention :** Un simple changement d'extension ne transforme pas un fichier en CSV. Il faut vérifier le format attendu par Artica et adapter les données si nécessaire.

Un fichier **CSV** (*Comma-Separated Values*) est un fichier texte contenant des données organisées en colonnes, généralement séparées par des virgules ou des points-virgules.

#### Étape 4 : Importer la catégorie dans Artica
Dans l'interface d'administration :
1. Aller dans **Service filtrage**.
2. Ouvrir **Vos catégories**.
3. Cliquer sur **Nouvelle catégorie**.
4. Renseigner le nom de la catégorie.
5. Importer le fichier préparé.
6. Enregistrer la catégorie.

#### Étape 5 : Compiler la catégorie
Après l'importation, il faut compiler la nouvelle catégorie. La compilation permet de préparer les données importées afin qu'elles puissent être exploitées par le moteur de filtrage.

Il faut ensuite vérifier :
* Que la catégorie est correctement enregistrée.
* Que les domaines attendus sont présents.
* Que les données ont été correctement prises en compte.

---

## 3. Création des règles de filtrage web

Une fois les catégories disponibles, il faut créer des règles permettant de déterminer quels sites seront accessibles ou bloqués.

### 3.1. Créer une nouvelle règle

Dans l'interface Artica :
1. Accéder à la configuration des règles de filtrage.
2. Cliquer sur **Nouvelle règle**.
3. Renseigner les différents paramètres ci-dessous.

| Paramètre | Valeur / Explication |
| :--- | :--- |
| **Nom** | Nom permettant d'identifier la règle. |
| **Active** | `Oui` |
| **Tous les systèmes** | Activé si la règle doit s'appliquer à tous les systèmes concernés. |
| **Liste noire** | Bloque les sites appartenant à une liste. |
| **Liste blanche** | Autorise les sites appartenant à une liste. |

### 3.2. Différence entre Blacklist et Whitelist

#### Blacklist (liste noire)
Une Blacklist contient les sites qui doivent être interdits.

**Exemple :**
```text
facebook.com
site-interdit.fr
site-publicitaire.com
```
Si un utilisateur tente d'accéder à un site présent dans cette liste, le proxy doit lui refuser l'accès, selon les règles configurées.

#### Whitelist (liste blanche)
Une Whitelist contient les sites explicitement autorisés.

**Exemple :**
```text
site-entreprise.fr
site-formation.fr
site-autorise.com
```
Cette méthode permet de limiter la navigation à un ensemble de sites autorisés.

> **Attention :** Il faut vérifier la priorité entre les règles blanches et les règles noires. Une règle d'autorisation peut éventuellement prendre le dessus sur une règle de blocage selon la logique de traitement configurée dans Artica.

### 3.3. Construire les règles de filtrage web

Après avoir créé les règles, il faut lancer l'action :
```text
Construire les règles de filtrage web
```
Cette opération permet de générer ou d'actualiser les règles réellement utilisées par le proxy. Il ne suffit donc pas de créer une règle dans l'interface : il faut également s'assurer qu'elle a été prise en compte par le moteur de filtrage.

### 3.4. Vérifier les bases utilisées

Accéder à la rubrique :
```text
Bases utilisées
```
Cette rubrique permet de vérifier les bases et les catégories exploitées par le système de filtrage.

Il faut notamment contrôler les éléments suivants :
* Les catégories importées sont présentes.
* Les listes sont correctement chargées.
* Les règles utilisent les bonnes catégories.
* La compilation s'est correctement déroulée.

### 3.5. Tester les règles de filtrage

Pour vérifier que le filtrage fonctionne correctement :
1. Identifier un site présent dans la Blacklist.
2. Depuis un poste client utilisant le proxy, tenter d'accéder à ce site.
3. Vérifier que l'accès est refusé.
4. Tester également un site autorisé.
5. Vérifier que celui-ci reste accessible.

**Résultat attendu :**

| Type de site | Résultat attendu |
| :--- | :--- |
| Site interdit (Blacklist) | <span style="color:red">Accès bloqué</span> |
| Site autorisé (Whitelist) | Accès autorisé |

---

## 4. Configuration du protocole SSL / HTTPS

### 4.1. Pourquoi configurer le SSL ?

Le protocole **HTTPS** permet de sécuriser les communications entre un client et un serveur web grâce au chiffrement **TLS** (anciennement SSL). Cependant, ce chiffrement empêche un proxy classique de lire directement le contenu des communications.

Pour pouvoir analyser le contenu des connexions HTTPS, il est nécessaire de mettre en place une **interception SSL/TLS** (aussi appelée *SSL Bump* dans certains environnements Squid).

Cette opération permet au proxy de :
1. Déchiffrer temporairement les communications.
2. Les analyser.
3. Les rechiffrer vers leur destination.

> **Attention :** L'interception HTTPS nécessite une configuration spécifique et un certificat d'autorité de certification (CA) approuvé par les postes clients. Elle doit également respecter les obligations légales et les règles de confidentialité applicables.

### 4.2. Créer un certificat

Dans Artica, créer un certificat en renseignant les informations souhaitées.

Les informations généralement présentes dans un certificat sont :
* Nom du certificat.
* Organisation.
* Pays.
* Localité.
* Autorité de certification.
* Durée de validité.

Le certificat utilisé pour l'interception doit permettre au proxy de présenter des certificats reconnus par les postes clients. Il faut donc **installer et approuver le certificat de l'autorité de certification Artica** sur les machines clientes concernées.

> **Important :** Sans cette confiance, les navigateurs risquent d'afficher des avertissements de sécurité.

### 4.3. Créer une règle de déchiffrement SSL

Dans les paramètres de filtrage SSL :
1. Ajouter une nouvelle règle.
2. Activer l'option de déchiffrement SSL.
3. Renseigner le nom de la règle.
4. Créer un objet représentant les requêtes à analyser.
5. Définir les critères sur lesquels reposera l'analyse.
6. Associer le certificat précédemment créé.
7. Enregistrer la configuration.

#### Qu'est-ce qu'un objet représentant les requêtes à analyser ?
Il s'agit d'un ensemble de critères permettant de déterminer quelles connexions doivent être concernées par la règle.

Par exemple, l'analyse peut être basée sur :
* Les adresses des sites web.
* Les domaines demandés.
* Les catégories de sites.
* Les utilisateurs ou groupes d'utilisateurs.
* Les destinations concernées.

L'objectif est de définir précisément quelles connexions HTTPS doivent être déchiffrées et analysées. Il est généralement préférable de prévoir des exceptions pour les services sensibles ou incompatibles avec l'interception TLS.

### 4.4. Appliquer les règles

Une fois les règles SSL créées :
1. Vérifier leur activation.
2. Vérifier les objets associés.
3. Vérifier le certificat utilisé.
4. Appliquer ou reconstruire les règles.
5. Redémarrer ou recharger les services concernés si nécessaire.
6. Tester depuis un poste client.

---

## 5. Configuration des ports du proxy

Artica peut utiliser plusieurs ports selon le mode de fonctionnement du proxy. Il faut distinguer deux modes principaux :
* Le **proxy explicite**.
* Le **proxy transparent**.

### 5.1. Port standard : 3128

Le port `3128` est le port standard couramment utilisé par Squid. Il correspond généralement au fonctionnement en **proxy explicite**. Dans ce mode, le poste client doit être configuré pour envoyer ses requêtes au proxy.

#### Exemple de configuration côté client

| Paramètre | Valeur |
| :--- | :--- |
| **Adresse du proxy** | `IP_DU_SERVEUR` |
| **Port** | `3128` |

Le proxy reçoit alors les requêtes et les transmet vers Internet.

> **Important :** L'utilisation du port `3128` ne signifie pas automatiquement que les connexions HTTPS sont déchiffrées. Un proxy explicite peut gérer des connexions HTTPS avec la méthode `CONNECT` sans effectuer d'interception TLS.

### 5.2. Ports transparents

Le **proxy transparent** permet de récupérer les requêtes des clients sans que ceux-ci aient nécessairement besoin de configurer manuellement l'adresse du proxy dans leur navigateur. Le réseau doit toutefois être configuré pour rediriger le trafic vers les ports correspondants du proxy.

D'après les notes initiales, la configuration envisagée est la suivante :

| Port distant | Port du proxy | Adresse de sortie | Nom du port | HTTPS |
| :--- | :--- | :--- | :--- | :--- |
| `80` | `3129` | `*` | HTTP | Non |
| `443` | `3130` | `*` | HTTPS | Oui |

#### Explication des paramètres

| Paramètre | Description |
| :--- | :--- |
| **Port distant** | Port utilisé par le service auquel le client souhaite accéder. |
| **Port du proxy** | Port local sur lequel Artica reçoit le trafic redirigé. |
| **Adresse de sortie `*`** | Indique probablement que toutes les adresses de destination sont concernées, selon la signification de ce champ dans Artica. |
| **Nom du port** | Nom permettant d'identifier le service. |
| **HTTPS** | Indique si le port est associé au traitement du trafic HTTPS. |

### 5.3. Fonctionnement des deux ports

#### Port 3129 : HTTP
Le port distant `80` correspond au trafic HTTP non chiffré. Le trafic est redirigé vers le port `3129` du proxy pour être analysé.

**Fonctionnement :**
```text
Poste client
     |
     | Requête HTTP (port 80)
     |
     v
Redirection réseau
     |
     v
Proxy Artica (port 3129)
     |
     v
Analyse et filtrage
     |
     v
Internet
```

#### Port 3130 : HTTPS
Le port distant `443` correspond au trafic HTTPS chiffré. Le trafic est redirigé vers le port `3130` pour être traité par le mécanisme d'interception SSL/TLS lorsque celui-ci est activé. Ce traitement nécessite une configuration spécifique du proxy, notamment concernant les certificats et les règles de déchiffrement.

**Fonctionnement :**
```text
Poste client
     |
     | Requête HTTPS (port 443)
     |
     v
Redirection réseau
     |
     v
Proxy Artica (port 3130)
     |
     v
Interception SSL/TLS
     |
     v
Analyse et filtrage
     |
     v
Rechiffrement
     |
     v
Internet
```

> **Attention :** Les valeurs `3129` et `3130` proviennent des notes initiales. Il faut vérifier qu'elles correspondent bien aux ports configurés dans les services Artica et Squid. La simple création d'une entrée dans l'interface ne garantit pas que la redirection réseau fonctionne.

---

## 6. Points de vigilance et vérifications finales

Avant de considérer la configuration comme terminée, il est nécessaire de vérifier les différents composants du système.

### 6.1. Vérifications des listes noires
* [ ] Les listes de l'Université Toulouse Capitole ont été récupérées.
* [ ] Les catégories sont correctement importées.
* [ ] Les fichiers respectent le format attendu par Artica.
* [ ] La compilation des catégories a été effectuée.
* [ ] Les catégories apparaissent dans les bases utilisées.

### 6.2. Vérifications du filtrage web
* [ ] Les règles de filtrage sont créées.
* [ ] Les règles sont activées.
* [ ] Les listes noires et blanches sont correctement associées.
* [ ] Les règles de filtrage web ont été construites.
* [ ] Les tests de blocage et d'autorisation sont concluants.

### 6.3. Vérifications du filtrage HTTPS
* [ ] Le certificat de l'autorité de certification a été créé.
* [ ] Le certificat est installé sur les postes clients concernés.
* [ ] Les règles de déchiffrement SSL sont configurées.
* [ ] Les objets de filtrage sont correctement associés.
* [ ] Les exceptions nécessaires sont définies.
* [ ] Les connexions HTTPS sont correctement traitées.

### 6.4. Vérifications des ports
* [ ] Le port `3128` est correctement configuré pour le proxy explicite.
* [ ] Le port `3129` est configuré pour le traitement HTTP transparent.
* [ ] Le port `3130` est configuré pour le traitement HTTPS transparent.
* [ ] Les règles de redirection réseau sont opérationnelles.
* [ ] Les services Artica et Squid utilisent les ports attendus.

---

## Conclusion

Cette documentation présente les principales étapes de configuration d'Artica 4.5 sous Debian pour mettre en place un système de proxy et de filtrage web.

Les différentes opérations permettent de :
* Importer des listes de sites interdits.
* Créer des règles de filtrage web.
* Contrôler les sites accessibles aux utilisateurs.
