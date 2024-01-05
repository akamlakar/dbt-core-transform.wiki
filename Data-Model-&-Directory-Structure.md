## Data Model

![Data Model](https://github.com/akamlakar/dbt_core_transform/blob/main//er-diagram.png)

## Directory Structure:

```
├── data: Contains source data files and data source URLs
├── dbt_transform: Houses dbt-related configurations, models, tests, and more
│   ├── analyses: Contains analytical SQL queries for ad-hoc analysis.
│   ├── dbt_packages: Dbt's package dependencies for the project.
│   ├── logs: Stores log files generated during dbt runs.
│   ├── macros: Contains custom dbt macro definitions.
│   ├── models: Contains the main SQL models that define transformations.
│   ├── seeds: Holds seed files, which allow you to load static data into your warehouse.
│   ├── snapshots: Manages changes in your data over time.
│   ├── target: Stores compiled SQL code and other artifacts from dbt runs.
│   └── tests: Stores test definitions for dbt models.
├── Ingestion: Contains SQL scripts for data ingestion.
└── docker-compose.yml: Docker compose file for setting up Postgres and pgAdmin
```