# New-API Kubernetes + Ray Test Deployment Plan (Pre-Execution)

## 1. Purpose

This document explains exactly how we will run a test deployment for the repository https://github.com/QuantumNous/new-api using Kubernetes and Ray, before executing any cluster changes.

This is a plan-only document. No deployment actions are executed in this phase.

## 2. Current Situation Snapshot

Based on local checks already run:
- `kubectl` is installed (`v1.35.2`).
- `minikube` is installed (`v1.38.1`).
- `minikube` is configured to use the `docker` driver.
- `kind` is not installed.
- `helm` is not installed.
- Docker Desktop was previously unavailable, and now you have opened Docker.

Implication:
- We can proceed with a Minikube-based test cluster using Docker driver.
- We will install KubeRay without Helm (using `kubectl apply -k`).
- We will run a low-memory local profile: Minikube `--cpus=3 --memory=6144` and Ray with `1` worker.

## 3. What We Will Deploy

We will deploy the following logical stack:
1. Kubernetes cluster (Minikube)
2. Namespace for the test stack
3. PostgreSQL (state store for new-api)
4. Redis (cache/session/backend support)
5. `new-api` service and deployment
6. KubeRay operator
7. RayCluster (head + 1 worker)
8. Smoke tests for API and Ray

## 4. What This Test Is and Is Not

This test IS:
- A platform and runtime validation for Kubernetes + Ray on your machine.
- A readiness check that `new-api` runs on Kubernetes with Redis/Postgres.
- A separate Ray cluster validation that distributed tasks execute correctly.

This test IS NOT:
- A full code-level integration of `new-api` internals with Ray.
- A production security hardening pass.
- A final HA production architecture rollout.

Why:
- In this repository, Ray is not natively wired in application code. We validate them side-by-side in cluster as a foundation.

## 5. Inputs from Repository (Ground Truth)

Source references used:
- `new-api/docker-compose.yml`
- `new-api/README.md`

Important runtime values from upstream docs/config:
- Service port: `3000`
- Health endpoint used by compose: `GET /api/status`
- Container image: `calciumion/new-api:latest`
- Required env for this deployment path:
  - `SQL_DSN=postgresql://root:123456@postgres:5432/new-api`
  - `REDIS_CONN_STRING=redis://redis:6379`
- Recommended for multi-replica consistency:
  - `SESSION_SECRET=<strong-random-value>`
- If using encrypted shared Redis payloads:
  - `CRYPTO_SECRET=<strong-random-value>`

## 6. Detailed Execution Plan

## Phase A - Preflight Validation

Goal:
- Confirm Docker daemon and Minikube can run a cluster.

Commands:
```powershell
docker version
minikube config set driver docker
minikube status
```

Expected result:
- Docker server info is visible.
- Minikube either running already or ready to start.

Go/No-Go gate:
- If Docker server is not reachable, stop and fix Docker first.

---

## Phase B - Start Kubernetes Cluster

Goal:
- Create a local test cluster sized for API + DB + Redis + Ray workers.

Commands:
```powershell
minikube start --driver=docker --cpus=3 --memory=6144
kubectl get nodes -o wide
kubectl get pods -A
```

Expected result:
- Node in `Ready` state.
- Core system pods become `Running`.

Go/No-Go gate:
- If node is not `Ready`, do not continue to workload deployment.

---

## Phase C - Create Namespaces and Base Secrets

Goal:
- Isolate test resources and define deterministic app configuration.

Planned namespace:
- `new-api-test`

Planned commands (representative):
```powershell
kubectl create namespace new-api-test
kubectl -n new-api-test create secret generic new-api-secrets `
  --from-literal=SESSION_SECRET="replace-with-random" `
  --from-literal=CRYPTO_SECRET="replace-with-random"
```

Expected result:
- Namespace and secret exist.

---

## Phase D - Deploy PostgreSQL and Redis

Goal:
- Bring up the two dependencies required by `new-api` in cluster.

Planned objects:
- `Deployment` + `Service` for `postgres`
- `Deployment` + `Service` for `redis`

Service names we will use:
- `postgres` (port `5432`)
- `redis` (port `6379`)

Validation:
```powershell
kubectl -n new-api-test get pods,svc
kubectl -n new-api-test wait --for=condition=available deploy/postgres --timeout=180s
kubectl -n new-api-test wait --for=condition=available deploy/redis --timeout=180s
```

Go/No-Go gate:
- If either dependency is unavailable, stop and inspect pod logs/events.

---

## Phase E - Deploy new-api

Goal:
- Deploy application workload using upstream image and repo-consistent environment variables.

Image strategy for test:
- Start with upstream image: `calciumion/new-api:latest`.

Environment values:
- `SQL_DSN=postgresql://root:123456@postgres:5432/new-api`
- `REDIS_CONN_STRING=redis://redis:6379`
- `TZ=UTC` (or your preferred timezone)
- `SESSION_SECRET` from Kubernetes secret
- `CRYPTO_SECRET` from Kubernetes secret

Health strategy:
- Readiness/liveness check using `GET /api/status` on port `3000`.

Access strategy:
- `Service` type `ClusterIP`
- Local access via `kubectl port-forward`

Validation:
```powershell
kubectl -n new-api-test get deploy,pods,svc
kubectl -n new-api-test wait --for=condition=available deploy/new-api --timeout=240s
kubectl -n new-api-test port-forward svc/new-api 3000:3000
```

In a second terminal:
```powershell
Invoke-RestMethod http://127.0.0.1:3000/api/status
```

Expected result:
- API returns success payload.

---

## Phase F - Install KubeRay Operator

Goal:
- Enable Ray CRDs/controllers in cluster without Helm.

Planned command pattern:
```powershell
$KUBERAY_REF = "v1.3.0"
kubectl apply -k "github.com/ray-project/kuberay/ray-operator/config/default?ref=$KUBERAY_REF"
```

Validation:
```powershell
kubectl get crd | findstr ray.io
kubectl get pods -A | findstr kuberay
```

Expected result:
- Ray CRDs installed.
- KubeRay operator pod(s) running.

---

## Phase G - Deploy a Test RayCluster

Goal:
- Start Ray head and worker pods and confirm scheduling works.

Planned RayCluster profile:
- 1 head pod
- 1 worker (min 1, max 1 for this test)
- Small CPU/memory requests suitable for local cluster

Validation:
```powershell
kubectl -n new-api-test get rayclusters
kubectl -n new-api-test get pods -l ray.io/is-ray-node=yes
```

Expected result:
- Head and worker pods reach `Running`.

---

## Phase H - Ray Smoke Test (Distributed Execution)

Goal:
- Prove Ray executes distributed tasks in-cluster.

Representative command flow:
```powershell
$headPod = kubectl -n new-api-test get pods -l ray.io/node-type=head -o jsonpath='{.items[0].metadata.name}'
kubectl -n new-api-test exec $headPod -- python -c "import ray; ray.init(address='auto'); f=ray.remote(lambda x: x*x); print(ray.get([f.remote(i) for i in range(8)]))"
```

Expected result:
- Command prints list like `[0, 1, 4, 9, ...]`.

---

## Phase I - Evidence Capture and Exit Criteria

We will capture:
- `kubectl get pods -A`
- `kubectl -n new-api-test get all`
- API status response from `/api/status`
- Ray smoke output from head pod

Success criteria:
- `new-api` is reachable and healthy.
- Postgres and Redis are stable.
- Ray head/worker pods are running.
- Ray distributed task smoke test passes.

## 7. Rollback / Cleanup Plan

If we need to revert quickly:
```powershell
kubectl delete namespace new-api-test
minikube stop
```

If full local reset is required:
```powershell
minikube delete
```

## 8. Estimated Time

- Cluster bring-up: 5-12 minutes
- App dependencies + API deployment: 8-15 minutes
- KubeRay + RayCluster + smoke test: 8-15 minutes
- Total expected test window: 25-45 minutes

## 9. Deliverables We Will Produce During Execution

When you approve execution, I will generate:
- Kubernetes manifests under a dedicated folder (planned under `Dcos/k8s/`)
- Apply commands in sequence
- Validation output summary
- Final pass/fail report with blockers (if any)

## 10. Proposed Manifest Set (to be created at execution time)

Planned files:
- `Dcos/k8s/00-namespace.yaml`
- `Dcos/k8s/10-postgres.yaml`
- `Dcos/k8s/11-redis.yaml`
- `Dcos/k8s/20-new-api-config.yaml`
- `Dcos/k8s/21-new-api-deployment.yaml`
- `Dcos/k8s/22-new-api-service.yaml`
- `Dcos/k8s/30-raycluster.yaml`
- `Dcos/k8s/README.md`

## 11. Approval Checkpoint

Once you confirm this plan, we execute exactly in this order:
1. Preflight and cluster start
2. Base dependencies
3. `new-api` deploy and health check
4. KubeRay install
5. RayCluster deploy
6. Smoke tests and final report
