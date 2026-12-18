# E-commerce purchase probability

The service estimates the probability that a visitor will purchase an item within 24 hours of viewing it. Supply the `itemid`, hour in UTC, and day of the week (0 = Monday). The response includes `purchase_probability` from `CatBoostClassifier.predict_proba` and the model version. The estimate uses item and time features and excludes personal visitor attributes.

Test AP was **0.0243904**, with a baseline of **0.0111961**. Inference, monitoring, and recovery were verified on the VM and in Kubernetes. All eight jobs succeeded in [pipeline 11202](https://mlops.gitlab.yandexcloud.net/s87443/mlops_final_project_reznik_vasilii/-/pipelines/11202).

[Results and versions](docs/report.md) · [Checklist](docs/checklist.md) · [Operations](docs/operations.md) · [Kubernetes](docs/kubernetes.md) · [Repository](docs/submission.md). See [docs/evidence](docs/evidence) for logs and screenshots. English messages in the archived logs and API responses are translations of the original records in the `RU` branch.

## Repository layout

| Directory or file | Purpose |
|---|---|
| `src/data.py`, `src/features.py` | Validation, target construction, temporal splits, shared features |
| `src/training.py` | Three CatBoost configurations, selected by validation AP |
| `src/storage.py`, `src/loaded_models.py` | S3, SHA256 verification, one-time model loading |
| `src/main.py`, `src/schema.py`, `src/v2.py` | FastAPI, legacy API and HTTP V2, logs and metrics |
| `tests/` | Isolated unit tests |
| `mlops/airflow/` | Airflow 2.11, DAG S3 → S3 |
| `mlops/clearml/` | ClearML experiments and model selection |
| `mlops/deploy/`, `mlops/grafana/` | Inference, monitoring, and dashboard |
| `mlops/deploy/k8s/`, `mlops/grafana/chart/` | Kubernetes Deployment and Service, Helm monitoring chart |
| `scripts/` | Data and model transfers, deployment from CI |

## Environment and checks

The project uses Python 3.12.13 and uv. Dependency versions are pinned in `uv.lock` and `requirements.txt`. The latter lists runtime packages. Code quality tools belong to the lockfile's `dev` group.

```bash
uv venv --python 3.12.13 .venv
uv sync --frozen
# Alternative runtime installation: uv pip install -r requirements.txt
uv run --no-sync ruff check .
uv run --no-sync black --check --workers 1 .
uv run --no-sync mypy
uv run --no-sync pytest
```

If the shared uv cache is inaccessible, set `UV_CACHE_DIR=.cache/uv`. Unit tests run independently of S3, Airflow, ClearML, and trained model files.

## Data and prediction task

The four RetailRocket source files are `events.csv`, `category_tree.csv`, `item_properties_part1.csv`, and `item_properties_part2.csv`. Preprocessing combines both item property files. Raw data is stored outside Git.

Each unique view contributes one row. Its target is 1 if the same visitor buys the same item **strictly after** the view and within 24 hours. Preprocessing excludes the last 24 hours of observations. `merge_asof` finds the next purchase without duplicating rows.

The first 20% of the time span supplies feature history. Training covers 20–60%, validation 60–80%, and test 80–100%. A 24-hour gap at the end of training and validation keeps target windows within each split. The seed is 42.

Training and the API share a snapshot frozen **before training**. Features are `views`, `purchases`, `ctr`, `hour`, `weekday`, `categoryid`, and `available`. Properties are selected by timestamp across both input files. Unknown categories and availability use -1. `ctr` measures historical purchases per view. The API returns the model's probability. The catalog is static. Items outside the snapshot are excluded from offline evaluation and return HTTP 404.

Three configurations compete on validation **Average Precision** (AP), a precision-recall metric suited to rare purchases. Only the winner is evaluated on the test set, using AP, log loss, Brier score, and calibration. The baseline is the training purchase rate.

```bash
uv run python prepare_features.py --raw /path/to/four/csv/files
uv run python train_model.py
uv run python main.py
curl -f http://127.0.0.1:32000/health
curl -f http://127.0.0.1:32000/docs
curl -f 'http://127.0.0.1:32000/predict_purchase?itemid=356475&hour=14&weekday=3'
```

## S3 and artifact provenance

Store `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `S3_BUCKET` (the assigned bucket), `S3_ENDPOINT_URL`, and `AWS_DEFAULT_REGION` in `.secrets/s3.env`. Set directory permissions to 700 and file permissions to 600. The `Reznik_Vasilii_project` prefix is **inside** the bucket.

```bash
set -a
. .secrets/s3.env
set +a
uv run python -m scripts.upload_raw /path/to/four/csv/files
uv run python prepare_features.py --raw-manifest "$RAW_MANIFEST_KEY" --upload
uv run python train_model.py --upload
```

Set `RAW_MANIFEST_KEY` to the manifest key printed by the upload. The project prefix contains
`raw_data/<version>/`, `processed_data/<version>/`, `models/<version>/`.
The manifest is published last and records SHA256 checksums, schema, parameters, provenance, and split boundaries. The processed version depends on the inputs, recipe, code, and libraries. Downloads are verified by SHA256. The API becomes ready after loading matching versions of `ranker.pkl` and the lookup table. Load pickle files only from trusted project S3 storage.

## Airflow

Airflow **2.11.0**, LocalExecutor, PostgreSQL.
Set `AIRFLOW_DB_PASSWORD`, `AIRFLOW_FERNET_KEY` (32 random bytes encoded in URL-safe base64), `AIRFLOW_WEB_SECRET`, and `GRAFANA_PASSWORD` in `.secrets/services.env`.

```bash
docker compose --env-file .secrets/services.env -f mlops/airflow/docker-compose.yaml up -d --build
docker compose --env-file .secrets/services.env -f mlops/airflow/docker-compose.yaml exec airflow airflow dags list
```

Access the UI at `127.0.0.1:8082` through an SSH tunnel to the VM. Standalone creates the admin user and stores the password inside the container at `/opt/airflow/standalone_admin_password.txt`. Reports omit the password. Configure an AWS connection named `ecom_s3` with the access key as login, the secret key as password, and a JSON extra containing `endpoint_url` and `bucket`. Fernet encrypts the secret in PostgreSQL. To use `airflow connections import`, assign the temporary file to UID 50000, set mode 600, and delete it after import.

```bash
docker compose --env-file .secrets/services.env -f mlops/airflow/docker-compose.yaml exec airflow \
  airflow dags trigger preprocessing_data --conf "{\"raw_manifest\":\"$RAW_MANIFEST_KEY\"}"
```

The DAG reads raw data from S3, validates it, calls `src.data.prepare`, and writes processed data and its manifest to S3. XCom carries the manifest key. One run can be active at a time. Identical inputs produce the same prefix.

## ClearML

Configure server addresses and SDK credentials in `~/clearml.conf` or set
`CLEARML_API_HOST`, `CLEARML_WEB_HOST`, `CLEARML_FILES_HOST`,
`CLEARML_API_ACCESS_KEY`, `CLEARML_API_SECRET_KEY`.

```bash
PYTHONPATH="$PWD" uv run python -m mlops.clearml.clearml_pipeline \
  --processed-manifest "$PROCESSED_MANIFEST_KEY"
```

Set `PROCESSED_MANIFEST_KEY` to the manifest from a successful Airflow run. Three models train on the same processed version. The winner by validation AP is evaluated on the test set and published to S3 with its lookup table and manifest. [Local mode](https://clear.ml/docs/latest/docs/references/sdk/automation_controller_pipelinedecorator/) runs steps in subprocesses and registers tasks on the server. Git repository detection is disabled. See the [operations guide](docs/operations.md) to start the project's ClearML instance.

## Docker and VM deployment

```bash
DOCKER_BUILDKIT=1 docker build -t ecom-purchase:local .
```

Set `APP_IMAGE`, `MODEL_VERSION`, `MODEL_MANIFEST_KEY`, and `S3_ENV_FILE` in `.secrets/release.env`. An absolute path is convenient for `S3_ENV_FILE`. The Grafana password is in services.env.

```bash
docker compose --env-file .secrets/services.env --env-file .secrets/release.env \
  -f mlops/deploy/docker-compose.yml up -d --wait --wait-timeout 180
curl -f http://127.0.0.1:8000/health
curl -f 'http://127.0.0.1:8000/predict_purchase?itemid=356475&hour=14&weekday=3'
```

`model-init` downloads the model to a version-specific volume. The API runs as a non-root user without S3 keys, mounts the volume read-only, and loads the model once per process. Health returns 503 until loading completes. To transfer the image without a registry, run

```bash
docker save ecom-purchase:local | gzip > .artifacts/ecom-image.tar.gz
scp .artifacts/ecom-image.tar.gz ubuntu@VM:/home/ubuntu/
ssh ubuntu@VM 'gzip -dc ~/ecom-image.tar.gz | sudo docker load'
```

Transfer `mlops/deploy`, `mlops/grafana`, and private environment files separately over SSH. Keep secrets outside the release directory. To roll back, select the previous `APP_IMAGE` and `MODEL_VERSION` pair with its manifest and rerun `compose up`. The course VM expires after five hours. Renew resources in the course simulator.

## Monitoring and failure checks

`/metrics` exports request counts by status, latency, the score distribution, and readiness. Prometheus scrapes the API every 10 seconds. Grafana uses the `ecom` dashboard. Alloy forwards `ecom-api` stdout/stderr to Loki, including item ID, probability, and model version for predictions, and type and status for errors. Metric labels exclude item IDs.

Grafana (3000), Prometheus (9090), and Loki (3100) bind to the VM loopback interface. Access them through SSH with `-L`. The Grafana password is stored in a private environment file. Prometheus alerts on 30 seconds of downtime, a 5xx rate above 5% for one minute, or p95 latency above one second for two minutes. These operational thresholds track service health. External notifications are disabled.

```bash
curl -i 'http://127.0.0.1:8000/predict_purchase?itemid=-1&hour=14&weekday=3' # 422
curl -i 'http://127.0.0.1:8000/predict_purchase?itemid=999999999&hour=14&weekday=3' # 404
curl -f http://127.0.0.1:8000/metrics
```

For end-to-end checks, open the SSH tunnels described in the operations guide and run

```bash
uv run python -m scripts.smoke --url http://127.0.0.1:32000
uv run python -m scripts.smoke --url http://127.0.0.1:18000 --output docs/evidence/vm-api.json
uv run python -m scripts.verify_monitoring --password-file .secrets/grafana_password
# Temporarily stop the VM API. The finally block restarts it.
uv run python -m scripts.check_alert
```

The monitoring check generates 120 predictions and verifies metrics and logs. Using host `course-vm` in `.secrets/ssh_config`, `check_alert` stops the API, waits for the alert to fire, restarts the API, then verifies HTTP 200 and alert resolution. The check preserves volumes and avoids `down -v`. **Measuring online AP or Brier score requires actual purchase outcomes.** The score distribution alone cannot measure accuracy. The manifest records offline quality.

To test alert rules with synthetic time series, run

```bash
docker run --rm --entrypoint promtool -v "$PWD/mlops/deploy:/checks:ro" \
  -w /checks prom/prometheus:v3.5.0 test rules alerts-test.yml
```

## CI/CD

The eight jobs span `lint`, `formating`, `test`, `build`, `save`, and `deploy`, and include `test_alerts` and `deploy_k8s`. Black runs with `--check`. Rootless BuildKit publishes `build-<pipeline-id>` to the registry and passes the digest in `build-metadata.json`. In `save`, Skopeo tags that image with the commit SHA using `--preserve-digests`. Manual deployment on the default branch uses the immutable digest and selected model version. Images, datasets, and models are stored outside Git.

Set these masked/hidden GitLab variables: `SSH_PRIVATE_KEY_B64`, `SSH_KNOWN_HOSTS_B64` (verified host key), `AWS_ACCESS_KEY_ID`, and
`AWS_SECRET_ACCESS_KEY`.
Base64 allows masking multiline values. Also set `S3_BUCKET`, `DEPLOY_USER`, `DEPLOY_HOST`, `MODEL_VERSION`, and `MODEL_MANIFEST_KEY`. Protect the default branch to use protected variables. GitLab supplies registry credentials to `save`. The VM needs `~/ecom-secrets/s3.env` and `~/ecom-secrets/monitoring.env` (with `GRAFANA_PASSWORD`). Deployment passes `CI_REGISTRY_PASSWORD` through SSH stdin and removes the temporary Docker configuration afterward. S3 initialization on the VM uses a private environment file.

The runner requires the `k8s` tag. DinD is unavailable. CI builds with [rootless BuildKit](https://docs.gitlab.com/ci/docker/using_buildkit/). The project registry mirrors Dockerfile frontend 1.7 and Python 3.12.13-slim-bookworm for `linux/amd64` in `build-deps/dockerfile` and `build-deps/python`. CI pins `BUILD_FRONTEND_IMAGE` and `BUILD_PYTHON_IMAGE` by digest to avoid pulling these images from Docker Hub during the build. To use another registry, mirror the same images and set their digests in `.gitlab-ci.yml`. Local builds use Docker Hub by default. Override the base with `--build-arg PYTHON_IMAGE=<image@digest>`.
Build the CI tools (uv, SSH, Skopeo, jq, kubectl, Helm) with `docker build -f mlops/ci/Dockerfile -t <registry>/build-deps/ci-tools:<version> .`. After `docker push`, pin `CI_TOOLS_IMAGE` in `.gitlab-ci.yml` to the new digest. The image build verifies kubectl and Helm by SHA256 so deployment can use the bundled tools. Kubernetes also requires protected variables `KUBE_CONFIG_B64`, `KUBE_NAMESPACE`, and `GRAFANA_PASSWORD`. Mask and hide the kubeconfig and password.
