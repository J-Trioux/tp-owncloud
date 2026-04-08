# TP OwnCloud - Déploiement d'un Cloud Privé avec Docker

## 📌 Contexte

Dans le cadre du BTS SIO (option SISR), ce TP consiste à mettre en place une solution de **stockage cloud privé** basée sur **OwnCloud**.

Contrairement aux solutions publiques comme Dropbox ou Google Drive, OwnCloud permet de **garder le contrôle total des données** en hébergeant le service sur une infrastructure interne.

---

## 🎯 Objectifs

* Déployer un serveur **OwnCloud** avec Docker
* Mettre en place une architecture avec **MariaDB** et **Redis**
* Configurer un **client OwnCloud sous Windows**
* Vérifier la **synchronisation des fichiers**
* Présenter les **fonctionnalités principales d’OwnCloud**

---

## 🖥️ Environnement technique

| Élément          | Description             |
| ---------------- | ----------------------- |
| OS serveur       | Debian / Ubuntu         |
| Conteneurisation | Docker + Docker Compose |
| Application      | OwnCloud                |
| Base de données  | MariaDB                 |
| Cache            | Redis                   |
| Client           | Windows                 |

---

## 📁 Structure du projet

```text
tp-owncloud/
├── docker-compose.yml
├── .env
├── README.md
└── docs/
    ├── installation.md
    ├── client-windows.md
    ├── tests-sync.md
    └── fonctionnalites.md
```

---

## ⚙️ Installation du serveur OwnCloud

### 1. Installation de Docker

```bash
apt update && apt upgrade -y
apt install docker.io docker-compose -y
systemctl enable docker
systemctl start docker
```

---

### 2. Création du projet

```bash
mkdir -p ~/tp-owncloud
cd ~/tp-owncloud
```

---

### 3. Configuration des variables (`.env`)

```env
OWNCLOUD_VERSION=10.16.1
OWNCLOUD_DOMAIN=192.168.1.50:8080
OWNCLOUD_TRUSTED_DOMAINS=192.168.1.50
ADMIN_USERNAME=admin
ADMIN_PASSWORD=Admin123!
HTTP_PORT=8080
```

---

### 4. Déploiement avec Docker Compose

```bash
docker-compose up -d
```

---

### 5. Vérification

```bash
docker-compose ps
docker logs owncloud_server
```

---

### 6. Accès à l’interface web

Depuis un navigateur :

```text
http://192.168.1.50:8080
```

Identifiants :

* **Utilisateur** : admin
* **Mot de passe** : Admin123!

---

## 💻 Configuration du client OwnCloud (Windows)

1. Installer le client OwnCloud
2. Entrer l’URL du serveur :

```text
http://192.168.1.50:8080
```

3. Se connecter avec le compte admin
4. Choisir un dossier local de synchronisation

Exemple :

```text
C:\Users\Utilisateur\OwnCloud
```

---

## 🔄 Tests de synchronisation

### ✔ Test 1 : Windows → serveur

* Création d’un fichier local
* Vérification sur l’interface web

### ✔ Test 2 : serveur → Windows

* Upload via navigateur
* Vérification dans le dossier local

### ✔ Test 3 : modification

* Modification d’un fichier
* Synchronisation automatique

### ✔ Test 4 : suppression

* Suppression côté client ou serveur
* Synchronisation bidirectionnelle

---

## 🚀 Fonctionnalités d’OwnCloud

OwnCloud offre de nombreuses fonctionnalités :

* 📁 Stockage et partage de fichiers
* 🔄 Synchronisation multi-appareils
* 🌐 Accès web
* 🖥️ Client de synchronisation
* 🔗 Accès via WebDAV
* 👥 Gestion des utilisateurs
* 🔐 Gestion des permissions
* 📅 Calendrier
* 📇 Contacts
* 🏢 Intégration LDAP / Active Directory
* 🔒 Hébergement local sécurisé

---

## 🧠 Analyse

L’utilisation d’OwnCloud permet de :

* garder le contrôle des données,
* appliquer une politique de sécurité interne,
* éviter la dépendance à des services cloud publics,
* centraliser les fichiers dans un environnement maîtrisé.

---

## ⚠️ Problèmes rencontrés

* Absence du plugin `docker compose` → utilisation de `docker-compose`
* Erreur sur l’image Docker (`latest` inexistant)
* Résolution en utilisant une version explicite (`10.16.1`)

---

## ✅ Résultat final

* Serveur OwnCloud fonctionnel
* Accès via navigateur opérationnel
* Client Windows configuré
* Synchronisation bidirectionnelle validée
* Architecture Docker stable

---

## 📌 Commandes utiles

```bash
docker-compose up -d
docker-compose ps
docker logs owncloud_server
docker-compose restart
docker-compose down
```

---

## 📚 Conclusion

Ce TP a permis de déployer une solution de cloud privé avec OwnCloud en utilisant Docker.

La mise en place d’un client Windows a permis de valider la synchronisation des fichiers entre le serveur et le poste utilisateur.

OwnCloud constitue une alternative pertinente aux solutions cloud publiques, notamment dans un contexte professionnel nécessitant un contrôle total des données.

---
