# Operations and recorded results

Verified October 5–6, 2026. The VM expires after five hours. S3 and local backups persist independently. See the [README](../README.md#cicd) for CI variables and runner requirements.

## Accessing the running services

Open the local API at http://127.0.0.1:32000/docs. With the SSH tunnels open, use the following addresses.

| Interface | Local address |
|---|---|
| VM API | http://127.0.0.1:18000/docs |
| Airflow | http://127.0.0.1:18082 |
| ClearML | http://127.0.0.1:18080 |
| Grafana | http://127.0.0.1:13000/d/ecom |
| Prometheus | http://127.0.0.1:19090 |

Use host `course-vm` in `.secrets/ssh_config`. Airflow and Grafana both use account `admin`. Their passwords are in `.secrets/airflow_admin_password` and `.secrets/grafana_password`, respectively. These files are private and excluded from Git. ClearML is accessible only over loopback or SSH.

Start the tunnels in a separate terminal with the local ports available.

```bash
ssh -F .secrets/ssh_config -N -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=15 -o ServerAliveCountMax=3 \
  -L 18000:127.0.0.1:8000 -L 18082:127.0.0.1:8082 \
  -L 13000:127.0.0.1:3000 -L 19090:127.0.0.1:9090 \
  -L 13100:127.0.0.1:3100 -L 18008:127.0.0.1:8008 \
  -L 18080:127.0.0.1:8080 -L 18081:127.0.0.1:8081 course-vm
```

After renewal, verify the SSH HostName and host key, API and Airflow HTTP health, Kubernetes readiness, and new Loki logs. [Post-expiry check](evidence/resources-20261006.json).

## Retraining and updating services

On the VM, the project is in `/home/ubuntu/ecom` and secrets are in `/home/ubuntu/ecom-secrets`. Image and model versions are recorded in `.secrets/release.env` and the [report](report.md).

Start the project's ClearML instance from the project directory on the VM.

```bash
sudo docker compose --env-file ../ecom-secrets/clearml.env \
  -f mlops/clearml/docker-compose.yaml up -d
```

Set `CLEARML_API_ACCESS_KEY` and `CLEARML_API_SECRET_KEY` in `clearml.env` to the random credentials configured on the server. Use the original values for recovery. To rerun the pipeline locally, open the tunnel and run

```bash
set -a
. .secrets/s3.env
. .secrets/clearml-sdk.env
set +a
PYTHONPATH="$PWD" uv run python -m mlops.clearml.clearml_pipeline \
  --processed-manifest Reznik_Vasilii_project/processed_data/f21822b6eef45530/manifest.json
```

Point the SDK API, web, and files endpoints at `127.0.0.1` on ports 18008, 18080, and 18081, respectively, and use the server credentials.

After changing the DAG or preprocessing code, rebuild Airflow and replace the container. Run these commands on the VM from `/home/ubuntu/ecom`.

```bash
sudo docker compose --env-file ../ecom-secrets/services.env \
  -f mlops/airflow/docker-compose.yaml build airflow
sudo docker compose --env-file ../ecom-secrets/services.env \
  -f mlops/airflow/docker-compose.yaml up -d --no-deps --force-recreate airflow
```

Keep the database and Fernet key. Routine updates avoid `down -v`. To deploy a new model, update `MODEL_VERSION` and `MODEL_MANIFEST_KEY` together, then follow the Compose deployment in the README. Previous model volumes support rollback.

## Backups

If Alloy reports `invalid character '\\x00'` from the Docker daemon, locate the damaged log with `docker inspect --format '{{.LogPath}}' ecom-api` and save a copy outside Git. Run `compose up -d --no-deps --force-recreate --wait api` with the current release environment. Leave the active Docker log and volumes intact. After recovery, run `scripts.verify_monitoring`.

The workstation holds `.artifacts/backups/airflow.sql.gz` (an Airflow `pg_dump`) and `.artifacts/backups/clearml-volumes.tar.gz` (the stopped ClearML volumes `mongo/`, `elastic/`, `redis/`, and `files/`). Both use mode 600. The gzip integrity check and restore into empty volumes on the existing VM passed. Fresh VM provisioning was outside the test. [Restore record](evidence/backup-restore.json).

The archives contain private service data. Back up `.secrets/` in private storage as well. Airflow needs the original Fernet key to decrypt its Connection. CSV files, processed data, and the model are in S3. The local Docker image archive is `.artifacts/ecom-image.tar.gz`. Git excludes these files.

To restore on a **new VM with empty volumes**, follow these steps.

1. Transfer the project, private environment files, and archives over SSH, preserving image versions.
2. Create stopped ClearML containers with `compose create`. Extract the archive into volumes `ecom-clearml_mongo`, `ecom-clearml_elastic`, `ecom-clearml_redis`, and `ecom-clearml_files`, mounted respectively at
   `/restore/mongo`, `/restore/elastic`, `/restore/redis`, `/restore/files`.
   Run `tar -xzf /backup/clearml-volumes.tar.gz -C /restore` inside the helper container. Start ClearML and verify the tasks listed in the report. The fileserver and webserver wait for the API health check to pass.
3. Start only the Airflow PostgreSQL service, wait for readiness, and import the dump with `gzip -dc airflow.sql.gz | docker compose ... exec -T postgres psql -v ON_ERROR_STOP=1 -U airflow -d airflow`. Start Airflow with its original Fernet key and verify the DAG and Connections.
4. Load the Docker image with `docker load` and start inference and monitoring as described in the README. The model-init service downloads the matching model from S3.
5. Repeat the smoke and monitoring checks. Back up existing volumes separately before restoring them. This procedure assumes empty databases.

## Dedicated CI SSH key

The `ubuntu` key was valid until November 5, 2026 at 23:59:59 Belgrade time (22:59:59 UTC). On the VM, which uses `Etc/UTC`, its entry sets `restrict,expiry-time="20261105225959"`. The VM's OpenSSH accepts system-local time without a `Z` suffix. The `restrict` option disables port, agent, and X11 forwarding, PTY allocation, and user rc files while allowing deployment commands. Login and the forwarding restriction were verified. [Test record and fingerprint](evidence/ci-ssh-key.json).

The private key is stored only in `.secrets/ci_deploy_key` and the masked, hidden, protected `SSH_PRIVATE_KEY_B64` CI variable. To revoke the key early, remove only its matching fingerprint/comment entry (`ecom-gitlab-ci-deploy`) from `~ubuntu/.ssh/authorized_keys`, then delete the GitLab variable. VM renewal does not extend key validity.

## Kubernetes

See the [Kubernetes guide](kubernetes.md) for port forwarding, addresses, Secrets, quotas, and recovery.
