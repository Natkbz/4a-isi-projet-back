# Conception globale - Pol-eat-heck
 
Cette conception montre comment les trois parties de l'application communiquent entre elles :
 
- **Front-end** ([4a-isi-projet-front](https://github.com/dcr29/4a-isi-projet-front)) : pages HTML / CSS / JavaScript exécutées dans le navigateur de l'utilisateur.
- **Back-end** ([4a-isi-projet-back](https://github.com/Natkbz/4a-isi-projet-back)) : serveur FastAPI qui expose l'API REST et sert les fichiers du front.
- **Base de données** ([4a-isi-projet-db](https://github.com/Tolram89/4a-isi-projet-db)) : modèles SQLModel, fonctions d'accès (`crud.py`) et fichier SQLite.
Le front et la base de données sont intégrés au dépôt du back sous forme de **sous-modules Git**. Un seul serveur FastAPI, sur un seul port, sert donc à la fois les pages du front et les routes de l'API.
 
## 1. Architecture et flux entre les parties

```mermaid
flowchart LR
    subgraph NAV["Navigateur de l'utilisateur"]
        pages["Pages HTML / CSS / JS<br/>(dépôt front)"]
        storage[("localStorage<br/>token + panier")]
        pages <--> storage
    end
 
    subgraph SRV["Serveur FastAPI"]
        static["Fichiers statiques"]
        routes["Routes de l'API<br/>/products, /login, /orders..."]
        security["Sécurité<br/>mots de passe + JWT"]
        routes --> security
    end
 
    subgraph BDD["Base de données"]
        crud["crud.py<br/>fonctions d'accès"]
        sqlite[("poleatheck.sqlite")]
        crud --> sqlite
    end
 
    static -- "1. envoie HTML, CSS, JS" --> pages
    pages -- "2. requêtes fetch en JSON<br/>(+ token Bearer si connecté)" --> routes
    routes -- "3. lecture / écriture" --> crud
    routes -- "4. réponse JSON + code HTTP" --> pages
```

1. Le navigateur demande une page : FastAPI lui envoie les fichiers du front, tels quels.
2. Le JavaScript du front, exécuté dans le navigateur, appelle les routes de l'API avec `fetch`. Pour les routes protégées, il joint le token JWT rangé dans le `localStorage`.
3. Les routes du back vérifient les droits et les règles métier, puis lisent ou écrivent dans la base via les fonctions de `crud.py`.
4. Le back renvoie une réponse JSON et un code HTTP (`200`, `201`, `400`, `401`...), que le front utilise pour mettre à jour la page.

## 2. Diagramme de flux de données (DFD)

```mermaid
flowchart LR
    U["Utilisateur"]
 
    F1("Consulter le catalogue")
    F2("S'inscrire / Se connecter")
    F3("Gérer le panier")
    F4("Commander")
    F5("Consulter ses commandes")
    F6("Gérer son compte")
 
    D1["D1 | Utilisateurs"]
    D2["D2 | Catalogue"]
    D3["D3 | Jours de fermeture"]
    D4["D4 | Commandes"]
    D5["D5 | Navigateur : token + panier"]
 
    U -- "demande du catalogue" --> F1
    D2 -- "catégories, produits, menus" --> F1
    F1 -- "catalogue affiché" --> U
 
    U -- "pseudo, mot de passe" --> F2
    F2 -- "vérification / création du compte" --> D1
    F2 -- "token" --> D5
    F2 -- "mot de passe généré" --> U
 
    F2 -- "utilisateur connecté" --> F3
    F2 -- "utilisateur connecté" --> F5
    F2 -- "utilisateur connecté" --> F6
 
    F1 -- "articles choisis" --> F3
    D2 -- "noms et prix" --> F3
    F3 -- "panier" --> D5
    F3 -- "date de retrait, validation" --> F4
 
    D5 -- "panier + token" --> F4
    D3 -- "vérification fermeture" --> F4
    F4 -- "mise à jour des stocks" --> D2
    F4 -- "enregistrement de la commande" --> D4
    F4 -- "commande validée / refusée" --> U
 
    D4 -- "commandes de l'utilisateur" --> F5
    F5 -- "historique des commandes" --> U
 
    F6 -- "lecture / changement du mot de passe" --> D1
    F6 -- "infos du compte" --> U
 
    classDef entite fill:#FFF0F0,stroke:#C0392B,stroke-width:2px,color:#000
    classDef fonction fill:#EEF4FF,stroke:#1F4E9E,stroke-width:2px,color:#000
    classDef bd fill:#EEFAF2,stroke:#1E7B4F,stroke-width:2px,color:#000
    class U entite
    class F1,F2,F3,F4,F5,F6 fonction
    class D1,D2,D3,D4,D5 bd
```

**Légende**
 
| Élément | Représentation | Dans le projet |
| :--- | :--- | :--- |
| Entité externe | Rectangle rouge | L'utilisateur de l'application |
| Fonction | Rectangle arrondi bleu | Une action de l'application, réalisée par le front et le back ensemble |
| Stockage de données | Rectangle vert numéroté (`Dx \| nom`) | Les tables de la base SQLite (D1 à D4) et le `localStorage` du navigateur (D5) |
| Flux | Flèche avec un libellé | La donnée qui circule |

**Lecture du diagramme**
 
- Sans être connecté, l'utilisateur peut seulement **consulter le catalogue** et **s'inscrire / se connecter**.
- Les autres fonctions (panier, commande, historique, compte) ne sont accessibles qu'**après la connexion**, d'où le flux « utilisateur connecté » qui part de *S'inscrire / Se connecter*.
- La connexion range le **token** dans le navigateur (D5). Il est ensuite envoyé au back avec chaque requête protégée, comme lors de la commande.

**Correspondance des stockages**
 
- **D1 \| Utilisateurs** : table `user`
- **D2 \| Catalogue** : tables `category`, `product`, `menu`, `menuproduct`
- **D3 \| Jours de fermeture** : table `closureday`
- **D4 \| Commandes** : tables `order`, `orderproduct`, `ordermenu`
- **D5 \| Navigateur** : `localStorage` du navigateur de l'utilisateur (token JWT et panier en cours)