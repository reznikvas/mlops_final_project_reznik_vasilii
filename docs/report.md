# Verification results, October 6, 2026

Verification covered raw data in S3, Airflow preprocessing, processed data in S3, ClearML training, model publication to S3, inference on the VM and Kubernetes, monitoring, and recovery.
[Pipeline 11202](https://mlops.gitlab.yandexcloud.net/s87443/mlops_final_project_reznik_vasilii/-/pipelines/11202):
All eight jobs succeeded. The VM and Kubernetes used the same image and model pair. The [checklist](checklist.md) links each requirement to its verification record.

## Final versions

The following keys are under `Reznik_Vasilii_project` in the assigned bucket. The bucket name is stored in the private `.secrets/s3.env` file.

| Artifact | Key or version |
|---|---|
| Raw | `raw_data/f4004d11b391910d/manifest.json` |
| Processed | `processed_data/f21822b6eef45530/manifest.json` |
| Model and lookup table | `models/f21822b6eef45530-9b2c1d2a64cd/manifest.json` |
| Final ClearML controller | `2ae6bc87719e4e62a57f6584a0484fdc` |
| Final Airflow runs | `ecom-final-20261005`, `ecom-final-replay-20261005` |
| Original local image | `ecom-purchase:local`, compared in `evidence/image-transfer.json` |
| GitLab CI image deployed on the VM and Kubernetes | Digest `sha256:09299a8ddb1307c0249f3095c1d71de63f0a9bf73df21b7b391649984fe56a28`, recorded in `evidence/registry-image.json` |

## Data and model quality

Verification covered all four complete CSV files. The two property files contain 20,275,902 rows in total. Removing 460 exact duplicates left 2,755,641 events. The tree contains 1,669 categories. The historical catalog contains 382,599 items. Preprocessing excluded 173,282 views of items unknown at the snapshot date. Training used all eligible rows.

| Split | Views | Purchases | Purchase rate |
|---|---:|---:|---:|
| Train | 1,029,905 | 14,100 | 0.013691 |
| Validation | 460,232 | 5,463 | 0.011870 |
| Test | 404,873 | 4,533 | 0.011196 |

The winning model achieved validation Average Precision of **0.0293304**. The [model manifest](evidence/model-manifest.json) records the parameters for all three models, seed, library versions, and checksums.

| Test metric | Model | Constant baseline |
|---|---:|---:|
| Average Precision | 0.0243904 | 0.0111961 |
| Log loss | 0.0594907 | 0.0616738 |
| Brier | 0.0110212 | 0.0110770 |

The baseline uses the training purchase rate. The model improves on the baseline, although its absolute AP remains low. In the upper calibration bins, the model overestimates purchase probability. The test set was reserved for final evaluation, including the [precision-recall and calibration curves](https://github.com/reznikvas/mlops_final_project_reznik_vasilii/blob/91a81f8c003e6302b1fc0f2a036813dbd5acda4d/docs/evidence/offline-quality.png).

The model uses a fixed historical catalog without personalization. This keeps training and serving consistent and prevents future information from entering features. The 2015 data, unknown items, and aging snapshot limit applicability to current traffic. Measuring quality on live traffic requires observed outcomes in addition to score monitoring.

## Additional results

- All 29 unit tests and the ruff, black, and mypy checks passed. Starlette/AnyIO emitted an upstream DeprecationWarning. [CI results](evidence/ci-tests.json).
- The prediction for `356475,14,3` was **0.014421234235027114**. Eleven V2 HTTP scenarios ran in each environment: [workstation](evidence/local-v2.json), [VM](evidence/vm-v2.json),
  [Kubernetes](evidence/k8s-api.json).
- Airflow and ClearML were restored into empty volumes on the existing VM. Verification covered five DAG runs, 12 completed tasks, the Fernet-encrypted Connection, and SHA256 checksums for four artifacts. Temporary containers and volumes were removed. [Restore record](evidence/backup-restore.json).

## Limitations

- The fixed 2015 catalog lacks personalization. Unknown items return 404. Online quality measurement requires actual purchase outcomes.
- Kubernetes uses one replica, Recreate updates with downtime, and port forwarding. The deployment lacks high availability, public ingress, TLS, API authentication, and a production SLA.
- Alerts appear in Prometheus and Grafana. External notifications are disabled.
- The VM expires after five hours. Backups are stored off the VM. Restoration was verified on the existing VM. Provisioning a new VM was outside the test.

See the [operations guide](operations.md) for access, updates, and recovery.
