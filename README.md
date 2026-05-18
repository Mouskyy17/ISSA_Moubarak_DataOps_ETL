# ETL DataOps Pipeline

![CI](https://github.com/VOTRE_USERNAME/VOTRE_REPO/actions/workflows/ci.yml/badge.svg)

Pipeline **ETL** complet : **Extract → Transform (pandas) → Load (PostgreSQL)**

---

## Architecture

```
NOM_PRENOM/
├── src/
│   ├── extract.py          # E : lit le CSV → DataFrame brut
│   ├── transform.py        # T : clean() + aggregate_by_month() + aggregate_by_category()
│   ├── load.py             # L : écrit les DataFrames dans PostgreSQL
│   └── run.py              # Orchestrateur E→T→L + logging
├── data/
│   └── ventes.csv          # Fichier source
├── tests/
│   ├── conftest.py         # Fixtures DataFrames + connexion DB
│   ├── test_transforms.py  # Tests unitaires pandas (SANS base de données)
│   └── test_load.py        # Tests intégration load dans PostgreSQL
├── .github/
│   └── workflows/
│       └── ci.yml          # Workflow GitHub Actions
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## Principe ETL vs ELT

| ETL (ce projet) | ELT |
|---|---|
| Transform **avant** le Load | Transform **après** le Load |
| Fonctions pandas testables sans DB | Transformations en SQL |
| Tests rapides et reproductibles | Dépendance forte à la DB |

## Démarrage rapide

### 1. Lancer PostgreSQL

```bash
docker-compose up -d
docker ps
docker exec -it etl_warehouse psql -U etl_user -d warehouse -c "\l"
```

### 2. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 3. Lancer le pipeline ETL

```bash
python src/run.py
```

Sortie attendue :
```
=== Pipeline ETL DataOps ===

[1/3] Extract ...
[Extract] 10 lignes lues depuis data/ventes.csv

[2/3] Transform (pandas)...
  2 lignes invalides ecartees
  8 lignes valides conservees
  CA total : 1290.40 EUR

[3/3] Load (PostgreSQL)...
  8 ventes chargees dans ventes_propres
  3 mois charges dans ca_par_mois
  3 categories chargees dans ca_par_categorie

[DONE] Pipeline ETL termine avec succes.
```

### 4. Lancer les tests

```bash
# Tests unitaires pandas uniquement (pas besoin de DB)
pytest -v tests/test_transforms.py

# Tests d'intégration (nécessite PostgreSQL)
pytest -v tests/test_load.py

# Tous les tests avec couverture
pytest --cov=src --cov-report=term-missing tests/
```

## Valeurs attendues après transformation

| Métrique | Valeur |
|---|---|
| Lignes valides après `clean()` | **8** |
| CA total | **1 290,40 EUR** |
| CA janvier | **485,50 EUR** |
| CA février | **315,40 EUR** |
| CA mars | **505,00 EUR** |
| Mois distincts | **3** |

## Tables PostgreSQL créées

| Table | Description |
|---|---|
| `ventes_propres` | Données nettoyées (8 lignes) |
| `ca_par_mois` | CA agrégé par mois (3 lignes) |
| `ca_par_categorie` | CA agrégé par catégorie (bonus) |
| `run_log` | Journal d'exécution du pipeline |

## CI/CD GitHub Actions

Le workflow `.github/workflows/ci.yml` :
1. Lance un service PostgreSQL 15
2. Installe les dépendances Python
3. Exécute les tests unitaires pandas (sans DB)
4. Exécute les tests d'intégration (avec DB)
5. Génère le rapport de couverture

---

*Dr. Abdelhak Touiti — Université — Cours DevOps & DataOps — Jour 2*
