# IoT Monitoring API

API REST backend dédiée à la gestion et au monitoring d'objets connectés dans un environnement de maison intelligente.

Le projet permet à des capteurs IoT de s'enregistrer auprès d'une plateforme, d'être approuvés par un administrateur puis de transmettre des données de télémétrie. L'administrateur peut gérer les équipements, consulter leur état ainsi que leurs mesures et obtenir des statistiques agrégées.

## Objectifs du projet

Ce projet a été réalisé dans le cadre du module **Node.js & MongoDB à l'ESGI**.

L'objectif était de concevoir une API backend structurée et persistante mettant en pratique plusieurs problématiques rencontrées dans le développement d'API :

- conception d'une API REST ;
- architecture en couches ;
- persistance avec MongoDB ;
- authentification par clés API ;
- validation des données entrantes ;
- gestion des droits selon l'état d'un équipement ;
- pagination et filtrage ;
- agrégations MongoDB ;
- conteneurisation de la base de données avec Docker.

Le projet repose sur un scaffold pédagogique fourni au démarrage du module contenant notamment la configuration Express/TypeScript, l'endpoint de health check, Docker Compose et différents scripts de simulation.

J'ai ensuite développé la logique métier et les fonctionnalités liées aux devices, à la télémétrie et à l'administration.

---

## Fonctionnalités développées

### Gestion des devices IoT

Un device peut s'enregistrer auprès de l'API avec :

- un UUID ;
- un nom ;
- un type de capteur.

Lors de son enregistrement, l'API :

1. valide les informations reçues ;
2. génère une clé d'accès unique `deviceAccessKey` ;
3. enregistre le device dans MongoDB ;
4. lui attribue le statut `pending`.

Trois statuts sont gérés :

- `pending` : en attente d'approbation ;
- `active` : autorisé à transmettre des données ;
- `revoked` : accès révoqué.

Un device peut également consulter son propre statut via son `deviceAccessKey`.

---

## Authentification

L'API distingue deux acteurs.

### Device

Authentification via le header :

```http
x-device-key: <deviceAccessKey>
```

La clé est générée automatiquement lors de l'enregistrement du device.

Un middleware dédié vérifie :

- la présence de la clé ;
- son existence en base de données ;
- le statut du device.

### Administrateur

Les endpoints d'administration sont protégés par :

```http
x-api-key: <ADMIN_API_KEY>
```

La clé administrateur est définie dans les variables d'environnement et n'est pas stockée dans le dépôt Git.

---

## Gestion de la télémétrie

Deux types de capteurs sont supportés.

### Capteur climatique — `climate`

Il transmet :

```json
{
  "timestamp": "2026-01-10T10:00:00Z",
  "temperature": 22.5,
  "humidity": 45,
  "battery": 98
}
```

### Capteur de présence — `presence`

Il transmet :

```json
{
  "timestamp": "2026-01-10T10:00:00Z",
  "motion": true,
  "battery": 72
}
```

Le niveau de batterie est optionnel.

Les données reçues sont validées avec **Zod** avant leur insertion dans MongoDB.

Un device doit avoir le statut `active` pour pouvoir envoyer de la télémétrie.

---

## Administration des devices

L'API permet à l'administrateur de :

- lister les devices ;
- filtrer les devices par statut ;
- consulter un device spécifique ;
- approuver un device ;
- révoquer un device ;
- consulter son historique de télémétrie ;
- récupérer sa dernière mesure ;
- calculer des statistiques sur une période.

Les opérations d'approbation et de révocation sont idempotentes.

---

## Pagination des mesures

Les données de télémétrie peuvent être consultées avec :

```http
GET /admin/devices/:id/telemetry?limit=20&offset=0
```

Les résultats sont triés du plus récent au plus ancien.

Exemple de réponse :

```json
{
  "data": [
    {
      "timestamp": "2026-01-10T10:00:00Z",
      "temperature": 22.5,
      "humidity": 45,
      "battery": 98
    }
  ],
  "pagination": {
    "total": 248,
    "limit": 20,
    "offset": 0
  }
}
```

---

## Statistiques MongoDB

L'API utilise également le pipeline d'agrégation MongoDB afin de calculer des statistiques sur une période.

Pour un capteur `climate` :

```json
{
  "count": 248,
  "temperature": {
    "min": 18.2,
    "max": 26.5,
    "avg": 21.8
  },
  "humidity": {
    "min": 35,
    "max": 72,
    "avg": 48.3
  }
}
```

Pour un capteur `presence`, l'API calcule notamment le nombre de détections de mouvement.

---

## Architecture

Le projet suit une séparation des responsabilités :

```text
Requête HTTP
     │
     ▼
   Routes
     │
     ▼
 Controllers
     │
     ▼
Repositories
     │
     ▼
  MongoDB
```

### Organisation du projet

```text
src/
├── app.ts
├── server.ts
├── db.ts
├── types.ts
│
├── controllers/
│   ├── devices.controller.ts
│   ├── telemetry.controller.ts
│   └── admin.controller.ts
│
├── repositories/
│   ├── devices.repository.ts
│   └── telemetry.repository.ts
│
├── routes/
│   ├── index.ts
│   ├── devices.routes.ts
│   ├── telemetry.routes.ts
│   └── admin.routes.ts
│
├── middlewares/
│   ├── auth.middleware.ts
│   ├── validate.middleware.ts
│   └── error.middleware.ts
│
├── schema/
│   ├── devices.schema.ts
│   └── telemetry.schema.ts
│
├── errors/
│   └── http-error.ts
│
└── ping/
    ├── ping.controller.ts
    └── ping.routes.ts
```

Cette architecture permet de séparer :

- le routing HTTP ;
- la logique métier ;
- l'accès aux données ;
- la validation ;
- l'authentification.

---

## Stack technique

| Technologie | Utilisation |
|---|---|
| Node.js 24 | Runtime backend |
| TypeScript | Typage statique |
| Express 5 | API REST |
| MongoDB | Persistance des devices et télémétries |
| MongoDB Driver | Accès à la base depuis Node.js |
| Zod | Validation des données |
| Docker Compose | Exécution de MongoDB |
| pnpm | Gestion des dépendances |
| Prettier | Formatage du code |

MongoDB est exécuté dans un conteneur Docker basé sur `mongo:8`.

---

## Endpoints

### Public

| Méthode | Endpoint | Description |
|---|---|---|
| GET | `/ping` | Vérification de l'état de l'API |
| POST | `/devices/register` | Enregistrement d'un device |

### Device

Authentification : `x-device-key`

| Méthode | Endpoint | Description |
|---|---|---|
| GET | `/devices/me` | Informations et statut du device |
| POST | `/telemetry` | Envoi d'une mesure |

### Administration

Authentification : `x-api-key`

| Méthode | Endpoint | Description |
|---|---|---|
| GET | `/admin/devices` | Liste des devices |
| GET | `/admin/devices?status=active` | Filtrage par statut |
| GET | `/admin/devices/:id` | Détail d'un device |
| POST | `/admin/devices/:id/approve` | Approbation d'un device |
| POST | `/admin/devices/:id/revoke` | Révocation d'un device |
| GET | `/admin/devices/:id/telemetry` | Historique paginé |
| GET | `/admin/devices/:id/telemetry/latest` | Dernière mesure |
| GET | `/admin/devices/:id/stats` | Statistiques agrégées |

---

## Installation

### Prérequis

Installer :

- Node.js 24 ou supérieur ;
- pnpm ;
- Docker / Docker Desktop ;
- Docker Compose.

### Cloner le projet

```bash
git clone https://github.com/moustapha93210/iot-monitoring-api.git
cd iot-monitoring-api
```

### Installer les dépendances

```bash
pnpm install
```

### Configurer les variables d'environnement

Copier le fichier fourni :

```bash
cp .env.example .env
```

Variables utilisées :

```env
MONGODB_URI=mongodb://localhost:27017/iot_monitoring
PORT=3000
ADMIN_API_KEY=your-secret-admin-key
```

Ne jamais versionner le fichier `.env`.

---

## Lancement

### Démarrer MongoDB

```bash
docker compose up -d
```

Vérifier le conteneur :

```bash
docker ps
```

### Démarrer l'API

Mode développement :

```bash
pnpm watch
```

Ou lancement classique :

```bash
pnpm start
```

Le serveur est accessible par défaut sur :

```text
http://localhost:3000
```

---

## Vérification

```bash
curl http://localhost:3000/ping
```

Résultat attendu :

```json
{
  "ok": true
}
```

---

## Scripts disponibles

| Commande | Description |
|---|---|
| `pnpm start` | Démarre l'API |
| `pnpm watch` | Démarre l'API avec rechargement automatique |
| `pnpm typecheck` | Vérifie les types TypeScript |
| `pnpm format` | Formate le code |
| `pnpm simulate:device` | Simule le cycle de vie d'un capteur IoT |
| `pnpm admin:approve-device <deviceId>` | Approuve un device |
| `pnpm admin:revoke-device <deviceId>` | Révoque un device |
| `pnpm db:reset` | Vide les collections MongoDB |

Le script de simulation reproduit notamment le scénario :

```text
Enregistrement
     ↓
  pending
     ↓
poll du statut
     ↓
approbation admin
     ↓
   active
     ↓
envoi périodique de télémétrie
```

---

## Compétences mises en œuvre

Ce projet m'a notamment permis de travailler sur :

- conception d'API REST avec Express ;
- développement backend avec Node.js et TypeScript ;
- programmation asynchrone avec `async/await` ;
- conception d'une architecture routes / controllers / repositories ;
- utilisation du driver MongoDB ;
- requêtes CRUD MongoDB ;
- pipelines d'agrégation MongoDB ;
- validation avec Zod ;
- middlewares Express ;
- authentification par clés API ;
- gestion des codes HTTP `400`, `401`, `403`, `404` et `500` ;
- pagination et filtrage ;
- gestion de variables d'environnement ;
- Docker et Docker Compose ;
- Git et GitHub.

---

## Origine du projet

Ce projet est issu d'un projet académique réalisé dans le cadre de ma formation à l'**ESGI**.

Un scaffold de démarrage était fourni avec :

- la structure Express initiale ;
- le health check `/ping` ;
- la configuration TypeScript ;
- Docker Compose ;
- des scripts permettant de simuler les équipements.

À partir de cette base, j'ai travaillé sur l'implémentation de la plateforme IoT : persistance MongoDB, gestion des devices, authentification, télémétrie, administration, validation des données, pagination et statistiques.

Ce repository est une version publique destinée à présenter ce travail dans mon portfolio.

---

## Améliorations envisagées

Plusieurs évolutions peuvent encore être apportées :

- ajouter une suite complète de tests d'intégration ;
- ajouter une documentation OpenAPI / Swagger ;
- mettre en place ESLint ;
- ajouter une CI avec GitHub Actions ;
- renforcer la validation des paramètres de requête ;
- ajouter un système de logs structurés ;
- déployer l'API sur une infrastructure cloud.

---

## Auteur

**Moustapha CHAÏB**

Projet réalisé dans le cadre de ma formation à l'ESGI.
