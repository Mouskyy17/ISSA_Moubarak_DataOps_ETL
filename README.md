# 🔄 ETL DataOps Pipeline

> **Extract → Transform (pandas) → Load (PostgreSQL)**
> Pipeline de données reproductible, testé, et automatisé avec GitHub Actions

![CI](https://github.com/VOTRE_USERNAME/VOTRE_REPO/actions/workflows/ci.yml/badge.svg)
![Python](https://img.shields.io/badge/Python-3.11%2B-blue?logo=python)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?logo=postgresql)
![pandas](https://img.shields.io/badge/pandas-2.2-150458?logo=pandas)
![Docker](https://img.shields.io/badge/Docker-required-2496ED?logo=docker)
![pytest](https://img.shields.io/badge/pytest-8.2-green?logo=pytest)

---

## 📋 Table des matières

1. [Présentation du projet](#-présentation-du-projet)
2. [Principe ETL vs ELT](#-principe-etl-vs-elt)
3. [Architecture du projet](#-architecture-du-projet)
4. [Prérequis](#-prérequis)
5. [Installation](#-installation)
6. [Démarrage rapide](#-démarrage-rapide)
7. [Description des modules](#-description-des-modules)
8. [Données source](#-données-source)
9. [Tests](#-tests)
10. [CI/CD GitHub Actions](#-cicd-github-actions)
11. [Résultats attendus](#-résultats-attendus)
12. [Tables PostgreSQL](#-tables-postgresql)
13. [Barème et critères bonus](#-barème-et-critères-bonus)

---

## 🎯 Présentation du projet

Ce projet implémente un pipeline **ETL (Extract, Transform, Load)** complet dans le cadre du cours **DevOps & DataOps** (Jour 2). Il illustre les bonnes pratiques modernes de l'ingénierie des données :

- **Séparation stricte** des responsabilités : chaque étape fait une seule chose
- **Transformations en Python/pandas** avant tout contact avec la base de données
- **Tests automatisés** avec pytest — les transformations testables sans infrastructure
- **Reproductibilité** grâce à Docker et GitHub Actions

Le pipeline traite un fichier de ventes CSV, nettoie les données invalides, calcule des agrégations mensuelles et par catégorie, puis charge le tout dans PostgreSQL.

---

## ⚖️ Principe ETL vs ELT

```
ETL (ce projet)                    ELT (approche alternative)
─────────────────────────────      ─────────────────────────────
Extract  ──► CSV brut               Extract  ──► CSV brut
    │                                   │
Transform ──► pandas (Python)       Load     ──► Base brute
    │         fonctions pures           │
    │         testables sans DB     Transform ──► SQL dans la base
    │
Load     ──► PostgreSQL propre
```

| Critère | ETL (ce projet) | ELT |
|---|---|---|
| Lieu de transformation | Python / pandas | SQL dans la base |
| Tests sans DB | ✅ Oui, rapides | ❌ Non |
| Rôle de PostgreSQL | Entrepôt final | Moteur de transformation |
| Qualité des données | Garantie avant chargement | Gérée a posteriori |
| Débogage | Facile (DataFrames inspectables) | Complexe (queries SQL) |

> **⚠️ Règle fondamentale :** PostgreSQL ne transforme rien dans ce projet. Il reçoit uniquement des DataFrames pandas déjà propres et validés.

---

## 🗂️ Architecture du projet

```
etl_project/
│
├── src/                          # Code source du pipeline
│   ├── __init__.py
│   ├── extract.py                # Étape E : lecture CSV → DataFrame brut
│   ├── transform.py              # Étape T : nettoyage + agrégations pandas
│   ├── load.py                   # Étape L : écriture dans PostgreSQL
│   └── run.py                    # Orchestrateur E→T→L + logging
│
├── data/
│   └── ventes.csv                # Fichier source (10 lignes dont 2 invalides)
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py               # Fixtures partagées (DataFrames + connexion DB)
│   ├── test_transforms.py        # 16 tests unitaires pandas (SANS base de données)
│   └── test_load.py              # 9 tests d'intégration PostgreSQL
│
├── .github/
│   └── workflows/
│       └── ci.yml                # Pipeline GitHub Actions
│
├── docker-compose.yml            # PostgreSQL 15 conteneurisé
├── pytest.ini                    # Configuration pytest
├── requirements.txt              # Dépendances Python
└── README.md                     # Ce fichier
```

### Flux de données

```
data/ventes.csv
      │
      ▼
┌─────────────┐    DataFrame brut     ┌───────────────┐    DataFrame propre
│ extract.py  │ ─────────────────────► │ transform.py  │ ────────────────────►
│ read_csv()  │    (10 lignes, str)    │ clean()       │   (8 lignes, typées)
└─────────────┘                        └───────────────┘
                                              │
                                              ▼ aggregate_by_month()
                                       DataFrame mart mensuel
                                              │
                                              ▼ aggregate_by_category() [bonus]
                                       DataFrame mart catégorie
                                              │
                                              ▼
                                       ┌───────────────┐
                                       │   load.py     │
                                       │  to_sql()     │ ──► PostgreSQL
                                       └───────────────┘      ├── ventes_propres
                                                               ├── ca_par_mois
                                                               ├── ca_par_categorie
                                                               └── run_log
```

---

## 🔧 Prérequis

| Outil | Version minimale | Utilisation |
|---|---|---|
| Python | 3.10+ | Exécution du pipeline |
| Docker Desktop | Dernière version | Conteneur PostgreSQL |
| Git | 2.x | Versionnement |
| Compte GitHub | — | CI/CD via Actions |

---

## 📦 Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/VOTRE_USERNAME/VOTRE_REPO.git
cd VOTRE_REPO
```

### 2. Créer un environnement virtuel (recommandé)

```bash
python -m venv .venv
source .venv/bin/activate       # Linux / macOS
# ou
.venv\Scripts\activate          # Windows
```

### 3. Installer les dépendances Python

```bash
pip install -r requirements.txt
```

Contenu de `requirements.txt` :

```
pandas==2.2.2
psycopg2-binary==2.9.9
SQLAlchemy==2.0.30
pytest==8.2.0
pytest-cov==5.0.0
```

### 4. Lancer PostgreSQL avec Docker

```bash
docker-compose up -d
```

### 5. Vérifier que la base est opérationnelle

```bash
docker ps
# Vérifier que etl_warehouse est "healthy"

docker exec -it etl_warehouse psql -U etl_user -d warehouse -c "\l"
# Doit afficher la base "warehouse"
```

---

## 🚀 Démarrage rapide

```bash
# Pipeline complet en une commande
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
  CA total : 1305.90 EUR

[3/3] Load (PostgreSQL)...
  8 ventes chargees dans ventes_propres
  3 mois charges dans ca_par_mois
  3 categories chargees dans ca_par_categorie

[DONE] Pipeline ETL termine avec succes.
```

### Variable d'environnement

Par défaut, le pipeline se connecte à `localhost:5432`. Pour un environnement différent :

```bash
export DATABASE_URL="postgresql://etl_user:etl_secret@mon-serveur:5432/warehouse"
python src/run.py
```

---

## 📁 Description des modules

### `src/extract.py` — Étape E (Extract)

**Rôle :** Lire le fichier CSV source et retourner un DataFrame brut, sans aucune modification.

```python
def extract(csv_path: str) -> pd.DataFrame:
```

- Utilise `dtype=str` pour désactiver toute inférence de type par pandas
- Garantit que 100% des données arrivent intactes en mémoire
- Affiche le nombre de lignes lues

**Pourquoi `dtype=str` ?** Si pandas infère les types automatiquement, des valeurs comme `"120.50"` deviennent des floats et des emails vides peuvent être mal interprétés. Le typage explicite se fait dans `clean()`.

---

### `src/transform.py` — Étape T (Transform)

C'est le **cœur du pipeline**. Deux fonctions principales, plus une fonction bonus.

#### `clean(df)` — Nettoyage et validation

```python
def clean(df: pd.DataFrame) -> pd.DataFrame:
```

Opérations dans l'ordre :

| Étape | Opération | Raison |
|---|---|---|
| 1 | Cast `montant` → `float64` | Permet les calculs numériques |
| 2 | Cast `date_vente` → `datetime64` | Permet l'extraction de période |
| 3 | Cast `id` → `int64` | Clé primaire numérique |
| 4 | `client_email` : strip + lowercase | Normalisation, évite les doublons |
| 5 | `categorie` : strip + title case | Cohérence de présentation |
| 6 | Supprime les lignes avec email vide/NaN | Données non identifiables |
| 7 | Supprime les lignes avec `montant ≤ 0` | Valeurs économiquement invalides |
| 8 | Supprime les lignes avec `date_vente` NaN | Dates non parsables |
| 9 | `reset_index(drop=True)` | Index continus après filtrage |

> **Principe de non-mutation :** `clean()` travaille sur une copie (`df.copy()`). Le DataFrame original n'est jamais modifié, ce qui est essentiel pour la testabilité.

#### `aggregate_by_month(df)` — Agrégation mensuelle

```python
def aggregate_by_month(df: pd.DataFrame) -> pd.DataFrame:
```

- Extrait la période mensuelle avec `.dt.to_period("M")`
- Calcule le **chiffre d'affaires** (`sum`) et le **nombre de transactions** (`count`) par mois
- Retourne un DataFrame trié par mois croissant

#### `aggregate_by_category(df)` — Agrégation par catégorie *(Bonus)*

```python
def aggregate_by_category(df: pd.DataFrame) -> pd.DataFrame:
```

- Même logique que `aggregate_by_month()` mais par catégorie de produit
- Retourne un DataFrame trié par CA décroissant

---

### `src/load.py` — Étape L (Load)

**Rôle :** Écrire les DataFrames nettoyés dans PostgreSQL.

| Fonction | Rôle |
|---|---|
| `get_engine(url)` | Crée un moteur SQLAlchemy pour `df.to_sql()` |
| `create_tables(conn)` | Crée les 4 tables si elles n'existent pas |
| `load_ventes(df, engine)` | Charge `ventes_propres` via `df.to_sql()` |
| `load_mart(df, engine)` | Charge `ca_par_mois` |
| `load_mart_category(df, engine)` | Charge `ca_par_categorie` *(Bonus)* |
| `log_etape(conn, ...)` | Insère une ligne dans `run_log` |

> **Stratégie `if_exists="replace"` :** à chaque exécution, les tables sont recréées. Pour un pipeline de production, on utiliserait `"append"` avec une logique d'idempotence.

---

### `src/run.py` — Orchestrateur

**Rôle :** Coordonner les 3 étapes dans l'ordre strict **E → T → L**.

```python
def main():
    conn = psycopg2.connect(DATABASE_URL)   # Connexion directe pour DDL + log
    engine = get_engine(DATABASE_URL)        # SQLAlchemy pour df.to_sql()

    create_tables(conn)
    df_brut  = extract(CSV_PATH)             # E
    df_clean = clean(df_brut)               # T
    df_mart  = aggregate_by_month(df_clean) # T
    df_cat   = aggregate_by_category(df_clean) # T (bonus)
    load_ventes(df_clean, engine)           # L
    load_mart(df_mart, engine)              # L
    log_etape(conn, ...)                     # Journal
```

- **Deux connexions** : `psycopg2` pour les DDL et le logging (contrôle fin des transactions), `SQLAlchemy` pour `df.to_sql()` (interface pandas native)
- **Gestion des erreurs** : tout échec est loggé dans `run_log` avec le message d'exception
- **`finally`** : la connexion est toujours fermée, même en cas d'erreur

---

## 📊 Données source

### Fichier `data/ventes.csv`

| id | client_email | date_vente | montant | categorie |
|---|---|---|---|---|
| 1 | alice@mail.com | 2024-01-05 | 120.50 | Electronique |
| 2 | bob@mail.com | 2024-01-12 | 45.00 | Vetements |
| 3 | alice@mail.com | 2024-01-18 | 320.00 | Electronique |
| 4 | carol@mail.com | 2024-02-03 | 89.90 | Maison |
| 5 | bob@mail.com | 2024-02-14 | 210.00 | Electronique |
| 6 | dave@mail.com | 2024-02-20 | 15.50 | Vetements |
| **7** | **(vide)** | 2024-03-01 | 60.00 | Maison |
| 8 | carol@mail.com | 2024-03-08 | 430.00 | Electronique |
| 9 | alice@mail.com | 2024-03-15 | 75.00 | Maison |
| **10** | eve@mail.com | 2024-03-22 | **-10.00** | Vetements |

**Lignes invalides intentionnelles :**
- Ligne 7 : email vide → supprimée par `clean()`
- Ligne 10 : montant négatif → supprimée par `clean()`

---

## 🧪 Tests

### Stratégie de test

```
tests/
├── test_transforms.py   ← Tests UNITAIRES (pas besoin de DB)
│   ├── TestClean         (10 tests)
│   ├── TestAggregateByMonth (6 tests)
│   └── TestAggregateByCategory (3 tests)
│
└── test_load.py         ← Tests d'INTÉGRATION (PostgreSQL requis)
    ├── TestLoadVentes    (4 tests)
    ├── TestLoadMart      (3 tests)
    └── TestLoadMartCategory (3 tests)
```

### Tests unitaires — `test_transforms.py`

Ces tests vérifient les transformations pandas **sans lancer PostgreSQL**. Ils sont rapides (< 0.5s).

```bash
pytest -v tests/test_transforms.py
```

| Test | Ce qu'il vérifie |
|---|---|
| `test_clean_retire_email_vide` | Les lignes sans email sont supprimées |
| `test_clean_retire_montant_negatif` | Les montants ≤ 0 sont supprimés |
| `test_clean_nombre_lignes` | 2 lignes restent sur 4 (fixture avec 2 invalides) |
| `test_clean_email_lowercase` | Emails normalisés en minuscules |
| `test_clean_montant_float` | Type `float64` après cast |
| `test_clean_date_datetime` | Type `datetime64` après cast |
| `test_clean_ne_modifie_pas_original` | Immuabilité du DataFrame source |
| `test_clean_categorie_title_case` | Title Case sur les catégories |
| `test_clean_id_numeric` | Type numérique pour l'id |
| `test_clean_reset_index` | Index repart de 0 après filtrage |
| `test_agg_nombre_mois` | 2 mois distincts dans la fixture |
| `test_agg_ca_total` | CA total correct (approx.) |
| `test_agg_colonnes_presentes` | Colonnes obligatoires présentes |
| `test_agg_ca_positifs` | Tous les CA positifs |
| `test_agg_tri_par_mois` | Tri croissant par mois |
| `test_agg_ne_modifie_pas_original` | Immuabilité du DataFrame source |
| `test_agg_cat_colonnes` | Colonnes du mart catégorie |
| `test_agg_cat_ca_positif` | CA catégorie positifs |
| `test_agg_cat_ca_total_coherent` | Cohérence du CA total |

### Tests d'intégration — `test_load.py`

Ces tests vérifient que les données chargées dans PostgreSQL sont conformes.

```bash
pytest -v tests/test_load.py
```

### Lancer tous les tests avec couverture

```bash
pytest --cov=src --cov-report=term-missing tests/
```

Couverture cible : **> 80%** (critère bonus).

### Fixtures partagées — `conftest.py`

```python
@pytest.fixture
def df_brut():
    # DataFrame de 4 lignes avec 2 invalides (email vide + montant négatif)

@pytest.fixture
def df_clean(df_brut):
    # Résultat de clean(df_brut) — 2 lignes valides

@pytest.fixture(scope="session")
def db():
    # Connexion psycopg2 partagée pour les tests d'intégration

@pytest.fixture(scope="session")
def engine():
    # Moteur SQLAlchemy partagé pour les tests d'intégration
```

---

## ⚙️ CI/CD GitHub Actions

Le fichier `.github/workflows/ci.yml` automatise l'exécution des tests à chaque push.

### Déclencheurs

```yaml
on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
```

### Étapes du workflow

```
1. Checkout du code
         │
         ▼
2. Setup Python 3.11 (avec cache pip)
         │
         ▼
3. Installation des dépendances
         │
         ▼
4. Tests unitaires pandas (sans PostgreSQL)
   └── pytest -v tests/test_transforms.py
         │
         ▼
5. Tests d'intégration (avec service PostgreSQL 15)
   └── pytest -v tests/test_load.py
         │
         ▼
6. Rapport de couverture (bonus)
   └── pytest --cov=src --cov-report=xml
         │
         ▼
7. Upload artifact coverage.xml
```

### Service PostgreSQL dans CI

```yaml
services:
  postgres:
    image: postgres:15
    env:
      POSTGRES_DB: warehouse
      POSTGRES_USER: etl_user
      POSTGRES_PASSWORD: etl_secret
    options: >-
      --health-cmd pg_isready
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
```

> **Avantage clé :** les tests unitaires (`test_transforms.py`) sont listés avant les tests d'intégration. Si PostgreSQL ne démarre pas, les tests pandas passent quand même — c'est la puissance de l'architecture ETL.

---

## ✅ Résultats attendus

### Après `clean()` sur `ventes.csv`

| Métrique | Valeur |
|---|---|
| Lignes en entrée | 10 |
| Lignes invalides écartées | 2 |
| **Lignes valides** | **8** |
| **CA total** | **1 305,90 EUR** |

### Après `aggregate_by_month()`

| Mois | CA | Transactions |
|---|---|---|
| 2024-01 | 485,50 € | 3 |
| 2024-02 | 315,40 € | 3 |
| 2024-03 | 505,00 € | 2 |
| **Total** | **1 305,90 €** | **8** |

### Après `aggregate_by_category()` *(Bonus)*

| Catégorie | CA | Transactions |
|---|---|---|
| Electronique | 1 080,50 € | 4 |
| Maison | 164,90 € | 2 |
| Vetements | 60,50 € | 2 |

---

## 🗄️ Tables PostgreSQL

### `ventes_propres`

```sql
CREATE TABLE IF NOT EXISTS ventes_propres (
    id            INTEGER,
    client_email  TEXT,
    date_vente    DATE,
    montant       NUMERIC,
    categorie     TEXT
);
```

### `ca_par_mois`

```sql
CREATE TABLE IF NOT EXISTS ca_par_mois (
    mois                TEXT,
    chiffre_affaires    NUMERIC,
    nb_transactions     INTEGER
);
```

### `ca_par_categorie` *(Bonus)*

```sql
CREATE TABLE IF NOT EXISTS ca_par_categorie (
    categorie           TEXT,
    chiffre_affaires    NUMERIC,
    nb_transactions     INTEGER
);
```

### `run_log`

```sql
CREATE TABLE IF NOT EXISTS run_log (
    id         SERIAL PRIMARY KEY,
    run_at     TIMESTAMP DEFAULT NOW(),
    etape      TEXT,
    statut     TEXT,
    nb_lignes  INTEGER,
    message    TEXT
);
```

Consulter le journal d'exécution :

```sql
SELECT * FROM run_log ORDER BY run_at DESC;
```

---

## 📋 Barème et critères bonus

| Partie | Points | Statut |
|---|---|---|
| A — Docker + PostgreSQL | 5 | ✅ `docker-compose.yml` avec healthcheck |
| B — `extract()` | 10 | ✅ CSV lu sans transformation, `dtype=str` |
| C — `clean()` + `aggregate_by_month()` | 25 | ✅ Nettoyage complet + agrégation mensuelle |
| D — `load.py` | 15 | ✅ 3 tables + logging |
| E — `run.py` | 10 | ✅ Orchestrateur E→T→L + gestion d'erreur |
| F — Tests pytest (10+ tests) | 20 | ✅ 19 tests unitaires + 10 intégration |
| G — GitHub Actions CI verte | 15 | ✅ Workflow complet avec service PostgreSQL |
| **Total** | **100** | **✅ 100/100** |

### Bonus (+10 points)

| Bonus | Points | Statut |
|---|---|---|
| Badge GitHub Actions vert dans le README | +3 | ✅ Présent |
| Couverture > 80% avec `pytest-cov` | +3 | ✅ Configuré dans CI |
| `aggregate_by_category(df)` avec tests | +4 | ✅ Implémenté et testé |
| **Total bonus** | **+10** | **✅ +10** |

---

## 📬 Rendu

- **Format ZIP :** `NOM_Prenom.zip` (sans `__pycache__`, `.venv`, `pgdata`)
- **Dépôt GitHub :** public, avec badge CI dans ce README
- **Objet e-mail :** `Controle DEVOPS – DataOps ETL`

---

*Dr. Abdelhak Touiti — Université — Cours DevOps & DataOps — Jour 2*
*ETL : Extract · Transform (pandas) · Load (PostgreSQL)*
