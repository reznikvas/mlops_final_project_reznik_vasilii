# Assignment checklist

Verified October 5–6, 2026. OK indicates a passing check. [Metrics and versions](report.md).

| Requirement | File or action | Verification and result |
|---|---|---|
| uv and dependencies | pyproject.toml, uv.lock, requirements.txt | OK: Python 3.12.13, uv sync --frozen |
| Original preprocessing and training | Separate copy of the original scripts | OK: [original-baseline.json](evidence/original-baseline.json) |
| Code quality | ruff, black --check, mypy, pytest | OK: 29 tests, 29 type-checked Python files. [Logs](evidence/) |
| API :32000 | src/main.py, src/schema.py | OK: health, docs, predict, 404, 422; [HTTP](evidence/local-api.json), [purchase probability API screenshot](https://github.com/reznikvas/mlops_final_project_reznik_vasilii/blob/91a81f8c003e6302b1fc0f2a036813dbd5acda4d/docs/evidence/api.png) |
| Missing model or damaged artifact | tests/test_main.py, tests/test_storage.py | OK: HTTP 503, SHA256 and version checks |
| Full dataset, features available at prediction time | src/data.py, src/features.py | OK: four CSV files, 20,275,902 property rows. [Manifest](evidence/processed-manifest.json) |
| All CSV and Parquet inputs and outputs in S3 | scripts/upload_raw.py, src/storage.py | OK: raw, intermediate, and final processed versions |
| Reproducibility | Stable order, seed, versions, SHA256 | OK: local and Airflow Parquet files were byte-identical, including on DAG replay. [Verification](evidence/reproducibility.json) |
| Airflow S3 → S3 | mlops/airflow/ | OK: successful DAG runs. [Run list](evidence/airflow-runs.json), [screenshot](evidence/airflow.png) |
| ClearML and model selection | mlops/clearml/clearml_pipeline.py | OK: two pipelines, 12 completed tasks. [Statuses](evidence/clearml-tasks.json), [screenshot](evidence/clearml.png) |
| Model in S3, test set reserved for evaluation | src/training.py | OK: [manifest](evidence/model-manifest.json), [PR curve and calibration](https://github.com/reznikvas/mlops_final_project_reznik_vasilii/blob/91a81f8c003e6302b1fc0f2a036813dbd5acda4d/docs/evidence/offline-quality.png) |
| Docker image transfer over SSH | Dockerfile, mlops/deploy/docker-compose.yml | OK: matching archive, rootfs, and runtime configuration. [Comparison](evidence/image-transfer.json) |
| API on port 8000, separate model from S3 | model-init, VM API | OK: [download](evidence/model-init.txt), [HTTP](evidence/vm-api.json), [external request](evidence/vm-direct-api.json) |
| Restart and recovery | scripts/check_alert.py | OK: stop, restart, health=200, same model |
| Prometheus, Grafana, Loki | mlops/deploy/, mlops/grafana/ | OK: live series, predictions in Loki, eight panels. [Verification](evidence/monitoring.json), [dashboard](https://github.com/reznikvas/mlops_final_project_reznik_vasilii/blob/91a81f8c003e6302b1fc0f2a036813dbd5acda4d/docs/evidence/grafana.png) |
| Alerts | alerts.yml, scripts/check_alert.py | OK: EcomUnavailable fired and resolved. [Log](evidence/alert-recovery.json) |
| GitLab CI/CD | .gitlab-ci.yml | OK: all eight jobs in pipeline 11202 succeeded, including deploy 66164 and deploy_k8s 66165. [Statuses](evidence/gitlab-ci.json), [screenshot](https://github.com/reznikvas/mlops_final_project_reznik_vasilii/blob/91a81f8c003e6302b1fc0f2a036813dbd5acda4d/docs/evidence/gitlab-ci.png) |
| Runner and registry | Rootless BuildKit, Skopeo | OK: runner tagged k8s, image published and pulled on the VM by [digest](evidence/registry-image.json) |
| Documentation | README.md, docs/ | Instructions, limitations, JSON records, logs, and screenshots |
| Secrets outside Git | .gitignore, private .secrets/ | OK: audit found no known secrets or broken documentation links. [Audit](evidence/publication-audit-20261006.json) |
| Persistence beyond VM expiry | S3, .artifacts/backups/ | OK: fresh isolated volumes, five DAG runs, 12 tasks, Fernet, artifact SHA256 checks. [Restore](evidence/backup-restore.json) |
| Kubernetes | mlops/deploy/k8s/ | OK: native Deployment/Service, S3 initialization, V2 GET/POST, health. [Resources](evidence/k8s-resources.json), [HTTP](evidence/k8s-api.json), [port 8080](evidence/k8s-port8080.json), [V2 API screenshot](https://github.com/reznikvas/mlops_final_project_reznik_vasilii/blob/91a81f8c003e6302b1fc0f2a036813dbd5acda4d/docs/evidence/k8s-api.png) |
| Kubernetes monitoring | mlops/grafana/chart/ | OK: Helm, Prometheus/Grafana/Loki/Alloy. [Verification](evidence/k8s-monitoring.json), [dashboard](https://github.com/reznikvas/mlops_final_project_reznik_vasilii/blob/91a81f8c003e6302b1fc0f2a036813dbd5acda4d/docs/evidence/k8s-grafana.png) |
| Kubernetes recovery | scripts/check_k8s_alert.py | OK: alert fired, replacement Pod repeated S3 initialization, alert resolved. [Log](evidence/k8s-recovery.json) |
| 5xx, latency, and availability rules | mlops/deploy/alerts-test.yml | OK: promtool verified firing and resolution on synthetic series in CI test_alerts. [Log](evidence/alert-rules-tests.txt) |

See also [CI SSH key restrictions](evidence/ci-ssh-key.json) and [Airflow and log recovery after VM expiry](evidence/recovery-after-renewal.json).
