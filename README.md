# Lab 7 — Authentification et autorisation avec JWT

API Node.js et Express qui illustre l'inscription, le hachage de mots de passe, la connexion, la validation d'un JWT et le contrôle d'accès par rôle.

## Prérequis

- Node.js 20 ou plus récent
- MySQL 8 ou MariaDB en local

## Installation

Dans le dossier du projet :

```powershell
npm install
Copy-Item .env.example .env
```

Ouvre `.env` et adapte les variables `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD` et `MYSQL_DATABASE`. Le serveur crée automatiquement la base et la table au démarrage, à condition que l'utilisateur MySQL puisse créer une base. Remplace aussi `JWT_SECRET` par une chaîne aléatoire d'au moins 32 caractères. Ne partage pas et ne committe jamais ce secret.

Générer un secret sous PowerShell :

```powershell
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Démarrer l'API :

```powershell
npm run dev
```

Vérifier que le serveur répond : `GET http://localhost:3000/api/health`.

## Routes

| Méthode | Route | Accès | Description |
| --- | --- | --- | --- |
| `GET` | `/api/health` | Public | Vérifier le serveur |
| `POST` | `/api/auth/register` | Public | Créer un compte et recevoir un JWT |
| `POST` | `/api/auth/login` | Public | Se connecter et recevoir un JWT |
| `GET` | `/api/users/me` | JWT requis | Lire le profil courant |
| `GET` | `/api/users/admin` | Rôle `admin` requis | Démontrer l'autorisation par rôle |

### Créer un compte

`POST /api/auth/register` avec le corps JSON :

```json
{
  "name": "Sam Exemple",
  "email": "sam@example.com",
  "password": "un-mot-de-passe-solide"
}
```

L'API retourne un jeton. Transmets-le aux routes protégées dans l'en-tête :

```text
Authorization: Bearer <jeton>
```

### Autorisation administrateur

Chaque nouveau compte a le rôle `user`. L'inscription publique n'accepte pas de rôle fourni par le client. Pour l'exercice, attribue manuellement le rôle `admin` à un compte dans MySQL, par exemple avec `UPDATE users SET role = 'admin' WHERE email = 'sam@example.com';`, puis appelle `GET /api/users/admin`. Sans rôle suffisant, l'API répond `403 Forbidden`.

## Structure

```text
src/
  config/       Configuration de l'environnement et de MySQL
  controllers/  Inscription et connexion
  middleware/   Authentification JWT, contrôle des rôles et erreurs
  models/       Modèle utilisateur et hachage Bcrypt
  routes/       Routes d'authentification et utilisateur
  utils/        Création d'erreurs HTTP
  app.js        Configuration Express
  server.js     Point d'entrée
```
