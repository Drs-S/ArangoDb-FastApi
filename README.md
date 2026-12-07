# ArangoDb-FastApi

ArangoDB (Docker) + API FastAPI + guide de démonstration en ligne de commande.

| Dossier / fichier | Rôle |
|---|---|
| `docker-compose.yml` | ArangoDB 3.12 (+ l'API avec `--profile api`) |
| `data/` | Jeu de données JSON : `users`, `products`, `bought` (arêtes) |
| `scripts/init.sh` | Crée la base `demo`, les collections, le graphe `achats` et importe `data/` |
| `scripts/arangosh.sh` | Ouvre `arangosh` sur la base `demo` |
| `aql/` | Requêtes AQL commentées pour la démo dans l'interface web (CRUD, graphe, recommandation) |
| `DEMO.md` | Script à suivre : CRUD et requêtes de graphe en CLI |
| `api/` | API FastAPI (CRUD `users` + recommandations par le graphe) |

## Démarrage

```bash
cp .env.example .env
docker compose up -d
./scripts/init.sh
```

Interface web : http://localhost:8529 (utilisateur `root`, base `demo`).

Suivre ensuite [DEMO.md](DEMO.md) (ligne de commande) ou les scripts de `aql/` (interface web).

## Scripts AQL (`aql/`)

À copier dans l'onglet *Queries* de l'interface web, dans l'ordre :

| Fichier | Contenu |
|---|---|
| `01` à `04` | CRUD : lire, créer, modifier, supprimer |
| `05` | Filtrer et trier |
| `06` à `08` | Parcours de graphe : achats d'un client, acheteurs d'un produit, clients proches |
| `09` | Recommandation par score (parcours à 3 liens) |
| `10` | Achat en direct : ajoute une arête, puis relancer `09` |

Après la démo, `./scripts/init.sh` remet la base à zéro.

## API

```bash
docker compose --profile api up -d --build
```

Docs interactives : http://localhost:8000/docs

| Méthode | Route | |
|---|---|---|
| GET | `/users`, `/users/{key}` | lire |
| POST | `/users/{key}` | créer (`{"name": "...", "age": 0}`) |
| PUT | `/users/{key}` | modifier |
| DELETE | `/users/{key}` | supprimer |
| GET | `/users/{key}/recommendations` | produits recommandés (graphe) |

Tests : `cd api && pip install -r requirements-dev.txt && pytest`
