## Python Virtual Environment Setup:

Before you proceed, set up a Python virtual environment:
- Navigate to the project root directory.
- Run `python -m venv dbt-venv` to create a new virtual environment.
- Activate the virtual environment with `source dbt-venv/bin/activate` (Linux/macOS) or `dbt-venv\Scripts\activate` (Windows).
- Install the required packages with `pip install -r requirements.txt`.

## Setup:

1. **Data Ingestion from Kaggle**:
    - Download data from the URL mentioned in the `data/data_source.txt` file.
    - CSV files will be stored in the `data` directory.

2. **Database Setup with Docker**:
    - Run `docker-compose up -d` to start the Postgres and pgAdmin containers.
    - Access pgAdmin at `http://localhost:8088` using credentials: `admin@domain.com` / `admin`.
    - Connect pgAdmin to the Postgres instance using credentials: `user` / `password` and host `postgres`.

3. **Database Ingestion**:
    - Use the DDLs found in the `Ingestion/ddls` directory to create the necessary tables in the `raw` schema of the PostgreSQL database.
    - Ingest CSV files from the `data` directory into the corresponding tables.

4. **DBT Transformation**:
    - Navigate to the `dbt_transform` directory.
    - Ensure dbt is installed and run `dbt deps` to install any dbt packages.
    - Run `dbt run` to execute the dbt models.
    - (Optional) Run `dbt test` to execute tests on the dbt models.

5. **DBT Documentation**:
    - In the `dbt_transform` directory, run `dbt docs generate` to build the documentation site.
    - After generating, run `dbt docs serve` to start a local server.
    - Open a web browser and navigate to the URL provided (usually `http://localhost:8080`) to view the dbt documentation, including model lineage (as below), column descriptions, and more.

    ![lineage](https://github.com/akamlakar/dbt-core-transform/blob/main/lineage.png)

6. **Exploration**:
    - Use pgAdmin or any SQL client to query and explore the transformed data in Postgres.