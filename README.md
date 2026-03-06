## Backend Laravel – API VOYAGE

Ce dossier est destiné au **backend Laravel + MySQL** qui alimente l’application VOYAGE.

### 1. Structure recommandée

Tu peux générer un projet Laravel standard directement dans ce dossier (ou cloner un dépôt existant) :

```bash
cd backend
laravel new api-voyage
```

Ou, si le projet existe déjà ailleurs, copie son contenu ici pour obtenir une structure de type :

```text
backend/
  api-voyage/
    app/
    bootstrap/
    config/
    database/
      migrations/
      seeders/
    public/
    resources/
    routes/
    storage/
    tests/
    .env.example
    composer.json
```

### 2. Routes principales (rappel)

Les endpoints prévus pour VOYAGE sont par exemple :

- `GET /api/students` – liste des étudiants
- `GET /api/students/{id}` – détail d’un étudiant
- `PUT /api/students/{id}` – mise à jour d’un étudiant
- `GET /api/dashboard/summary` – chiffres clés tableau de bord
- `GET /api/wash-appointments` – RDV de lavage
- `PATCH /api/wash-appointments/{id}/status` – changement de statut lavage
- `GET /api/contacts` – liste des contacts pour la messagerie
- `GET /api/contacts/{id}/messages` – messages d’un contact
- `POST /api/contacts/{id}/messages` – envoyer un message

Ces routes doivent être déclarées dans `routes/api.php` et pointer vers les contrôleurs correspondants (`StudentController`, `DashboardController`, `WashAppointmentController`, `ContactController`, ...).

### 3. Connexion avec le frontend

Le frontend Next.js (dossier racine ou futur dossier `frontend/`) consomme l’API via `lib/api.ts` :

- La base d’URL est définie par la variable d’environnement :

```bash
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

- Les appels se font avec des chemins relatifs (`/students`, `/dashboard/summary`, `/wash-appointments`, etc.).

Pense à bien configurer **CORS** dans Laravel (`config/cors.php`) pour autoriser l’origine du frontend (`http://localhost:3000` en développement).

