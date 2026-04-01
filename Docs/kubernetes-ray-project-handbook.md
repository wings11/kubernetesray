# Kubernetes + Ray Project Handbook (Visual Edition)

![Goal-State Architecture](assets/diagrams/goal-state-architecture.svg)

This handbook is designed as a delivery-quality architecture document for a microservices project that needs both elastic service scaling and distributed compute scaling.

## Visual Legend

| Domain | Icon | Meaning |
|---|---|---|
| Platform | <img src="assets/icons/cluster.svg" width="22" alt="Cluster icon" /> | Kubernetes infrastructure and pod orchestration |
| Service | <img src="assets/icons/service.svg" width="22" alt="Service icon" /> | Stateless API or worker microservice |
| Queue | <img src="assets/icons/queue.svg" width="22" alt="Queue icon" /> | Buffered async task ingestion |
| Distributed Compute | <img src="assets/icons/ray.svg" width="22" alt="Ray icon" /> | Ray task/actor execution across workers |
| Data | <img src="assets/icons/database.svg" width="22" alt="Database icon" /> | Persistent and cache storage |
| Observability | <img src="assets/icons/observability.svg" width="22" alt="Observability icon" /> | Metrics, logs, traces, and SLO tracking |

## 0) Detailed Picture of the Goal

The goal is to move from "a set of deployable services" to "a predictable, fault-tolerant, scalable platform" where both API traffic and compute-heavy workloads are handled efficiently.

Target operating picture:
- User traffic remains stable under burst load because ingress, gateway, and stateless services scale horizontally.
- Heavy jobs no longer block API pods because compute-intensive work is offloaded to Ray workers.
- Queue depth, latency, and failures are visible in near real time through dashboards and alerts.
- Deployments are repeatable across environments with measurable rollout safety.

What success looks like:

| Capability | Current Risk Pattern | Target State |
|---|---|---|
| API responsiveness | Long tail latency during spikes | p95 latency bounded with autoscaling and backpressure |
| Job throughput | Backlogs during high workload windows | Parallel task execution using Ray workers |
| Reliability | Cascading failures from retries/timeouts misconfig | Explicit retries, timeouts, health checks, and DLQ |
| Operations | Troubleshooting by guesswork | Metrics + logs + traces with alert thresholds |
| Delivery | Manual and fragile release steps | CI/CD with progressive rollout and rollback readiness |

North-star technical outcomes:
- Infrastructure scalability at pod level (Kubernetes).
- Computational scalability at task/actor level (Ray).
- Predictable SLO behavior under expected peak and failure scenarios.

## 1) Scope and Intent

This document is a practical guide for running a microservices project on Kubernetes with Ray for distributed workloads.

It focuses on:
- Scaling and load balancing
- Agent-style workloads in containers
- Reliability and production readiness
- When to use plain Kubernetes scaling vs Kubernetes + Ray

Note on terminology:
- Your shared discussion is about Kubernetes + Ray (distributed compute).
- If you wrote "RAT" by typo, this doc assumes you mean "Ray".

## 2) Baseline Project Model

Assumed architecture from your conversation:
- Frontend: React or Next.js
- Backend APIs: FastAPI or similar microservices
- Data: PostgreSQL
- Optional async layer: Redis/Kafka/RabbitMQ
- Agent or worker process containerized as one Docker image

Core design idea:
- Kubernetes scales containers and infrastructure.
- Ray scales and coordinates compute tasks across workers.

## 3) Conceptual Architecture

Request path:
1. Client traffic enters through CDN/WAF (optional, for example Cloudflare).
2. Ingress Controller routes requests into Kubernetes services.
3. API Gateway or edge service routes to internal microservices.
4. Microservices perform CRUD work directly or submit heavy jobs.
5. Heavy or parallel jobs go to Ray (tasks/actors) for distributed execution.
6. Results are persisted to PostgreSQL/Redis and returned to clients.

Visual flow (component-level):

```mermaid
flowchart LR
  C[Client Apps] --> E[Edge CDN and WAF]
  E --> I[Ingress Controller]
  I --> G[API Gateway]

  G --> A[Auth Service]
  G --> O[Order Service]
  G --> P[Payment Service]
  G --> AG[Agent API]

  O --> Q[Async Queue]
  AG --> Q
  Q --> RH[Ray Head]
  RH --> RW1[Ray Worker Group A]
  RH --> RW2[Ray Worker Group B]

  O --> D[(PostgreSQL)]
  P --> D
  RW1 --> R[(Redis)]
  RW2 --> D
```

Heavy request sequence (runtime behavior):

```mermaid
sequenceDiagram
  participant U as User
  participant GW as API Gateway
  participant API as Agent API
  participant MQ as Queue
  participant RH as Ray Head
  participant RW as Ray Workers
  participant DB as PostgreSQL/Redis

  U->>GW: Submit heavy operation
  GW->>API: Route authenticated request
  API->>MQ: Publish workload descriptor
  MQ->>RH: Dispatch task batch
  RH->>RW: Schedule parallel subtasks
  RW->>DB: Read and write intermediate/final state
  RW-->>RH: Return partial results
  RH-->>API: Aggregated result
  API-->>GW: Response payload
  GW-->>U: Final response
```

Separation of concerns:
- Kubernetes: pod lifecycle, scheduling, service discovery, autoscaling, networking.
- Ray: task scheduling, actor model, object store, distributed execution.

## 4) "One Docker Image Scaled with Kubernetes" Explained

The statement is valid and common:
- Build one agent image.
- Deploy it as a Kubernetes Deployment.
- Run N replicas (pods) from the same image.

What this gives you:
- Horizontal throughput increase
- High availability if a pod fails
- Easy rollout and rollback

What it does not give you by itself:
- Fine-grained distributed task orchestration
- Shared in-memory object store between workers
- Smart intra-job coordination

Use this model when workload is:
- Stateless
- Request/task independent
- Queue-driven

## 5) Kubernetes Workload Layout

Recommended namespace strategy:
- `dev`
- `staging`
- `prod`

Per microservice:
- `Deployment` for stateless app instances
- `Service` (`ClusterIP`) for internal access
- Optional `HorizontalPodAutoscaler`
- Optional `PodDisruptionBudget`

Shared components:
- `StatefulSet` for PostgreSQL
- Redis as `Deployment` or `StatefulSet` (based on persistence needs)
- Ingress Controller (NGINX or Traefik)
- Optional API gateway

## 6) Load Balancing Design

### Internal (east-west)

Use Kubernetes `Service` objects.
- Traffic distributes across healthy pods behind the service selector.
- `ClusterIP` is the default for in-cluster balancing.

### External (north-south)

Use Ingress for host/path routing.
- Route `/orders` to order service
- Route `/payments` to payment service
- Terminate TLS at ingress

Guidelines:
- Keep path rules explicit and minimal.
- Prefer one ingress class per environment unless there is a strong reason otherwise.
- Add rate limits and request size limits at ingress/gateway.

## 7) Scaling Strategy

### 7.1 Horizontal Pod Autoscaler (HPA)

Use HPA for service replicas based on metrics.

Good targets:
- CPU utilization
- Memory utilization (careful, can hide leaks)
- Custom metrics such as queue depth or request latency

Typical API service baseline:
- `minReplicas: 2`
- `maxReplicas: 10` (start point, tune from load tests)
- CPU target around `60-75%`

### 7.2 Vertical Pod Autoscaler (VPA)

Use VPA for right-sizing requests/limits.
- Helpful for memory-heavy workloads
- Can restart pods depending on update mode

Use with caution alongside HPA:
- Common pattern: HPA on CPU + VPA recommendations mode

### 7.3 Cluster Autoscaler

Ensures node pool grows/shrinks with pod scheduling pressure.
- Required when HPA scales pods beyond current node capacity

### 7.4 Queue-Aware Scaling (recommended for agents)

For queue-driven workers, scale by queue lag/depth.
- KEDA is often used for this model.

![Scaling Layers](assets/diagrams/scaling-layers.svg)

Scaling decision map:

```mermaid
flowchart TD
  W[Incoming workload] --> H{High compute or parallelizable?}
  H -- No --> K[Kubernetes-only path]
  H -- Yes --> R[Ray-enabled path]

  K --> K1[Use Deployment + Service]
  K1 --> K2[Scale with HPA or KEDA]
  K2 --> K3[Optimize requests and limits]

  R --> R1[Submit jobs to Queue or Ray API]
  R1 --> R2[Schedule tasks via Ray Head]
  R2 --> R3[Autoscale Ray workers]
  R3 --> R4[Aggregate outputs and return]
```

## 8) Where Ray Fits

Ray is useful when a single request or job should run as parallel subtasks.

Use Ray for:
- AI inference pipelines
- Background processing with parallel chunks
- Multi-agent orchestration
- Compute-intensive workflows requiring coordination

Do not use Ray for:
- Simple CRUD services
- Low-compute, low-latency endpoints without parallel work

## 9) Kubernetes vs Ray Scaling

| Area | Kubernetes (Pods) | Ray (Tasks/Actors) |
|---|---|---|
| Unit of scale | Container replicas | Task/actor execution |
| Strength | Infra elasticity | Compute coordination |
| Best for | APIs, stateless workers | Distributed processing, AI workloads |
| Communication model | External APIs/queues | Native object/task model |
| Complexity | Lower | Higher |

Summary:
- Kubernetes scaling adds more workers.
- Ray scaling makes workers collaborate intelligently.

## 10) Deployment Building Blocks (Reference YAML)

### 10.1 Microservice Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 2
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
      - name: app
        image: your-registry/order-service:1.0.0
        ports:
        - containerPort: 8000
        resources:
          requests:
            cpu: "250m"
            memory: "256Mi"
          limits:
            cpu: "500m"
            memory: "512Mi"
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8000
          initialDelaySeconds: 15
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5
```

### 10.2 Internal Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  type: ClusterIP
  selector:
    app: order-service
  ports:
  - port: 80
    targetPort: 8000
```

### 10.3 HPA

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

### 10.4 Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  ingressClassName: nginx
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /orders
        pathType: Prefix
        backend:
          service:
            name: order-service
            port:
              number: 80
```

### 10.5 RayCluster (KubeRay)

```yaml
apiVersion: ray.io/v1
kind: RayCluster
metadata:
  name: ray-cluster
spec:
  headGroupSpec:
    serviceType: ClusterIP
    replicas: 1
    template:
      spec:
        containers:
        - name: ray-head
          image: rayproject/ray:2.9.0
          resources:
            requests:
              cpu: "1000m"
              memory: "2Gi"
            limits:
              cpu: "2000m"
              memory: "4Gi"
  workerGroupSpecs:
  - groupName: workers
    replicas: 2
    minReplicas: 1
    maxReplicas: 5
    template:
      spec:
        containers:
        - name: ray-worker
          image: rayproject/ray:2.9.0
          resources:
            requests:
              cpu: "1000m"
              memory: "2Gi"
            limits:
              cpu: "2000m"
              memory: "4Gi"
```

## 11) Reliability and Fault Tolerance

Must-have controls:
- Liveness and readiness probes on every API and worker pod
- Resource requests/limits to avoid noisy-neighbor issues
- PodDisruptionBudget for core services
- Retries with backoff in clients and job processors
- Timeouts on all network calls
- Dead-letter queue strategy for failed async jobs

Advanced options:
- Service mesh (Istio/Linkerd) for retries, circuit breaking, mTLS
- Priority classes for critical control-plane-like app components

## 12) Security Baseline

Cluster and runtime:
- Use RBAC least privilege per service account
- Disable privileged containers unless required
- Run as non-root where possible
- Use read-only root filesystem when possible
- Store secrets in Kubernetes Secrets or external secret manager

Network:
- Add NetworkPolicies between namespaces/services
- Restrict egress from sensitive workloads

Supply chain:
- Pin image tags (no `latest` in production)
- Scan images in CI
- Sign images if possible

## 13) Observability Stack

Metrics:
- Prometheus
- Service-level dashboards in Grafana

Logs:
- Loki or ELK
- Include correlation/request IDs

Tracing:
- OpenTelemetry + Jaeger/Tempo

Golden signals per service:
- Latency (p50/p95/p99)
- Traffic (RPS)
- Errors (4xx/5xx, job failures)
- Saturation (CPU/memory/queue depth)

Ray-specific visibility:
- Task queue depth and wait time
- Actor restart count
- Worker utilization
- Object store memory pressure

## 14) CI/CD and Release Workflow

Recommended flow:
1. Commit to main branch or release branch.
2. CI runs tests, lint, security scan.
3. Build and push immutable image tags.
4. Deploy with Helm (preferred) or Kustomize.
5. Run smoke tests after deployment.
6. Progressive rollout (canary or blue/green where possible).

Promotion model:
- Dev -> Staging -> Prod
- Same manifests with environment overlays and config differences only

Rollback readiness:
- Keep previous stable image/tag and Helm revision
- Automate rollback trigger on error budget burn

## 15) Capacity Planning and SLO Framing

Set targets before tuning:
- Example API SLO: 99.9% availability
- Example latency SLO: p95 < 300 ms for core endpoints

Back-of-envelope concurrency estimate:
- If one pod handles $r$ requests/sec and expected peak is $R$, baseline replicas $n \approx \lceil R / r \rceil$.
- Add headroom (20-40%) for spikes and rolling updates.

For background agents:
- Let average task time be $t$ seconds and required throughput be $q$ tasks/sec.
- Required parallelism $p \approx q \times t$.
- Validate against CPU/memory per worker.

## 16) Implementation Roadmap

![Implementation Roadmap](assets/diagrams/implementation-roadmap.svg)

Phase 1: Foundation
- Containerize each service
- Add probes, limits, and basic manifests
- Deploy ingress and metrics stack

Phase 2: Autoscaling and resilience
- Add HPA and cluster autoscaler
- Add retry/timeouts and DLQ handling
- Baseline dashboards and alerts

Phase 3: Ray integration
- Deploy KubeRay operator and Ray cluster
- Move heavy jobs to Ray tasks/actors
- Add Ray-focused metrics and alarms

Phase 4: Production hardening
- Network policies, RBAC tightening, secret management
- Progressive delivery and automated rollback
- Load tests and chaos testing

## 17) Common Anti-Patterns

Avoid:
- Scaling from `0` to large replica counts without warmup controls
- Missing resource requests (scheduler cannot place reliably)
- Using only CPU metrics for queue-driven workers
- Storing session/state in pod filesystem
- Coupling microservices tightly with synchronous chains
- Adopting Ray before proving need with workload profiles

## 18) Troubleshooting Runbook (Quick Checks)

If latency spikes:
1. Check ingress and gateway error/latency dashboards.
2. Check pod restarts and probe failures.
3. Check CPU throttling and memory pressure.
4. Check downstream DB/Redis saturation.

If queue backlog grows:
1. Check consumer pod count vs desired throughput.
2. Check HPA/KEDA metrics and event logs.
3. Check dependency errors causing retries.
4. Increase worker parallelism or optimize task duration.

If Ray jobs slow down:
1. Inspect worker availability and autoscaler state.
2. Check object store memory pressure.
3. Check task granularity (too small or too large).
4. Check cross-service network latency and serialization overhead.

## 19) Documentation Paragraph You Can Reuse

The platform is deployed on Kubernetes to provide container orchestration, service discovery, and elastic scaling at the infrastructure layer. Core APIs and worker components are containerized and managed through Deployments, Services, Ingress, and autoscaling policies. For compute-intensive and agent-style workloads, a Ray cluster is integrated to enable distributed task execution across worker nodes. This combination provides both pod-level scalability (Kubernetes) and computation-level scalability (Ray), improving throughput, resilience, and operational efficiency for microservices and background processing.

## 20) Final Decision Guide

Choose Kubernetes-only when:
- Workload is mostly CRUD/API and independent background tasks
- Queue consumers do not require inter-worker coordination

Choose Kubernetes + Ray when:
- Jobs are parallelizable and compute-heavy
- Multi-step workflows benefit from task coordination
- Agent workloads need distributed execution across nodes

In short:
- Kubernetes gives elastic infrastructure.
- Ray gives distributed compute orchestration.
- Together, they form a strong architecture for advanced microservice and agent systems.

## 21) Goal Acceptance Checklist

Use this checklist to confirm the project has reached the intended goal-state.

- [ ] Each microservice has requests/limits, liveness, and readiness configured.
- [ ] Ingress/gateway policies enforce timeout, retry, and basic rate limits.
- [ ] HPA/KEDA policy exists for every workload that must scale automatically.
- [ ] Cluster autoscaler is configured and validated under synthetic load.
- [ ] Ray cluster is deployed only for workloads that need distributed execution.
- [ ] Observability includes dashboards for API latency, queue depth, worker utilization, and error rates.
- [ ] CI/CD includes image scanning, immutable tags, and rollback strategy.
- [ ] SLO targets are defined and linked to alert thresholds.
