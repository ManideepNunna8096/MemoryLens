# MemoryLens — AI-Powered Photo Organizer

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-App_Factory-000000?logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16_+_pgvector-4169E1?logo=postgresql&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-CLIP_+_Places365-EE4C2C?logo=pytorch&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

MemoryLens is a full-stack AI-powered photo organizer built with **Flask**, **PostgreSQL (`pgvector`)**, **OpenAI CLIP (`ViT-B/32`)**, and **ResNet-18 Places365**. It transforms disorganized photo libraries into a searchable, auto-categorized memory workspace with semantic text-to-image search, dual-layer duplicate detection, EXIF-based timeline browsing, and secure expiring share links.

---

## Running Locally (Deployment Note)

> **Why is there no live public demo URL?**
> MemoryLens runs full local PyTorch inference using **OpenAI CLIP (`ViT-B/32`, ~400 MB)** and **ResNet-18 Places365 (~45 MB)** alongside **PostgreSQL + `pgvector`**. Typical no-card free hosting tiers cannot reliably host both ML models and persistent photo storage without stripping out the AI pipeline.
>
> Rather than degrading the features, complete screenshots of the working application are included below, and you can clone and run the full stack locally in a few minutes using **VS Code** (or PyCharm/IntelliJ) and Docker.

---

## Key Features

- **Authentication & Security:** JWT access/refresh tokens with automatic frontend renewal, PBKDF2-HMAC-SHA256 password hashing, rate-limited auth endpoints (`Flask-Limiter`), ownership-checked private image delivery (`/photos/<id>/file`), and `itsdangerous` signed expiring share links (72-hour default).
- **Automatic Scene Classification:** Predicts 365 place/scene categories (e.g., *Beach*, *Office*, *Kitchen*, *Park*, *Temple Asia*) using **ResNet-18 Places365**.
- **Semantic Photo Search:** Natural-language search powered by **CLIP (`ViT-B/32`)** 512-dimensional normalized embeddings stored in PostgreSQL `pgvector` (IVFFlat cosine index), using 4-prompt text averaging, cosine distance (`<=>`), scene-name boosting, and adaptive score filtering.
- **Non-Blocking Background Processing:** Photo uploads and event organization return `202 Accepted` immediately with UUID-based job IDs (`BackgroundJob`), process in a `ThreadPoolExecutor` with per-photo commits for crash safety, and support frontend progress polling plus failure retries (`POST /photos/retry`).
- **Event Albums:** Auto-groups ready photos into broader category albums (e.g., *Vacation & Outdoors*, *Campus & Learning*, *Sacred & Heritage*, *Home Moments*) with rename, merge, split, move, remove, export, and share actions. *(Note: `ml/event_organizer.py` also includes PCA + KMeans subclustering and 72-hour time-gap helpers ready for future activation.)*
- **Timeline Browsing:** Chronological drill-down (**Year → Month → Day**) using EXIF `captured_at` timestamps with automatic fallback to `uploaded_at`.
- **Dual-Layer Duplicate Detection:** Detects byte-identical copies via **SHA-256** and visually similar near-duplicates via **64-bit perceptual dHash** (Hamming distance ≤ 4) with keep/trash cleanup.
- **Gallery & Folder Management:** Custom folder overrides, favorites, archive, trash/restore, renaming, bulk actions, infinite scroll (`IntersectionObserver`), and in-memory ZIP exports containing a `manifest.json`.
- **Operations, CLI & Backups:** `/admin/health` dashboard (DB, `pgvector`, ML models, backups), structured request-ID logging, `flask vectors` CLI tools, and timestamped PostgreSQL `pg_dump` + uploads ZIP backups.

---

## Screenshots

### Gallery Workspace
![Gallery Workspace](docs/screenshots/02-gallery.jpg)

### Semantic Search (CLIP + pgvector)
![Semantic Search](docs/screenshots/04-search.jpg)

### Event Albums
![Event Albums](docs/screenshots/05-events.jpg)

| Upload & AI Classification | Login & Authentication |
| :---: | :---: |
| ![Upload](docs/screenshots/03-upload.jpg) | ![Login](docs/screenshots/01-login.jpg) |

| Timeline (Year View) | Timeline (Month View) |
| :---: | :---: |
| ![Timeline Year](docs/screenshots/06-timeline-year.jpg) | ![Timeline Month](docs/screenshots/07-timeline-month.jpg) |

| Timeline (Day View) | Duplicate Detection (SHA-256 & dHash) |
| :---: | :---: |
| ![Timeline Day](docs/screenshots/08-timeline-day.jpg) | ![Duplicates](docs/screenshots/09-duplicates.jpg) |

### System Health & Backups
![Admin Health](docs/screenshots/10-admin-health.jpg)

---

## Architecture Overview

![System Architecture](docs/system_architecture.svg)

### Database Schema

![Database Schema](docs/database_schema.svg)

```text
Static HTML/CSS/JS Frontend -> api.js (JWT + Refresh + Blob Hydration) -> Flask Blueprints (10)
    -> Service Layer (vector_search, background_tasks, duplicate_detection, share_utils, etc.)
        -> PostgreSQL + pgvector (metadata + 512D embeddings)
        -> backend/uploads/ (UUID-named image files)
        -> ml/ (CLIP ViT-B/32 + ResNet-18 Places365)
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (custom properties), Vanilla ES6+ JavaScript (`api.js`, `IntersectionObserver`, `XMLHttpRequest` progress, `FileReader`) |
| **Backend** | Flask (app-factory pattern, 10 Blueprints), Flask-JWT-Extended, Flask-SQLAlchemy, Flask-Migrate (Alembic), Flask-Limiter, Flask-CORS |
| **Database** | PostgreSQL 16 (required) + `pgvector` extension (IVFFlat cosine index) |
| **AI / ML** | PyTorch, torchvision, OpenAI CLIP (`ViT-B/32`), ResNet-18 Places365, Pillow, NumPy, scikit-learn |
| **Security & Utilities** | Werkzeug (PBKDF2 hashing, `secure_filename`), `itsdangerous` (`URLSafeSerializer`), `python-dotenv`, `click` |
| **Infrastructure & Testing** | Docker Compose (`pgvector/pgvector:pg16`), `pg_dump`, `pytest`, `unittest` |

---

## Project Structure

```text
MemoryLens/
├── frontend/                   # Static multi-page client (HTML, CSS, JS)
│   ├── index.html              # Login & registration
│   ├── css/main.css            # Shared dark-theme styling
│   ├── js/api.js               # Centralized API client, JWT refresh, job polling, blob images
│   └── pages/                  # gallery, upload, search, events, timeline, duplicates, share, admin-health
├── backend/
│   ├── app.py                  # Flask app factory (create_app)
│   ├── app_logging.py          # Structured request/response logging with request IDs
│   ├── extensions.py           # SQLAlchemy, JWT, Limiter, Migrate singletons
│   ├── error_handlers.py       # Consistent JSON error responses
│   ├── security.py             # Email & password strength validation
│   ├── background_tasks.py     # ThreadPoolExecutor photo & event processing jobs
│   ├── ml_services.py          # Lazy-loaded bridge to ml/ with lru_cache
│   ├── vector_search.py        # pgvector similarity search & backfill helpers
│   ├── vector_cli.py           # flask vectors status / backfill commands
│   ├── duplicate_detection.py  # SHA-256 & 64-bit dHash computation
│   ├── photo_metadata.py       # EXIF capture-time extraction
│   ├── photo_collections.py    # Active, favorites, archived, trash filters
│   ├── event_album_service.py  # Event visibility & dominant_scene computation
│   ├── share_utils.py          # Signed expiring tokens & in-memory ZIP exports
│   ├── time_utils.py           # Naive UTC storage & local display conversion
│   ├── backup_cli.py           # PostgreSQL dump + uploads ZIP + manifest generator
│   ├── config/settings.py      # Environment-driven configuration
│   ├── models/                 # User, Photo, Event, BackgroundJob
│   ├── routes/                 # 10 Flask blueprints
│   ├── migrations/             # 6 sequential Alembic schema migrations
│   ├── scripts/                # Backup, SQLite importer, Windows bootstrap scripts
│   └── tests/                  # Integration & PostgreSQL smoke test suites
├── ml/
│   ├── clip_search.py          # CLIP ViT-B/32 image & 4-prompt text embeddings
│   ├── scene_classifier.py     # ResNet-18 Places365 inference
│   ├── event_organizer.py      # Scene category mapping + PCA/KMeans helpers
│   ├── categories_places365.txt
│   └── resnet18_places365.pth.tar
├── docs/                       # Architecture SVGs, reports, and UI screenshots
├── docker-compose.yml          # PostgreSQL + pgvector container
└── .env.example
```

---

## Local Setup (VS Code / IntelliJ / PyCharm)

### Prerequisites
- **Python 3.10+**
- **Docker Desktop** (recommended for PostgreSQL + `pgvector`) *or* a local PostgreSQL 14+ instance with `pgvector` installed
- **Git**

### 1. Clone the repository
```bash
git clone [https://github.com/ManideepNunna8096/MemoryLens.git](https://github.com/ManideepNunna8096/MemoryLens.git)
cd MemoryLens
```

### 2. Start PostgreSQL + `pgvector`
```bash
docker compose up -d postgres
```

### 3. Configure environment variables
Copy `.env.example` to `.env` and set your local values (keeping PostgreSQL enabled):
```bash
DATABASE_URL=postgresql://memorylens:memorylens@127.0.0.1:5432/memorylens
VECTOR_BACKEND=pgvector
```

### 4. Set up the backend & apply migrations
```bash
cd backend
python -m venv venv
# Windows (PowerShell):
venv\Scripts\activate
# macOS / Linux:
# source venv/bin/activate

pip install -r requirements.txt
pip install git+[https://github.com/openai/CLIP.git](https://github.com/openai/CLIP.git)

# Windows (CMD): set FLASK_APP=app:create_app
# Windows (PowerShell):
$env:FLASK_APP="app:create_app"
# macOS / Linux:
# export FLASK_APP=app:create_app

flask db upgrade
python app.py
```

At startup, the backend confirms PostgreSQL and `pgvector` readiness:
- `[DB] PostgreSQL fully active`
- `[VECTOR] pgvector enabled`

### 5. Run the frontend
Serve the `frontend/` folder using the **VS Code Live Server** extension (port `5500`) or any static server (e.g., `python -m http.server 5500` inside `frontend/`), ensuring the origin is included in `FRONTEND_ORIGINS`:
- `http://127.0.0.1:5500` / `http://localhost:5500`
- `http://127.0.0.1:3000` / `http://localhost:3000`

Open `frontend/index.html` to register and start uploading photos, or check `frontend/pages/admin-health.html` to verify DB, `pgvector`, model, and backup status.

---

## Environment Variables

| Variable | Description |
| :--- | :--- |
| `SECRET_KEY` | Flask secret key and signing key for `itsdangerous` share tokens |
| `JWT_SECRET_KEY` | Separate signing key for JWT access/refresh tokens |
| `DATABASE_URL` | Required PostgreSQL connection string (`postgresql://...`) |
| `UPLOAD_FOLDER` | Path to store uploaded image files (default `backend/uploads`) |
| `ML_FOLDER` | Path to ML modules and model weights (default `ml`) |
| `VECTOR_BACKEND` | Vector search backend (`pgvector`) |
| `CLIP_VECTOR_DIM` | Embedding dimension size (`512`) |
| `FRONTEND_ORIGINS` | Comma-separated allowed CORS origins |
| `JWT_ACCESS_MINUTES` / `JWT_REFRESH_DAYS` | Token expiration lifetimes |
| `AUTH_RATE_LIMIT` | Rate limit policy for auth routes |
| `TASKS_EAGER` | Set `true` only for tests/synchronous debugging; keep `false` normally |

---

## API Overview

### Auth (`/auth`)
- `POST /auth/register` · `POST /auth/login` · `POST /auth/refresh`

### Photos (`/photos`)
- `POST /photos/upload` (`202 Accepted` + job ID) · `GET /photos/all` · `GET /photos/scenes`
- `POST /photos/bulk` · `POST /photos/retry` · `POST /photos/export` · `POST /photos/share`
- `POST /photos/<id>/rename` · `GET /photos/<id>/file` (JWT-protected) · `DELETE /photos/<id>`

### Folders (`/folders`)
- `GET /folders/all` · `POST /folders/move-photos` · `POST /folders/rename` · `POST /folders/merge` · `POST /folders/delete`

### Search & Timeline
- `GET /search?q=...` — Natural-language CLIP + `pgvector` semantic search
- `GET /timeline?group=year|month|day` — EXIF-ordered chronological grouping

### Events (`/events`)
- `POST /events/organize` (`202 Accepted` + job ID) · `GET /events/all` · `GET /events/<id>/photos`
- `PATCH /events/<id>` · `POST /events/merge` · `POST /events/<id>/split`
- `POST /events/move-photos` · `POST /events/<id>/remove-photos`
- `GET /events/<id>/export` · `POST /events/<id>/share` · `DELETE /events/<id>`

### Duplicates (`/duplicates`)
- `GET /duplicates` · `POST /duplicates/scan` · `POST /duplicates/trash` · `POST /duplicates/keep`

### Jobs, Public Share & Admin
- `GET /jobs/<job_id>` — Poll background processing status
- `GET /share/photos?token=...` · `GET /share/photos/file` · `GET /share/photos/download`
- `GET /share/event?token=...` · `GET /share/event/file` · `GET /share/event/download`
- `GET /admin/health` · `POST /admin/backup`

---

## Migrations, CLI & Backups

### Database Migrations (6 Alembic Revisions)
`backend/migrations/` evolves the schema safely with **backfill-before-drop** data preservation:
1. Core tables (`users`, `photos`, `events`, `jobs`) and AI processing metadata
2. `pgvector` extension, `clip_vector_pg vector(512)`, and IVFFlat cosine index
3. `custom_folder` support for user-defined folders
4. Defensive `pgvector` runtime alignment
5. Backfill of legacy embeddings into `clip_vector_pg` and removal of legacy columns
6. Gallery metadata (`display_name`, `sha256_hash`, `dhash`, `is_favorite`, `is_archived`, `trashed_at`) and indexes

### Vector Maintenance CLI
```bash
flask vectors status
flask vectors backfill
```

### Backup & Restore
```bash
flask backup create               # PostgreSQL .dump + uploads .zip + manifest.json
flask backup create --no-uploads  # Database dump + manifest only
```
Backups are written to `backend/backups/`. Restore using `pg_restore` into PostgreSQL and unpack the uploads ZIP into `backend/uploads/`.

---

## Testing

The backend includes integration tests using a real PostgreSQL test database with `pgvector` and monkeypatched ML functions for fast, deterministic execution (`TASKS_EAGER=True`):

```bash
# Unittest suite
backend\venv\Scripts\python.exe -m unittest backend.tests.test_unittest_app -v

# PostgreSQL smoke suite (auth, upload, gallery, timeline, events)
cd backend
python -m unittest tests.test_smoke_postgres -v
```

*(A pytest suite is also available in `backend/tests/` for teams using pytest.)*

---

## Known Limitations & Future Roadmap

- **Background Queue:** In-process `ThreadPoolExecutor` (`max_workers=2`) is not durable across restarts — future upgrade: **Celery + Redis** or RQ.
- **Rate Limiting:** `memory://` limiter storage is single-instance — future upgrade: **Redis**.
- **Storage & Deployment:** Local filesystem (`backend/uploads/`) fits local/demo runs — future upgrade: **S3-compatible object storage** and role-based admin auth on `/admin/*`.
- **Event Clustering:** Activate the existing **PCA + KMeans** and time-gap clustering pipeline in `ml/event_organizer.py` alongside user-preference toggles.
- **Upcoming Features:** OCR text search inside images, face/person clustering, and EXIF GPS map views.

---

## Author

**Nunna Manideep**
- GitHub: [github.com/ManideepNunna8096](https://github.com/ManideepNunna8096)
- LinkedIn: [linkedin.com/in/manideep-nunna-050138276](https://www.linkedin.com/in/manideep-nunna-050138276/)
- Email: `nunnamanideep@gmail.com`

---

## License

This project is open source and available under the [MIT License](LICENSE).