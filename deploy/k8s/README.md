# Kubernetes deployment

The Kustomize production overlay deploys the web app, API server, and a
persistent single-node Redis instance:

```sh
kubectl apply -k deploy/k8s/overlays/production
```

Before applying it, update `overlays/production/ingress-patch.yaml` with your
public hostname and configure the TLS issuer annotation in `base/ingress.yaml`
for the cert-manager `ClusterIssuer` installed in your cluster. The overlay
expects an NGINX Ingress controller. DNS for the hostname must point to that
controller.

Build and publish the web and server images as
`ghcr.io/devniola/prism-web:0.1.0` and
`ghcr.io/devniola/prism-server:0.1.0`, or change the image names and tags in the
production overlay to match your registry. Ensure the server image includes
the app's compiled `dist/index.js` and its production Node dependencies.

Set the optional AI provider key in `base/secret.yaml` before applying, or
replace the Secret through your cluster's secret-management tooling. The
included value is empty and enables deployments that do not use AI features.
Redis data is stored in an 8 GiB persistent volume; the cluster must provide a
default StorageClass or the claim must be configured with a `storageClassName`.

## Staging rollout

Build and publish a server image that includes `/v1/health/ready` and `/metrics`.
Update the staging image tag to that immutable build before applying the
overlay.

```sh
kubectl apply -k deploy/k8s/overlays/staging
kubectl -n prism-staging rollout status deployment/prism-server --timeout=10m
```

Staging adds one replacement pod at a time and keeps both existing replicas
available until a replacement has been ready for 30 seconds. Each replacement
checks dependency readiness and the Prometheus uptime sample through localhost.
A rollout that stops making progress is marked failed after 10 minutes. Use
`kubectl -n prism-staging rollout undo deployment/prism-server` to restore the
previous revision if needed.

## Dev overlay (local cluster)

The dev overlay at `overlays/dev/` provides a cheap cluster profile for local development against kind or minikube.

**Prerequisites**
- [kind](https://kind.sigs.k8s.io/) or [minikube](https://minikube.sigs.k8s.io/)
- `kubectl` ≥ 1.27
- `kustomize` ≥ 5 (or `kubectl` with built-in kustomize support)

**Apply the dev overlay**

```sh
# Create a local cluster if you don't have one:
kind create cluster --name prism-dev
# or: minikube start --profile prism-dev

make k8s-dev-up
```

**Tear it down**

```sh
make k8s-dev-down
```

**What the dev overlay changes from base**

| Setting | Base / Production | Dev |
|---------|------------------|-----|
| Replicas (server + web) | 2–3 | 1 each |
| Server CPU request | 250 m | 50 m |
| Server memory request | 256 Mi | 128 Mi |
| Redis persistence | AOF on PVC | emptyDir, no AOF |
| Network | Mainnet/custom RPC | Stellar testnet |
| CORS origins | Restricted | `*` (open) |
| `NODE_ENV` | production | development |

Redis runs without authentication and without a PersistentVolumeClaim so no StorageClass is required.

## Scaling

### HorizontalPodAutoscaler

Both the `prism-server` and `prism-web` deployments are managed by HPAs defined in `base/hpa.yaml`.

| Knob | Base | Production overlay |
|------|----- |--------------------|
| `minReplicas` (server) | 2 | 3 |
| `maxReplicas` (server) | 6 | 12 |
| `minReplicas` (web) | 2 | 3 |
| `maxReplicas` (web) | 6 | 10 |
| CPU scale-up threshold | 70 % | 70 % |
| Memory scale-up threshold | 80 % | 80 % |
| Scale-down stabilization | 5 min | 10 min |

**Custom queue-depth metric**: the server HPA includes a comment showing where to add a `Pods`-type custom metric once a Prometheus Adapter or KEDA ScaledObject is in place.

To inspect live HPA status:
```sh
kubectl -n prism get hpa
kubectl -n prism describe hpa prism-server-hpa
```

### PodDisruptionBudget

PDBs in `base/pdb.yaml` guarantee `minAvailable: 1` for both workloads during voluntary disruptions (node drains, cluster upgrades). The staging overlay relaxes this to `minAvailable: 0` so single-pod staging environments can be drained freely.

### Resource requests and limits

Resource requests and limits are set directly in the deployment manifests (`base/server-deployment.yaml`, `base/web-deployment.yaml`) and are overridden in the production overlay (`overlays/production/patches/resources.yaml`).

| Workload | Base requests | Base limits | Production requests | Production limits |
|----------|--------------|-------------|--------------------|--------------------|
| server | 250 m CPU / 256 Mi | 1000 m / 1 Gi | 500 m / 512 Mi | 2000 m / 2 Gi |
| web | 100 m CPU / 128 Mi | 500 m / 512 Mi | 250 m / 256 Mi | 1000 m / 1 Gi |

Requests are sized from observed p50 usage in staging; limits cap runaway memory allocation. Adjust requests in `base/` and limits in `overlays/production/patches/resources.yaml` as profiling data evolves.