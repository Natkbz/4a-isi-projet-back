# Bilan d'avancement et Analyse — Pol-eat-heck

## 1. État d'avancement et reste à faire

Notre projet se décompose en trois briques (`4a-isi-projet-db`, `4a-isi-projet-back`, `4a-isi-projet-front`).

### 1.1. Ce qui est réalisé et fonctionnel

#### Base de données (`4a-isi-projet-db`)
* **Modélisation relationnelle complète :** 9 tables définies avec SQLModel (`User`, `Category`, `Product`, `Menu`, `MenuProduct`, `Order`, `OrderProduct`, `OrderMenu`, `ClosureDay`), intégrant les contraintes d'unicité, les clés étrangères et les énumérations de rôles (`standard`, `admin`) et de statuts de commande (`pending`, `completed`, `cancelled`, `no_show`).
* **Couche d'accès aux données (`crud.py`) :** implémentation des opérations CRUD et des règles métier transactionnelles (vérification des jours de fermeture, validité temporelle des menus à la date `pickup_date`, agrégation des quantités par produit, décrémentation atomique des stocks à la commande et réincrémentation lors d'une annulation `cancelled`).
* **Outils d'initialisation et d'administration CLI :**
  * `seed.py` pour peupler la base SQLite avec un jeu de données de démonstration.
  * `create_admin.py` pour créer de manière sécurisée un compte administrateur uniquement en ligne de commande (avec saisie masquée et confirmation du mot de passe).

#### Back-end et intégration système (`4a-isi-projet-back`)
* **Contrat d'interface documenté (`doc_routes_api.md`) :** spécification complète des conventions JSON, formats de dates, codes HTTP et schémas d'échange.
* **Sécurité et authentification :** hachage des mots de passe avec Argon2, génération aléatoire de mot de passe unique à l'inscription (`POST /register`), émission de jetons JWT (`POST /login`) et vérification systématique en base du statut `is_blocked` à chaque requête protégée.
* **Routes opérationnelles :**
  * Consultation publique du catalogue (`GET /products`, `GET /menus` avec calcul dynamique du `available_stock`, `GET /categories`, `GET /closures`).
  * Gestion du profil utilisateur (`GET /users/me`, `PATCH /users/password`)
  * Gestion des produits (`POST /products`).
  * Parcours complet des commandes côté étudiant (`POST /orders`, `GET /orders`) et côté administrateur (`GET /admin/orders`, `PATCH /orders/{id}/status` avec résolution des noms `product_name` et `menu_name`).
* **Intégration unifiée via sous-modules Git :** rattachement de `db` et `frontend` comme sous-modules dans le dépôt back-end et exposition des pages statiques par FastAPI (`StaticFiles` sur `/`).

#### Front-end (`4a-isi-projet-front`)
* **Architecture et charte graphique :** conception des 10 pages de l'application (`conception.md`) et feuille de style centralisée (`css/style.css`).
* **Parcours visiteur et utilisateur implémentés :** pages HTML et scripts JavaScript associés pour la consultation du catalogue (`index.html`), l'inscription et la connexion (`auth.html`), la gestion du panier local et la validation de commande (`cart.html`), le suivi des réservations (`orders.html`) et la gestion du profil/mot de passe (`account.html`).
* **Navigation conditionnelle (`nav.js`) :** affichage des liens selon l'état de connexion de l'utilisateur.

---

### 1.2. Ce qu'il reste à finaliser (dans le périmètre initial)

* **Back-end (routes d'administration restantes) :**
  * Implémenter les endpoints d'écriture administrateur pour les catégories (`POST /categories`, `PUT /categories/{id}`), les menus (`POST /menus`, `PUT /menus/{id}`), les produits (`PUT /products/{id}`) et les jours de fermeture (`POST /closures`, `DELETE /closures/{id}`), dont les fonctions CRUD et les schémas sont déjà spécifiés. De plus il reste à gérer l'administration des comptes (`GET /users`, `PATCH /users/{id}/block`).
  * Ajouter le filtre optionnel par `pickup_date` sur la route `GET /admin/orders`.
* **Front-end (interface d'administration et portabilité) :**
  * Développer les 5 pages d'administration prévues dans la conception (`admin-orders.html`, `admin-products.html`, `admin-menus.html`, `admin-closures.html`, `admin-users.html`) ainsi que l'affichage conditionnel de leurs liens dans la barre `<nav>` pour le profil `admin`.
  * Affichage des jours de fermetures.
* **Tests de bout en bout :**
  * Exécuter une campagne de tests complète sur les cas limites (blocage d'un utilisateur en cours de session, commandes concurrentes sur un dernier produit en stock).

---

## 2. Extension : analyse

À partir de l'architecture actuelle de **Pol-eat-heck** (client HTML/JS pur, API FastAPI, base SQLite locale), nous avons identifiés des pistes d'évolution selon les trois axes demandés.

### 2.1. Sécurité

* **Migration du jeton JWT vers des cookies `HttpOnly` :**
  * *Constat actuel :* le jeton JWT est manipulé côté JavaScript et conservé dans le stockage navigateur (`localStorage`), ce qui l'expose au vol.
  * *Évolution :* transmettre le jeton via un cookie sécurisé avec les attributs `HttpOnly`, `Secure` (en HTTPS) et `SameSite=Strict`, accompagné d'un mécanisme de *Refresh Token* à courte durée de vie pour limiter l'impact d'une compromission.
* **Protection contre le bruteforce et l'énumération :**
  * *Constat actuel :* les routes publiques `/login` et `/register` n'ont pas de limitation de fréquence d'appel, ce qui permettrait à un script automatisé de tester des mots de passe ou de saturer la base de comptes fictifs.
  * *Évolution :* intégrer un *rate-limiting* par adresse IP via un bibliothèque comme `slowapi`, imposer une politique de complexité minimale lors du changement de mot de passe (`PATCH /users/password`) et ajouter un CAPTCHA sur `/register`.
* **Durcissement des échanges et des secrets :**
  * *Constat actuel :* l'application fonctionne en HTTP clair en développement et autorise plusieurs origines via CORS.
  * *Évolution :* placer un *reverse proxy* (Nginx ou Caddy) terminant le chiffrement TLS (**HTTPS**), externaliser la clé secrète de signature JWT et la durée d'expiration dans des variables d'environnement (`.env`) non versionnées, et désactiver `CORSMiddleware` en production puisque le front et l'API partagent la même origine.

---

### 2.2. Extensibilité

* **Séparation stricte entre couche métier (`services`) et couche d'accès aux données (`crud`) :**
  * *Constat actuel :* une partie des règles métier (validation de commande, recalcul des stocks) est directement portée par `db/crud.py`, tandis que d'autres transformations sont dans `app/services/`.
  * *Évolution :* isoler toute la logique métier dans une couche `app/services/` indépendante du moteur de stockage et définir des interfaces d'accès aux données. Cela permettrait de migrer de SQLite vers **PostgreSQL** sans modifier ni les routeurs FastAPI ni les règles de gestion.
* **Intégration modulaire de nouvelles fonctionnalités :**
  * *Paiement en ligne :* ajouter un statut `awaiting_payment` dans l'énumération `OrderStatus` et créer un routeur dédié `/payments/webhook` pour raccorder un prestataire externe (Stripe, PayPal ou monétique universitaire) sans toucher au tunnel de réservation existant.
  * *Notifications asynchrones :* exploiter les `BackgroundTasks` de FastAPI pour envoyer un e-mail ou une notification push lors de la confirmation d'une commande ou d'une fermeture exceptionnelle, sans ralentir le temps de réponse de l'API.
  * *Versionnage de l'API :* préfixer les routes par `/api/v1/` afin de pouvoir faire évoluer les contrats JSON (par exemple pour une future application mobile native) tout en maintenant la rétrocompatibilité avec le front-end web actuel.

---

### 2.3. Résilience

* **Gestion de la concurrence d'accès sur SQLite :**
  * *Constat actuel :* SQLite verrouille l'intégralité du fichier lors d'une écriture, ce qui peut générer des erreurs `database is locked` lors de pics d'affluence.
  * *Évolution :* activer le mode **WAL** (*Write-Ahead Logging* via `PRAGMA journal_mode=WAL;`) et configurer un délai d'attente (`busy_timeout`) au démarrage de SQLite pour autoriser les lectures concurrentes pendant les écritures.
* **Supervision et redémarrage automatique du service :**
  * *Constat actuel :* le serveur est lancé manuellement en mode développement (`fastapi dev`).
  * *Évolution :* déployer l'application en production avec `Gunicorn` et `Uvicorn` (plusieurs processus en parallèle), pilotés par `systemd` pour garantir un démarrage automatique au boot et une relance immédiate en cas d'incident, accompagnés d'une route /health vérifiant que la base SQLite répond bien.
* **Sauvegarde et reprise après sinistre :**
  * *Constat actuel :* toutes les données reposent sur un fichier unique `poleatheck.sqlite` sur le disque local.
  * *Évolution :* planifier une tâche `cron` quotidienne utilisant la commande native `sqlite3 poleatheck.sqlite ".backup ..."` (qui garantit une copie cohérente à chaud sans corrompre les transactions en cours) et externaliser ces sauvegardes chiffrées sur un stockage distant.