# node_champions – CRUD des champions de League of Legends

Application **full-stack** simple pour gérer une liste de champions de *League of Legends* (nom + rôle) :
- un **back-end** Node.js / Express qui expose une API REST et enregistre les données dans MySQL avec l'ORM **Prisma** ;
- un **front-end** en HTML + JavaScript qui consomme cette API avec `fetch`.

## Fonctionnalités

### API (`back/`, port 3000)

| Méthode | Route | Description |
|---|---|---|
| `GET` | `/champions` | Liste de tous les champions |
| `GET` | `/champions/:id` | Détail d'un champion |
| `POST` | `/champions` | Création d'un champion (`{ "name": "...", "type": "..." }`) |
| `PUT` | `/champions/:id` | Modification d'un champion |
| `DELETE` | `/champions/:id` | Suppression d'un champion |

Organisation : `index.js` (serveur Express, CORS, body-parser) → `router.js` → `routes/ChampionRoutes.js` → `controllers/ChampionControllers.js` (requêtes Prisma).

Le modèle `Champion` (`prisma/schema.prisma`) contient : `id`, `name`, `type`, `createdAt`, `updatedAt`.

### Interface (`front/`)

- `index.html` : liste des champions et formulaire d'ajout ;
- `champion.html?id=...` : fiche d'un champion, avec suppression ;
- `rename.html?id=...` : formulaire de modification.

## Technologies

- Node.js, Express 4
- Prisma 5 + MySQL
- HTML / JavaScript natif

## Installation

Il faut [Node.js](https://nodejs.org/) et un serveur **MySQL** (MAMP, WAMP, XAMPP ou MySQL installé localement).

```bash
git clone https://github.com/herm09/node_champions.git
cd node_champions/back
npm install
```

1. Créer une base de données vide `node_champions` dans MySQL.
2. Créer le fichier `.env` à partir de l'exemple :
   ```bash
   cp .env.example .env
   ```
   puis remplacer la valeur de `DATABASE_URL` par une URL MySQL, par exemple :
   ```
   DATABASE_URL="mysql://root:@localhost:3306/node_champions"
   ```
3. Créer la table avec les migrations Prisma :
   ```bash
   npx prisma migrate dev
   ```
4. *(Optionnel)* Remplir la base avec les champions de `champions.json` :
   ```bash
   npm run seed
   ```
   Le script `seed.js` se connecte avec `root` sans mot de passe à la base `node_champions` et insère dans la table `champion` : adapter ces valeurs si votre configuration est différente. Sous Linux, MySQL distingue les majuscules dans les noms de table : la migration crée `Champion`, il faut donc écrire `Champion` dans la requête de `seed.js`.

## Lancement

Dans `back/` :

```bash
npm run dev     # avec rechargement automatique
# ou
npm start
```

L'API tourne sur http://localhost:3000/champions.

Ouvrir ensuite `front/index.html` dans un navigateur (ou avec l'extension *Live Server* de VS Code).
