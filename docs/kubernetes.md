# Kubernetes inference and monitoring

The project uses a native Deployment and Service. The assignment also allows KServe. Both Kubernetes and VM deployments use the same model and processed data version.

## Components

- In `mlops/deploy/k8s/deployment.yml`, the init container downloads the model and lookup table from S3 and checks their SHA256 and version. The API reads the shared `emptyDir` without access to S3 credentials.
- `service.yml` exposes ClusterIP `ecom:8000`. Use port forwarding for external access.
- `mlops/grafana/chart` deploys Prometheus, Loki, Grafana, and Alloy without CRDs or cluster-wide RBAC.
- `scripts/deploy_k8s.py` validates the digest, applies Secrets and manifests, waits for rollout, runs Helm, and performs a V2 smoke test.

Containers run as non-root with privilege escalation disabled. Only Alloy receives a ServiceAccount token and Role for reading Pods and logs in its namespace to collect API logs. Only the init container receives the `ecom-s3` Secret. Grafana receives `ecom-grafana`.

The namespace allows requests of 500m CPU and 4Gi and limits of 2 CPUs and 8Gi. The workloads request 300m and 1664Mi and have limits of 1700m and 3328Mi. Three PVCs use 4Gi of the 5Gi allowance. Prometheus retains up to 24 hours or 700MB. The single replica incurs downtime during Recreate updates. Access uses port forwarding because NodePort and LoadBalancer are prohibited.

## Local deployment

Use `.secrets/kubeconfig` with mode 600 and access to the assigned namespace. The installer verifies SHA256 for kubectl 1.32.1 (matching server 1.32.1) and Helm 3.18.6.

```bash
sh scripts/install_k8s_tools.sh
export PATH="$PWD/.artifacts/bin:$PATH"
export KUBECONFIG="$PWD/.secrets/kubeconfig"
export KUBE_NAMESPACE="$(kubectl config view --minify -o 'jsonpath={.contexts[0].context.namespace}')"
set -a
. .secrets/s3.env
. .secrets/release.env
set +a
export GRAFANA_PASSWORD="$(cat .secrets/grafana_password)"
uv run --no-sync python -m scripts.deploy_k8s
unset GRAFANA_PASSWORD
```

Set `APP_IMAGE` to the digest of the V2 image. Select the model with `MODEL_VERSION` and `MODEL_MANIFEST_KEY`. The manual `deploy_k8s` job takes the digest from `save`, rolls out the deployment, and runs HTTP checks. See the [CI variable list](../README.md#cicd).

## API V2

```bash
kubectl port-forward service/ecom 8080:8000
```

If port 8080 is busy, use `28000:8000` and adjust the URL. A request on port 8080 was verified in an isolated Docker network namespace. [Test record](evidence/k8s-port8080.json).

In a separate terminal, run

```bash
curl -f http://127.0.0.1:8080/v2/health/live
curl -f http://127.0.0.1:8080/v2/health/ready
curl -f http://127.0.0.1:8080/v2/models/ecom/ready
curl -f http://127.0.0.1:8080/v2/models/ecom
curl -f http://127.0.0.1:8080/v2/models/ecom/infer
curl -f http://127.0.0.1:8080/v2/models/ecom/infer \
  -H 'Content-Type: application/json' \
  -d '{"id":"example","inputs":[{"name":"features","datatype":"INT64","shape":[1,3],"data":[356475,14,3]}]}'
uv run --no-sync python -m scripts.smoke_v2 --url http://127.0.0.1:8080 \
  --output docs/evidence/k8s-api.json
```

Supply one INT64 tensor named `features` with shape `[N,3]`, where 1 ≤ N ≤ 256. Each row contains `itemid, hour UTC, weekday`. The response returns `purchase_probability` as FP64 with shape `[N,1]` and echoes the supplied `id`. Validation covers shape, length, types, ranges, and model name. Errors include an `error` field and return 400 for invalid input, 404 for an unknown model or item, or 503 if the model is unavailable.

[HTTP V2](https://kserve.github.io/website/docs/concepts/architecture/data-plane/v2-protocol)
uses POST. The assignment example adds GET with defaults `356475,14,3` or query parameters `itemid`, `hour`, and `weekday`. Both methods call the same model. The service supports health, metadata, and inference for one model version. Support excludes gRPC, binary payloads, and version selection in the URL. The existing `/predict_purchase`, `/health`, `/docs`, and `/metrics` endpoints are available.

## Monitoring

Run each command in a separate terminal with the same kubeconfig and namespace.

```bash
kubectl port-forward service/ecom-monitoring-prometheus 29090:9090
kubectl port-forward service/ecom-monitoring-loki 23100:3100
kubectl port-forward service/ecom-monitoring-grafana 23000:3000
```

```bash
uv run --no-sync python -m scripts.verify_monitoring \
  --api http://127.0.0.1:8080 --prometheus http://127.0.0.1:29090 \
  --loki http://127.0.0.1:23100 --grafana http://127.0.0.1:23000 \
  --password-file .secrets/grafana_password --output docs/evidence/k8s-monitoring.json
```

Open `http://127.0.0.1:23000/d/ecom` using the password in `.secrets/grafana_password`. The dashboard, alert, and Loki configurations are copied from the VM deployment to `mlops/grafana/chart/files`. CI job `test_alerts` checks that the copies match.

The alert check scales to zero, waits for `EcomUnavailable` to fire, scales back to one, and verifies readiness and resolution. After Pod replacement, restart the API port-forward and repeat the smoke test. PVCs persist.

```bash
uv run --no-sync python -m scripts.check_k8s_alert
```

The `test_alerts` job also checks downtime, 5xx, and p95 with `promtool`. The namespace has a limited lifetime. See the [report](report.md#limitations) for model quality and verification limits.
