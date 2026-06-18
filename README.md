# E-commerce Analytics Portfolio

Pipeline data de bout en bout sur le dataset Olist (e-commerce brésilien).

## Architecture cible
CSV (Olist) → BigQuery (raw) → dbt (staging/marts) → Dagster (orchestration) → Qlik Cloud (restitution)

## Statut
- [x] Données brutes chargées dans BigQuery
- [ ] Modélisation dbt
- [ ] Ingestion automatisée (Airbyte)
- [ ] Orchestration (Dagster)
- [ ] CI/CD (GitHub Actions)
- [ ] Dashboard Qlik