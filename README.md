# MLOps Pipeline for CMOS VOC Gas-Sensor Data

An end-to-end, reproducible ML pipeline that turns raw CMOS volatile-organic-compound (VOC) sensor recordings into served predictions. It detects whether a sample is a gas **mixture**, and if not, estimates **which single gas** it is (toluene or 2-butanone). Built for the AMI research group at Saxion (OBSeRVeD project) as the DataOps specialisation project of the MSc ICT Software Engineering programme (2026).

## Pipeline

A 7-step Apache Airflow DAG (`dags/gas_sensor_ml_pipeline_dag.py`), also reproducible with DVC (`dvc.yaml`):

1. **Ingest** raw sensor files into a standardised schema, with data-quality audits (timestamp gaps, dead pixels, baseline drift).
2. **Feature engineering**: windowing, wavelet denoising, peak and event detection, and statistical, shape and temporal features.
3. **Train stage 1**: mixture vs single-gas classifier.
4. **Prepare stage 2**: single-gas subset.
5. **Train stage 2**: single-gas probability model, tuned with GridSearchCV.
6. **Evaluate** both stages on held-out data.
7. **Batch prediction**.

Models are compared with **StratifiedGroupKFold** grouped by experiment run, so windows from one run never leak between train and test. The candidates are logistic regression, SVM, random forest, gradient boosting and an MLP variant. Runs, metrics and model bundles are tracked in the **MLflow** tracking server and **model registry**. Predictions are served by a **FastAPI** inference API.

## Results (held-out data)

| Model | Accuracy | F1 |
| --- | --- | --- |
| Stage 1: mixture detector (2,025 windows) | 97.1% | 0.90 |
| Stage 2: single-gas probability (tuned gradient boosting) | 76.1% | 0.86 |

## Tech stack

Python · pandas · NumPy · SciPy · PyWavelets · scikit-learn · Apache Airflow · DVC · MLflow · FastAPI · Pydantic · Docker · GitLab CI (ruff, pytest, DAG validation) · AWS ECS task definition

## Repository layout

```
dags/        Airflow DAG
pipelines/   one flow per pipeline stage + run_pipeline.py
src/         ingestion, preprocessing, features, models, evaluation, utilities
api/         FastAPI inference service
configs/     pipeline, training, inference and storage configuration
notebooks/   CRISP-DM exploration and modelling notebooks
docker/      Airflow and platform compose files
deploy/aws/  ECS task definition template
tests/       pytest suite
docs/        setup guide, final report, literature review
```

## Run it

See [docs/SETUP.md](docs/SETUP.md). In short: `pip install -r requirements.txt`, `copy .env.example .env`, `make platform-up`, `make pipeline-run`.

**Data:** the raw sensor recordings belong to the research client and are not included. The DVC pointer files (`data/*.dvc`) and `data/raw_manifest.csv` show the expected layout.

## Team

Adityanand Singh (Scrum Master and developer) · Faezeh Kianimoravej · Sepideh Qorbani
