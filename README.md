# kraken

Les outils communs à tous les jobs : la CI, le script qui fabrique les DAG et la config d'Airflow.
Un job n'a qu'à appeler la CI de ce dépôt ; une correction faite ici profite à tous les jobs.

## Contenu

- `.github/workflows/kraken.yml` : la CI appelée par chaque job.
  - `lint-test` : ruff et pytest.
  - `build-push` : construit l'image, et la publie sur GHCR quand on est sur `main`.
  - `deploy` : sur `main`, génère le DAG à partir du `kraken.yml` du job et le pousse dans le dépôt `deployments`.
- `scripts/render_dag.py` : transforme un `kraken.yml` en DAG Airflow. Il refuse les valeurs invalides (horaire impossible, délai hors limites…).
- `airflow/` : Airflow en local avec Docker.
  - `docker-compose.gitsync.yml` : la version actuelle (Lab 3b). Airflow lit ses DAG dans le dépôt `deployments`, récupéré toutes les 30 s par git-sync.
  - `docker-compose.yml` et `dags/kraken_bootstrap.py` : la version du Lab 3, avec un DAG écrit à la main. Gardés pour mémoire, plus utilisés.

## Lancer Airflow

```bash
cd airflow
docker compose -f docker-compose.gitsync.yml up -d --build
```

Interface sur http://localhost:8080. Pour arrêter : `docker compose -f docker-compose.gitsync.yml down`.
