# Pol-eat-heck — Back-end (`4a-isi-projet-back`)

API REST développée avec **FastAPI** et **SQLModel** pour **Pol-eat-heck**, l'application web de gestion de menus hebdomadaires et de réservation de produits.

---

## Équipe & Dépôts liés

- **Collaborateurs :** `@Natkbz` (Back-end), `@Tolram89` (Base de données), `@dcr29` (Front-end)
- **Enseignant / Encadrant :** `@esirem-chassel`
- **Base de données (SQLite / SQLModel) :** [4a-isi-projet-db](https://github.com/Tolram89/4a-isi-projet-db)
- **Front-end (HTML / CSS / JS) :** [4a-isi-projet-front](https://github.com/dcr29/4a-isi-projet-front)

---

## Stack technique

- **Langage :** Python 3
- **Framework Web / API :** FastAPI
- **ORM & Validation :** SQLModel / Pydantic
- **Base de données :** SQLite
- **Authentification :** Jetons JWT (`Authorization: Bearer <token>`) et hachage sécurisé des mots de passe

---

## Fonctionnalités principales de l'API

- **Catalogue public (sans authentification) :** consultation des produits actifs, des menus disponibles sur la période, des catégories et des jours de fermeture.
- **Authentification & Comptes :** inscription (`POST /register`) avec génération d'un mot de passe aléatoire unique transmis une seule fois, connexion (`POST /login`), consultation du profil (`GET /users/me`) et modification du mot de passe (`PATCH /users/password`).
- **Réservations & Commandes :** création de commandes (`POST /orders`) pour une date de retrait (`pickup_date`) avec vérification atomique des stocks, des jours de fermeture et des dates de validité des menus, plus suivi de l'historique (`GET /orders`).
- **Administration :** gestion complète du catalogue (produits, catégories, menus avec suppression logique `is_deleted`), déclaration des jours de fermeture, blocage de comptes utilisateurs (`is_blocked`) et suivi/mise à jour des statuts de commandes (`pending`, `completed`, `cancelled`, `no_show`).
- **Création des administrateurs :** effectuée exclusivement via un script en ligne de commande (CLI) sur le serveur.

---

## Installation et lancement

Ce dépôt intègre la couche base de données (`db/`) et l'interface web (`frontend/`) sous forme de **sous-modules Git**. Le serveur FastAPI sert à la fois les routes de l'API REST et les fichiers statiques du front-end sur un port unique.

### 1. Clonage du dépôt (avec les sous-modules)

Clonez le projet avec l'option `--recurse-submodules` afin de récupérer automatiquement le code des dépôts `4a-isi-projet-db` et `4a-isi-projet-front` :

```bash
git clone --recurse-submodules https://github.com/Natkbz/4a-isi-projet-back.git
cd 4a-isi-projet-back
```

> **Déjà cloné sans l'option ?** Si les dossiers `db/` et `frontend/` sont vides, initialisez-les depuis la racine du projet :
> ```bash
> git submodule update --init --recursive
> ```

---

### 2. Environnement virtuel et dépendances

Créez un environnement virtuel Python à la racine du projet, activez-le, puis installez les dépendances :

**Sous Linux / macOS / Git Bash :**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r db/requirements.txt
```

**Sous Windows (PowerShell) :**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt -r db/requirements.txt
```

---

### 3. Initialisation de la base de données

Exécutez les scripts d'initialisation **depuis la racine du dépôt `4a-isi-projet-back`** afin que les imports internes et le chemin du fichier SQLite soient correctement résolus :

```bash
# Peuple la base avec les catégories, produits, menus et utilisateurs de démonstration
python db/seed.py

# (Optionnel) Crée un compte administrateur personnalisé en ligne de commande
python db/create_admin.py
```

---

### 4. Démarrage de l'application

Lancez le serveur de développement FastAPI (avec votre environnement `.venv` actif) :

```bash
fastapi dev
```

Une fois le serveur démarré, l'application est accessible localement aux adresses suivantes :
* **Application Web (Front-end) :** http://127.0.0.1:8000/
* **Documentation interactive de l'API (Swagger UI) :** http://127.0.0.1:8000/docs

---

### 5. Mettre à jour les sous-modules

Pour récupérer les derniers commits poussés sur les dépôts `db` et `frontend` :

```bash
git submodule update --remote
```