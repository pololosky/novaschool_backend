# NovaSchool Backend

Socle de l'API NovaSchool : FastAPI, SQLAlchemy et PostgreSQL. Le projet est
volontairement limité à sa structure, à la configuration de la base et à une
route de santé; les fonctionnalités métier seront ajoutées progressivement.

## Prérequis

- Python 3.11 ou supérieur
- PostgreSQL pour les prochaines étapes utilisant la base

## Démarrer l'API (PowerShell)

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
uvicorn app.main:app --reload
```

L'API est disponible sur <http://127.0.0.1:8000>, sa documentation interactive
sur <http://127.0.0.1:8000/docs>, et son endpoint de santé sur
<http://127.0.0.1:8000/api/v1/health>.

La route de santé confirme uniquement que l'API répond; elle ne vérifie pas la
connexion PostgreSQL. Le serveur ne crée pas automatiquement de tables.

Le backend est encore un squelette : le parcours de demande, d'approbation et
d'activation d'un établissement n'est pas implémenté. Le flux prévu et son
schéma sont décrits dans [l'architecture](../ARCHITECTURE_NEXT_FASTAPI.md) et
le [schéma PostgreSQL](../SCHEMA_POSTGRESQL.sql).

## Tests

```powershell
python -m pytest
```

## Migrations

Les migrations de schéma seront gérées avec Alembic. Après avoir défini les
premiers modèles, elles pourront être générées avec :

```powershell
alembic revision --autogenerate -m "description"
alembic upgrade head
```

Configurez `DATABASE_URL` dans `.env` pour pointer vers votre base PostgreSQL.
Ne commitez jamais ce fichier ni de secrets.
