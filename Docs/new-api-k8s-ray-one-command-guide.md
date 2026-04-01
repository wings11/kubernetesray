raycluster.ray.io/local-ray created# New-API Local Test Guide (One Command at a Time)

This guide is for running New-API + Kubernetes + Ray locally with a low-memory profile.

Operating mode:
- Run exactly one command.
- Wait for completion.
- Paste output.
- Move to next command.

Target profile:
- Minikube profile: `raylocal`
- Driver: Docker
- Cluster size: 3 CPU, 6144 MB
- Ray workers: 1 (min 1, max 1)

---

## Phase 1: Cluster Bring-Up

### 1. Start profile
```powershell
minikube start -p raylocal --driver=docker --cpus=3 --memory=6144
```

### 2. Check profile status
```powershell
minikube status -p raylocal
```
Expected: `host: Running`, `kubelet: Running`, `apiserver: Running`.

### 3. Set kubectl context
```powershell
kubectl config use-context raylocal
```

### 4. Check node
```powershell
kubectl get nodes -o wide
```
Expected: node status `Ready`.

### 5. Check system pods
```powershell
kubectl get pods -A
```
Expected: kube-system pods mostly `Running` (some may be `Completed`).

---

## Phase 2: Namespace and Secrets

### 6. Create namespace
```powershell
kubectl create namespace new-api-test --dry-run=client -o yaml | kubectl apply -f -
```

### 7. Generate SESSION_SECRET
```powershell
$SESSION_SECRET = -join ((48..57 + 65..90 + 97..122) | Get-Random -Count 48 | ForEach-Object {[char]$_})
```

### 8. Generate CRYPTO_SECRET
```powershell
$CRYPTO_SECRET = -join ((48..57 + 65..90 + 97..122) | Get-Random -Count 48 | ForEach-Object {[char]$_})
```

### 9. Create secret
```powershell
kubectl -n new-api-test create secret generic new-api-secrets --from-literal=SESSION_SECRET=$SESSION_SECRET --from-literal=CRYPTO_SECRET=$CRYPTO_SECRET --dry-run=client -o yaml | kubectl apply -f -
```

### 10. Verify secret
```powershell
kubectl -n new-api-test get secrets
```
Expected: `new-api-secrets` exists.

---

## Phase 3: Dependencies (Postgres + Redis)

### 11. Apply Postgres and Redis
```powershell
@"
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: new-api-test
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:15
        env:
        - name: POSTGRES_USER
          value: root
        - name: POSTGRES_PASSWORD
          value: "123456"
        - name: POSTGRES_DB
          value: new-api
        ports:
        - containerPort: 5432
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: new-api-test
spec:
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: new-api-test
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:7
        ports:
        - containerPort: 6379
---
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: new-api-test
spec:
  selector:
    app: redis
  ports:
  - port: 6379
    targetPort: 6379
"@ | kubectl apply -f -
```

### 12. Wait Postgres ready
```powershell
kubectl -n new-api-test wait --for=condition=available deploy/postgres --timeout=240s
```

### 13. Wait Redis ready
```powershell
kubectl -n new-api-test wait --for=condition=available deploy/redis --timeout=240s
```

### 14. Check deps
```powershell
kubectl -n new-api-test get pods,svc
```

---

## Phase 4: Deploy New-API

### 15. Apply New-API deployment and service
```powershell
@"
apiVersion: apps/v1
kind: Deployment
metadata:
  name: new-api
  namespace: new-api-test
spec:
  replicas: 1
  selector:
    matchLabels:
      app: new-api
  template:
    metadata:
      labels:
        app: new-api
    spec:
      containers:
      - name: new-api
        image: calciumion/new-api:latest
        args: ["--log-dir", "/data/logs"]
        env:
        - name: SQL_DSN
          value: postgresql://root:123456@postgres:5432/new-api
        - name: REDIS_CONN_STRING
          value: redis://redis:6379
        - name: TZ
          value: UTC
        - name: SESSION_SECRET
          valueFrom:
            secretKeyRef:
              name: new-api-secrets
              key: SESSION_SECRET
        - name: CRYPTO_SECRET
          valueFrom:
            secretKeyRef:
              name: new-api-secrets
              key: CRYPTO_SECRET
        ports:
        - containerPort: 3000
        readinessProbe:
          httpGet:
            path: /api/status
            port: 3000
          initialDelaySeconds: 20
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /api/status
            port: 3000
          initialDelaySeconds: 40
          periodSeconds: 15
---
apiVersion: v1
kind: Service
metadata:
  name: new-api
  namespace: new-api-test
spec:
  selector:
    app: new-api
  ports:
  - port: 3000
    targetPort: 3000
"@ | kubectl apply -f -
```

### 16. Wait New-API ready
```powershell
kubectl -n new-api-test wait --for=condition=available deploy/new-api --timeout=300s
```

### 17. Check app resources
```powershell
kubectl -n new-api-test get deploy,pods,svc
```

### 18. Port-forward (keep terminal open)
```powershell
kubectl -n new-api-test port-forward svc/new-api 3000:3000
```

### 19. In a second terminal, test health
```powershell
Invoke-RestMethod http://127.0.0.1:3000/api/status
```
Expected: success payload.

---

## Phase 5: Install KubeRay + Deploy Ray (1 Worker)

### 20. Install KubeRay operator
```powershell
$KUBERAY_REF = "v1.3.0"; kubectl apply -k "github.com/ray-project/kuberay/ray-operator/config/default?ref=$KUBERAY_REF"
```

### 21. Verify Ray CRDs
```powershell
kubectl get crd | findstr ray.io
```

### 22. Verify operator pod
```powershell
kubectl get pods -A | findstr /i ray
```

### 23. Apply RayCluster (1 worker)
```powershell
@"
apiVersion: ray.io/v1
kind: RayCluster
metadata:
  name: local-ray
  namespace: new-api-test
spec:
  rayVersion: "2.9.0"
  headGroupSpec:
    serviceType: ClusterIP
    rayStartParams:
      dashboard-host: "0.0.0.0"
    template:
      spec:
        containers:
        - name: ray-head
          image: rayproject/ray:2.9.0
          ports:
          - containerPort: 6379
            name: gcs
          - containerPort: 8265
            name: dashboard
          - containerPort: 10001
            name: client
          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"
            limits:
              cpu: "1"
              memory: "2Gi"
  workerGroupSpecs:
  - groupName: workers
    replicas: 1
    minReplicas: 1
    maxReplicas: 1
    rayStartParams: {}
    template:
      spec:
        containers:
        - name: ray-worker
          image: rayproject/ray:2.9.0
          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"
            limits:
              cpu: "1"
              memory: "2Gi"
"@ | kubectl apply -f -
```

### 24. Verify Ray cluster
```powershell
kubectl -n new-api-test get rayclusters
```

### 25. Verify head and worker pods
```powershell
kubectl -n new-api-test get pods -l ray.io/is-ray-node=yes
```
Expected: one head pod and one worker pod Running.

---

## Phase 6: Ray Smoke Test

### 26. Capture head pod name
```powershell
$headPod = kubectl -n new-api-test get pods -l ray.io/node-type=head -o jsonpath="{.items[0].metadata.name}"
```

### 27. Execute distributed task smoke test
```powershell
kubectl -n new-api-test exec $headPod -- python -c "import ray; ray.init(address='auto'); f=ray.remote(lambda x: x*x); print(ray.get([f.remote(i) for i in range(8)]))"
```
Expected output includes: `[0, 1, 4, 9, 16, 25, 36, 49]`.

---

## Phase 7: Cleanup

### 28. Delete test namespace
```powershell
kubectl delete namespace new-api-test
```

### 29. Stop local cluster
```powershell
minikube stop -p raylocal
```

Optional full removal:
```powershell
minikube delete -p raylocal
```

---

## Quick Troubleshooting

If pods are Pending:
- Check resources: `kubectl -n new-api-test describe pod <pod-name>`
- Reduce workload (already 1 worker).

If New-API is not Ready:
- Check logs: `kubectl -n new-api-test logs deploy/new-api --tail=200`

If Ray worker does not appear:
- Check operator logs and events:
  - `kubectl get pods -A | findstr /i ray`
  - `kubectl -n new-api-test describe raycluster local-ray`
