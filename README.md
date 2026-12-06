# AWAM — Back-end

API de **AWAM**, plateforme web d'aide à la décision pour le suivi agricole par imagerie satellitaire, développée pour l'association Wallah We Can afin de suivre ses fermes en Tunisie.

> Front-end associé : [awam_front_](https://github.com/jbelimaram/awam_front_)

## Fonctionnalités
- **Fermes et parcelles** : import des géométries depuis des fichiers GeoJSON et stockage dans PostGIS.
- **Imagerie satellitaire** : récupération automatique des scènes Sentinel-2 (Microsoft Planetary Computer, STAC), avec un masquage des nuages propre à chaque parcelle.
- **Indices spectraux** : calcul de 14 indices (NDVI, NDMI, NDWI, EVI, SAVI…) et statistiques par parcelle, avec un historique de 3 ans.
- **Stockage des rasters** au format COG (Cloud Optimized GeoTIFF) sur Backblaze B2.
- **Suivi et diagnostic des cultures** : stades phénologiques, seuils agronomiques, prévision des récoltes.
- **Irrigation** : équipements, arrosages, bilan hydrique selon la méthode FAO-56, alertes de manque ou d'excès d'eau.
- **Climat** : météo quotidienne (Open-Meteo), facteurs de risque, projection climatique 2020–2040 (Copernicus).
- **Employés, équipes et planning** des tâches.
- **Alertes** dans l'application et par e-mail, rapports PDF.
- **Authentification** JWT et Google OAuth.

## Technologies
Python · FastAPI · PostgreSQL/PostGIS · SQLAlchemy · Alembic · Celery · Redis · Rasterio · Xarray · Shapely · Backblaze B2 · Open-Meteo · Copernicus CDS

## Architecture
app/
├── api/routes/   # Routes de l'API
├── models/       # Modèles SQLAlchemy
├── schemas/      # Schémas Pydantic
├── services/     # Logique métier (Sentinel-2, indices, diagnostic, irrigation…)
├── tasks/        # Tâches Celery
├── scripts/      # Scripts ponctuels (historique, vérifications)
├── celery_app.py # Planning des tâches
└── main.py       # Point d'entrée
alembic/          # Migrations

## Installation
Prérequis : Python 3.12, PostgreSQL avec PostGIS, Redis.

    git clone https://github.com/jbelimaram/awam_back_.git
    cd awam_back_
    python -m venv .venv
    .venv\Scripts\activate
    pip install -r requirements.txt
    alembic upgrade head

Créez un fichier `.env` (à ne jamais publier) avec au minimum :
`DATABASE_URL`, `REDIS_URL`, `JWT_SECRET_KEY`, `SESSION_SECRET_KEY`, `FRONTEND_URL`, les clés Google OAuth, Backblaze B2, Cloudinary, Resend et Copernicus CDS.

## Lancement
Dans trois terminaux :

    uvicorn app.main:app --reload
    celery -A app.celery_app worker --loglevel=info --pool=solo
    celery -A app.celery_app beat --loglevel=info

Documentation de l'API : http://localhost:8000/docs

⚠️ Ne lancez qu'un seul Celery Beat pour une même base, sinon les tâches s'exécutent en double.

## Équipe
Projet réalisé par deux développeuses full-stack, dont [Maram Jbeli](https://github.com/jbelimaram).
