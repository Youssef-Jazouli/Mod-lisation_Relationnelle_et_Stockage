# 🏦 FinanceCore — Ingénierie des Données Bancaires

A complete **banking data engineering pipeline** built with Python, pandas, SQLAlchemy, and PostgreSQL. The project ingests raw transaction CSV data, normalizes it into a **3NF relational schema**, and exposes SQL views for KPI analysis and anomaly detection.

---

## 📁 Project Structure

```
financecore/
├── main.ipynb              # Main Jupyter notebook (ETL pipeline)
├── financecore_clean.csv   # Cleaned source data (transactions)
├── .env                    # Environment variables (DB credentials)
└── README.md
```

---

## ⚙️ Requirements

- Python 3.10+
- PostgreSQL (running instance)
- Dependencies:

```bash
pip install pandas sqlalchemy psycopg2-binary python-dotenv
```

---

## 🔐 Environment Variables

Create a `.env` file at the project root:

```env
DB_USER=your_user
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=5432
DB_NAME=financecore
```

---

## 🗄️ Relational Schema (3NF)

The database is normalized into the following tables:

| Table         | Description                                      |
|---------------|--------------------------------------------------|
| `Segment`     | Client segments (e.g. Premium, Standard)         |
| `Client`      | Client records with credit score & segment       |
| `Agence`      | Bank branches                                    |
| `Produit`     | Banking products                                 |
| `Categorie`   | Transaction categories                           |
| `Devise`      | Currencies with EUR exchange rates               |
| `Compte`      | Accounts linking clients, branches, and products |
| `Transaction` | Fact table — all financial transactions          |

### SQL Views

| View                      | Description                                              |
|---------------------------|----------------------------------------------------------|
| `vue_transactions_details`| Joins transactions with client, branch, and product info |
| `vue_kpi_agence_mois`     | Monthly KPIs per branch (count & total EUR volume)       |

---

## 🚀 Pipeline Steps

### Step 1 — Connect to PostgreSQL
Loads credentials from `.env` and creates a SQLAlchemy engine.

### Step 2 — Create Schema
Drops and recreates all tables and views with full referential integrity (foreign keys, constraints, cascades).

### Step 3 — Load CSV
Reads `financecore_clean.csv` into a pandas DataFrame.

### Step 4 — Insert Dimensions & Accounts
Inserts dimension tables (Segment, Agence, Produit, Categorie, Devise, Client) using **upsert with conflict handling** (`ON CONFLICT DO NOTHING`), then resolves surrogate keys to build and insert the `Compte` table.

### Step 5 — Load Transactions (Fact Table)
Maps each transaction row to its `compte_id` by joining on `(client_id, agence_id, produit_id)`, then inserts into the `Transaction` table.

### Step 6 — Integrity Check
Validates that the total number of inserted transactions matches the source CSV row count.

```
Total Clients      : 150
Total Comptes      : 1012
Total Transactions : 2000
✅ Intégrité validée : Toutes les transactions ont été insérées.
```

### Step 7 — Advanced SQL Analytics
Runs anomaly rate analysis by risk category:

| categorie_risque | total_transactions | nb_anomalies | taux_anomalie_pct |
|------------------|--------------------|--------------|-------------------|
| High             | 392                | 223          | 56.89%            |
| Low              | 479                | 27           | 5.64%             |
| Medium           | 1129               | 63           | 5.58%             |

> ⚠️ High-risk accounts show an anomaly rate nearly **10× higher** than Low and Medium risk categories.

---

## 🔑 Key Design Decisions

- **3NF normalization** avoids redundancy and ensures data consistency across all dimensions.
- **`ON CONFLICT DO NOTHING`** makes the ETL idempotent — safe to re-run without duplicating data.
- **Surrogate key resolution** (e.g. `segment_id`, `agence_id`) is performed in-memory with pandas merges before insertion, avoiding expensive DB round-trips.
- **Views** encapsulate complex joins for reporting without duplicating logic.

---

## 📊 Use Cases

- Branch-level monthly performance dashboards (`vue_kpi_agence_mois`)
- Transaction-level audit trails (`vue_transactions_details`)
- Fraud / anomaly detection by risk category
- Credit scoring analysis by client segment

---

## 📝 License

Internal project — FinanceCore Data Engineering Team.
