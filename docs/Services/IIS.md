# Installation et configuration d'IIS (HTTP & HTTPS) en GUI - Windows Server


## 1. Installation du rôle IIS
1. Ouvrir **Gestionnaire de serveur** > **Gérer** > **Ajouter des rôles et des fonctionnalités**.
2. Cliquer sur **Suivant** jusqu'à **Rôles de serveurs**.
3. Cocher **Serveur Web (IIS)** et valider l'ajout des outils d'administration.


4. Garder les options par défaut dans **Services de rôle** (dont *Console de gestion IIS*), puis cliquer sur **Installer** et **Fermer**.


## 2. Création du site de test
1. Dans l'Explorateur de fichiers, créer le dossier `C:\inetpub\sportludique-win`.
2. Créer un fichier `index.html` dans ce dossier avec le contenu suivant :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Test IIS - SportLudique</title>
</head>
<body>
  <h1>IIS fonctionne en HTTPS</h1>
  <p>Serveur web Windows Server - orleans.sportludique.fr</p>
</body>
</html>
```

## 3. Configuration du site et passage en HTTPS dans le Gestionnaire IIS

### A. Création du site et liaison HTTP (port 80)
1. Ouvrir **Gestionnaire de serveur** > **Outils** > **Gestionnaire des services Internet (IIS)**.
2. Dans **Sites**, sélectionner **Default Web Site** et cliquer sur **Arrêter** dans le volet de droite.
3. Clic droit sur **Sites** > **Ajouter un site Web...** :
   - **Nom du site :** `SportLudique-IIS`
   - **Chemin d'accès physique :** `C:\inetpub\sportludique-win`
   - **Type :** `http`
   - **Port :** `80`
   - **Nom d'hôte :** `win.orleans.sportludique.fr`
4. Cliquer sur **OK**.


### B. Ajout ou import du certificat SSL/TLS
- **Option 1 — Certificat auto-signé (test interne rapide) :**
  1. Dans le volet **Connexions** à gauche, cliquer sur le **nom du serveur**.
  2. Double-cliquer sur **Certificats de serveur** au centre.
  3. Dans le volet **Actions** à droite, cliquer sur **Créer un certificat auto-signé...**, donner un nom (ex. `win.orleans.sportludique.fr`), laisser le magasin **Personnel** et cliquer sur **OK**.
- **Option 2 — Certificat existant / PKI / Wildcard (`.pfx`) :**
  1. Ouvrir **Outils** > **Gestion des certificats d'ordinateur**.
  2. Aller dans **Personnel > Certificats**, clic droit > **Toutes les tâches > Importer...**, sélectionner le fichier `.pfx`, saisir le mot de passe et valider.
  3. Vérifier que le certificat apparaît dans **Certificats de serveur** sous IIS.


### C. Ajout de la liaison HTTPS (port 443)
1. Dans le volet **Connexions**, sélectionner le site `SportLudique-IIS`.
2. Dans le volet **Actions** à droite, cliquer sur **Liaisons...**.
3. Cliquer sur **Ajouter...** et renseigner :
   - **Type :** `https`
   - **Adresse IP :** `Toutes non attribuées` (ou l'adresse IP fixe du serveur)
   - **Port :** `443`
   - **Nom d'hôte :** `win.orleans.sportludique.fr`
   - **Certificat SSL :** sélectionner le certificat créé ou importé précédemment.
4. Cliquer sur **OK**, puis **Fermer**.


### D. Redirection automatique HTTP vers HTTPS (optionnel)
1. Si le module **Réécriture d'URL** (*URL Rewrite*) est installé sur IIS, sélectionner le site `SportLudique-IIS` et double-cliquer sur **Réécriture d'URL**.
2. Cliquer sur **Ajouter une règle...** > **Règle vide** > **OK**.
3. Paramétrer la règle :
   - **Nom :** `HTTP vers HTTPS`
   - **Correspondance d'URL :** *Correspond au modèle* / *Caractères génériques* / Modèle : `*`
   - **Conditions** > **Ajouter...** : Entrée `{HTTPS}` | *Ne correspond pas au modèle* | Modèle : `^OFF$`
   - **Action :** Type *Rediriger* | URL de redirection : `https://{HTTP_HOST}/{R:1}` | Type de redirection : *Permanent (301)*
4. Cliquer sur **Appliquer** dans le volet **Actions** à droite.


## 4. Vérification et pare-feu Windows
1. Ouvrir **Gestionnaire de serveur** > **Outils** > **Pare-feu Windows Defender avec fonctions avancées de sécurité** > **Règles de trafic entrant**.
2. Vérifier que les règles entrantes suivantes sont activées :
   - **Services World Wide Web (Trafic HTTP entrant)** (TCP `80`)
   - **Services World Wide Web (Trafic HTTPS entrant)** (TCP `443`)


3. Ouvrir un navigateur web et accéder à `https://win.orleans.sportludique.fr` (ainsi que `http://win.orleans.sportludique.fr` pour vérifier la redirection si configurée).
4. Vérifier l'affichage de la page `IIS fonctionne en HTTPS` et la validité du certificat dans la barre d'adresse.
