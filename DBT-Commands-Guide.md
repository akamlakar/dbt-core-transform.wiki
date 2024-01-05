## DBT Commands Guide

### Running dbt Models:

#### Run all models:
```sh
dbt run
```  
### Run a specific model inside a directory:
```sh
dbt run --model integrated.dim_product_base
```
### Run a specific model and all of its upstream models:
```sh
dbt run --model +integrated.dim_product_base
```
### Run a specific model and all of its downstream models:
```sh
dbt run --model integrated.dim_product_base+
```
### Run all models within a directory:
```sh
dbt run --model integrated.*
```
### Exclude a specific model inside a directory:
```sh
dbt run --exclude integrated.dim_product_base
```
### Run models based on Tag
```sh
dbt run --model tag:DIM
```

## Testing dbt Models:

### Run tests on all models:
```sh
dbt test
```
### Run tests on a specific model inside a directory:
```sh
dbt test --model integrated.dim_product_base
```
### Run tests on a specific model and all of its upstream models:
```sh
dbt test --model +integrated.dim_product_base
```
### Run tests on a specific model and all of its downstream models:
```sh
dbt test --model integrated.dim_product_base+
```
### Run tests on all models within a directory:
```sh
dbt test --model integrated.*
```
### Exclude tests for a specific model inside a directory:
```sh
dbt test --exclude integrated.dim_product_base
```
### Run tests based on Tag
```sh
dbt test --model tag:DIM
```