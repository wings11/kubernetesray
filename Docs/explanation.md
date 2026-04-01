# New-API Local Kubernetes + Ray Test: Full Explanation Report

## 1. Why We Did This

Before production deployment, we needed to verify locally that:
- Kubernetes cluster operations are stable on your machine.
- New-API can run with its required dependencies (PostgreSQL and Redis).
- KubeRay can be installed successfully.
- A Ray cluster can run and execute distributed tasks.

This report captures exactly what we did, why each step mattered, what failed, and how each failure was fixed.

## 2. Target Outcome

The local test was considered successful if all of the following were true:
1. Minikube cluster is healthy.
2. `new-api`, `postgres`, and `redis` pods are healthy.
3. `new-api` responds on `/api/status`.
4. KubeRay operator is installed and running.
5. A `RayCluster` (head + worker) is running.
6. Ray smoke test executes distributed tasks and returns expected output.

## 3. Environment Used

- OS: Windows 11
- Kubernetes client: kubectl v1.35.2
- Local cluster runtime: Minikube v1.38.1, Docker driver
- Docker Desktop memory constraint observed during test
- Test profile used in the end: `raylocal`
- Namespace used: `new-api-test`

## 4. What We Deployed Locally

Logical stack:
1. Minikube cluster
2. Namespace `new-api-test`
3. PostgreSQL Deployment + Service
4. Redis Deployment + Service
5. New-API Deployment + Service
6. KubeRay Operator
7. RayCluster with 1 head and 1 worker
8. Ray smoke test execution

## Visual Summary

![Local Test Execution Map](assets/diagrams/local-test-execution-map.svg)

### End-to-End Execution Flow

```mermaid
flowchart LR
  A[Cluster Up] --> B[Namespace and Secrets]
  B --> C[Postgres and Redis]
  C --> D[New-API Deploy]
  D --> E[API Health Check]
  E --> F[KubeRay Operator]
  F --> G[RayCluster 1 Worker]
  G --> H[Ray Smoke Test]
  H --> I[Local Validation Complete]
```

### Validation Coverage Graph

```mermaid
pie showData
  title Validation Coverage
  "Cluster healthy" : 1
  "Dependencies healthy" : 1
  "New-API reachable" : 1
  "KubeRay installed" : 1
  "RayCluster running" : 1
  "Distributed smoke passed" : 1
```

### Error-to-Fix Graph

```mermaid
flowchart TD
  E1[Minikube memory mismatch] --> F1[Use low-memory profile]
  E2[Broken old profile] --> F2[Create fresh profile raylocal]
  E3[CrashLoopBackOff new-api] --> F3[Change log-dir to /data/logs]
  E4[CRD annotation too long] --> F4[Use server-side apply]
  E5[Ray smoke command TypeError] --> F5[Use valid remote lambda function]
```

## 5. Step-by-Step Execution and Purpose

## Phase A: Cluster Bring-Up

### What we did
- Started Minikube with Docker driver.
- Verified status and context.

### Why it matters
- All remaining workloads require a healthy Kubernetes API server and node.

### Result
- Cluster became healthy using profile `raylocal`.

---

## Phase B: Namespace and Secrets

### What we did
- Created namespace: `new-api-test`.
- Generated random `SESSION_SECRET` and `CRYPTO_SECRET`.
- Created Kubernetes secret `new-api-secrets` with those values.

### Why it matters
- Namespace provides isolation.
- Secrets are required for stable app behavior in multi-instance/shared-cache scenarios.

### Result
- Namespace and secret created successfully.

---

## Phase C: Dependencies (PostgreSQL and Redis)

### What we did
- Applied Deployment + Service manifests for PostgreSQL and Redis.
- Waited for both deployments to become available.

### Why it matters
- New-API requires SQL backend and Redis connection.

### Result
- Both pods and services became healthy.

---

## Phase D: Deploy New-API

### What we did
- Applied New-API Deployment + Service.
- Included environment variables:
  - `SQL_DSN=postgresql://root:123456@postgres:5432/new-api`
  - `REDIS_CONN_STRING=redis://redis:6379`
  - `SESSION_SECRET` from Kubernetes secret
  - `CRYPTO_SECRET` from Kubernetes secret

### Why it matters
- This validates local production-like runtime assumptions.

### Initial result
- Deployment entered `CrashLoopBackOff`.

### Fix applied
- Root cause from logs: `mkdir /app/logs: no such file or directory`.
- Re-applied deployment with `--log-dir /data/logs` instead of `/app/logs`.

### Final result
- Deployment became `Available` and pod reached `Running`.

---

## Phase E: New-API Health Check

### What we did
- Port-forwarded service `new-api` from cluster to local `3000`.
- Called `http://127.0.0.1:3000/api/status`.

### Why it matters
- Confirms service is reachable and application-level health is working.

### Result
- API returned successful status payload.

---

## Phase F: Install KubeRay Operator

### What we did
- Applied KubeRay operator manifests from upstream release.

### Why it matters
- Ray custom resources (`RayCluster`, `RayJob`, `RayService`) require CRDs and operator controller.

### Initial result
- Partial apply succeeded, but CRDs `rayjobs.ray.io` and `rayservices.ray.io` failed with annotation size limit.

### Fix applied
- Re-ran apply using server-side apply:
  - `kubectl apply --server-side --force-conflicts -k ...`

### Final result
- All CRDs installed and `kuberay-operator` pod running.

---

## Phase G: Deploy RayCluster (Low-Memory Profile)

### What we did
- Applied `RayCluster` in `new-api-test` with:
  - 1 head
  - 1 worker (`replicas=1`, `minReplicas=1`, `maxReplicas=1`)

### Why it matters
- This matches your constrained local memory setup and still validates Ray orchestration.

### Result
- Head and worker pods progressed to running state.

---

## Phase H: Ray Distributed Smoke Test

### What we did
- Selected head pod into variable.
- Executed Python Ray command via `kubectl exec`.

### Initial result
- Error: `TypeError: The @ray.remote decorator must be applied to either a function or a class.`
- Cause: invalid use of `ray.remote(pow)` in the command.

### Fix applied
- Used valid callable:
  - `f = ray.remote(lambda x: x*x)`

### Final result
- Command returned expected squares: `[0, 1, 4, 9, 16, 25, 36, 49]`.

## 6. Error Log and Resolution Matrix

| Error observed | Root cause | Resolution |
|---|---|---|
| Minikube start failed with memory error (`8192MB` requested, less available in Docker) | Docker Desktop memory limit lower than requested | Moved to low-memory profile and then created fresh profile with lower resource target |
| Could not change CPU/memory on existing Minikube cluster | Existing profile parameters are immutable without recreation | Attempted delete/recreate flow |
| `minikube delete` left profile partially broken (`config.json` missing, access denied on key file) | Partial deletion + file access issue in old profile | Switched to new profile `raylocal` instead of fighting old profile |
| New-API `CrashLoopBackOff` | Invalid log path `/app/logs` inside container | Changed to `--log-dir /data/logs` |
| PowerShell patch command errors (`invalid character 's'`) | JSON quoting/escaping incompatibility in inline patch | Re-applied full Deployment manifest with corrected args |
| KubeRay CRD apply failed (`metadata.annotations too long`) | Client-side apply annotation size limit | Used server-side apply with force conflicts |
| Ray smoke test TypeError on `ray.remote(pow)` | Invalid decorator usage for built-in function in this context | Switched to `ray.remote(lambda x: x*x)` |

## 7. Why We Used 1 Ray Worker

Because local Docker memory was constrained, we intentionally used 1 worker to:
- reduce memory pressure,
- keep cluster stable,
- still validate Ray operator + cluster + task execution.

Trade-off:
- less parallel throughput than multi-worker setup,
- but enough to prove local integration works.

## 8. Final Verification Summary

All required local test goals were achieved:
- Cluster healthy: yes
- Dependencies healthy: yes
- New-API healthy and reachable: yes
- KubeRay installed: yes
- RayCluster running: yes
- Distributed smoke test passed: yes

Conclusion:
- Local validation is complete.
- You now have a working baseline to move to staging-style manifests and production hardening.

## 9. Cleanup Notes

Typical cleanup commands:

```powershell
kubectl delete namespace new-api-test
minikube stop -p raylocal
```

Optional full local removal:

```powershell
minikube delete -p raylocal
```

## 10. Recommended Next Stage

For a production-oriented next phase, focus on:
1. Persistent volumes and backup policy for PostgreSQL.
2. Ingress, TLS, and external access policy.
3. Resource limits/requests tuning from observed usage.
4. Structured logging, metrics, and alerts.
5. Environment overlays (dev/staging/prod) with Helm or Kustomize + GitOps.
