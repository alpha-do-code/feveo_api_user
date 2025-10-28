## Description
API REST CRUD pour gérer des tâches (TODO list) — stockage en mémoire (tableau). Cette API permet de créer, lire, mettre à jour et supprimer des tâches, avec authentification utilisateur.

## Phases importantes du fichier server.js

### 1. Importations
Le fichier commence par importer les modules nécessaires :
- `express` : Framework web pour Node.js.
- `bcryptjs` : Pour le hachage des mots de passe.
- `jsonwebtoken` : Pour la génération et vérification des tokens JWT.
- `uuid` : Pour générer des identifiants uniques.

```javascript
const express = require('express');
const bcrypt = require("bcryptjs");
const jwt = require("jsonwebtoken");
const { v4: uuidv4 } = require('uuid');
```

### 2. Configuration de l'application
Création de l'application Express et configuration pour analyser les requêtes JSON :
```javascript
const app = express();
app.use(express.json());
```

### 3. Stockage des données
Utilisation de tableaux en mémoire pour stocker les tâches et les utilisateurs :
```javascript
let tasks = [];
const users = [];
```

### 4. Fonctions auxiliaires
- `isValidDateYYYYMMDD(dateString)` : Valide le format de date AAAA-MM-JJ.
- `validateTaskPayload(payload, forUpdate)` : Valide les données d'une tâche pour la création ou la mise à jour.

### 5. Endpoints CRUD pour les tâches
- **GET /api/tasks** : Récupère toutes les tâches avec filtres optionnels (completed, priority, dueDate).
- **GET /api/tasks/:id** : Récupère une tâche spécifique par ID.
- **POST /api/tasks** : Crée une nouvelle tâche (authentification requise).
- **PUT /api/tasks/:id** : Met à jour une tâche existante (authentification requise).
- **DELETE /api/tasks/:id** : Supprime une tâche (authentification requise).

Tous les endpoints de tâches utilisent le middleware `authMiddleware` pour vérifier l'authentification.

### 6. Endpoints d'authentification
- **POST /api/auth/register** : Inscrit un nouvel utilisateur (hachage du mot de passe avec bcrypt).
- **POST /api/auth/login** : Connecte un utilisateur et retourne un token JWT.
- **GET /api/auth/me** : Récupère les informations de l'utilisateur connecté (protégé par middleware).

### 7. Middleware d'authentification
`authMiddleware` : Vérifie le token JWT dans l'en-tête Authorization. Si valide, attache l'utilisateur à la requête.

### 8. Gestion des erreurs
- Gestion des erreurs 404 pour les routes non trouvées.
- Gestion des erreurs 500 pour les erreurs internes du serveur.

### 9. Démarrage du serveur
Le serveur écoute sur le port défini par `process.env.PORT` ou 3000 par défaut.

## Structure d'une tâche
```json
{
  "id": "uuid",
  "title": "Faire les courses",
  "description": "Acheter du pain et du lait",
  "completed": false,
  "priority": "high",
  "dueDate": "2025-10-25",
  "createdAt": "2025-10-21T10:00:00Z",
  "userId": "uuid"
}
```

## Structure d'un utilisateur
```json
{
  "id": "uuid",
  "username": "alpha",
  "email": "alpha@mail.com",
  "password": "haché_avec_bcrypt"
}
```

## Endpoints

### Tâches (protégés par authentification)

#### GET /api/tasks
Récupérer toutes les tâches. Supporte des filtres optionnels via query parameters :
- `completed`: true ou false
- `priority`: low, medium, high
- `dueDate`: YYYY-MM-DD

Exemple : `GET /api/tasks?completed=false&priority=high`

#### GET /api/tasks/:id
Récupérer une tâche par ID.

#### POST /api/tasks
Créer une nouvelle tâche. Le body doit contenir au minimum `title` (string non vide).

Exemple de body :
```json
{
  "title": "Faire les courses",
  "description": "Acheter du pain et du lait",
  "completed": false,
  "priority": "high",
  "dueDate": "2025-10-25"
}
```

#### PUT /api/tasks/:id
Mettre à jour une tâche (remplacement partiel autorisé). Seuls les champs fournis sont mis à jour.

#### DELETE /api/tasks/:id
Supprimer une tâche.

### Authentification

#### POST /api/auth/register
Inscrire un nouvel utilisateur.

Body :
```json
{
  "username": "alpha",
  "email": "alpha@mail.com",
  "password": "motdepasse"
}
```

#### POST /api/auth/login
Connecter un utilisateur.

Body :
```json
{
  "email": "alpha@mail.com",
  "password": "motdepasse"
}
```

Retourne un token JWT.

#### GET /api/auth/me
Récupérer les informations de l'utilisateur connecté (nécessite un token valide).

## Validation et erreurs
- **400 Bad Request** : Données invalides (ex: title vide, priority invalide, dueDate mal formatée).
- **401 Unauthorized** : Accès refusé, token manquant.
- **403 Forbidden** : Token invalide.
- **404 Not Found** : Tâche ou route non trouvée.
- **500 Internal Server Error** : Erreur serveur.

## Setup
1. Copier les fichiers `package.json` et `server.js`.
2. Installer dépendances :
   ```bash
   npm install
   ```
3. Lancer le serveur :
   ```bash
   npm start
   ```
   ou en mode développement :
   ```bash
   npm run dev
   ```

Le serveur démarre sur http://localhost:3000.

## Tests avec Postman
Importez les fichiers `taches_postman.postman_collection.json` et `User_postman.postman_collection.json` dans Postman pour tester facilement tous les endpoints de l'API.
