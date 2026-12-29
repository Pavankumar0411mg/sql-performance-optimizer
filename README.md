# Intelligent SQL Query Optimizer

Machine Learning-Based SQL Performance Prediction and Optimization Using PostgreSQL.

This project analyzes PostgreSQL `SELECT` queries, extracts estimated execution-plan features, predicts execution time from benchmark data, and provides explainable optimization recommendations. PostgreSQL's native optimizer remains unchanged; the application observes plans and recommends possible improvements.

## Current implementation

- PostgreSQL ecommerce schema with customers, products, orders, and order items.
- SQLGlot-based structural query analysis.
- PostgreSQL `EXPLAIN (FORMAT JSON)` plan extraction.
- Controlled read-only benchmark collection using `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)`.
- Decision Tree, Random Forest, and Gradient Boosting regression models.
- Leakage-safe feature preparation and query-template grouping.
- Rule-based index and SQL review recommendations.
- Conservative SQL rewrite candidates for explicit projections and OR-to-IN predicates.
- ML ranking of generated candidates using fresh PostgreSQL estimated plans.
- Read-only before-and-after benchmarking with result-equivalence validation.
- Streamlit dashboard with Plotly charts.
- Automated tests for all implemented modules.

## Quick start on Windows PowerShell

From `D:\ecommerce`:

```powershell
.\venv\Scripts\Activate.ps1
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

Configure the PostgreSQL password in the existing `.env` file:

```text
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ecommerce
DB_USER=postgres
DB_PASSWORD=your_password
```

Initialize and verify the database:

```powershell
.\venv\Scripts\python.exe -m database.seed_data
.\venv\Scripts\python.exe -m database.verify
```

Collect controlled benchmark data and train the model:

```powershell
.\venv\Scripts\python.exe -m experiments.benchmark --repetitions 5
.\venv\Scripts\python.exe -m machine_learning.train_model
```

Start the dashboard:

```powershell
.\venv\Scripts\streamlit.exe run dashboard\app.py
```

Open `http://localhost:8501`.

In **SQL Query Analyzer**, analyze a `SELECT` to see generated alternatives. You
can rank them with the trained model, or run a read-only before-and-after
benchmark. A benchmark reports median execution times, percentage improvement,
and whether both queries returned the same columns and rows. The application
never creates indexes or applies a rewrite automatically.

Run tests:

```powershell
.\venv\Scripts\python.exe -m pytest -p no:cacheprovider tests -q
```

The latest validation completed with 24 passing tests.

## Documentation

- [Complete technical documentation](docs/PROJECT_DOCUMENTATION.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Database documentation](docs/DATABASE_DOCUMENTATION.md)
- [Machine-learning documentation](docs/MACHINE_LEARNING_DOCUMENTATION.md)
- [User guide](docs/USER_GUIDE.md)
- [Testing documentation](docs/TESTING_DOCUMENTATION.md)
- [Future scope](docs/FUTURE_SCOPE.md)

## Important limitations

The current real benchmark dataset contains 72 records from 18 query templates on the development database. The resulting model is an initial research baseline, not a production-quality performance predictor. Recommendations are advisory, and the dashboard does not automatically create indexes or rewrite SQL.       
