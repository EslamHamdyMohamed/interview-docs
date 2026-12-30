# PART 16 — DevOps, Cloud, Docker & Kubernetes

**Target level:** Senior Backend Engineer / Platform Engineer / SRE

**Goal:** Understand how backend applications are packaged, deployed, scaled, configured, and operated in production.

As a senior backend engineer, you don't necessarily need to be a Kubernetes administrator, but you should understand how your Go services run in production and how to troubleshoot deployment and infrastructure problems.

We'll cover 18 important interview topics.

---

# 1. What Is DevOps?

### Interview Question
What is DevOps, and why is it important?

### Answer

DevOps is a set of practices and cultural principles that improve collaboration between software development and operations.

Traditionally:

```text
Development Team
       |
       v
    Write Code
       |
       v
   Operations Team
       |
       v
    Deployment
```

This can create delays and communication problems.

DevOps encourages shared responsibility for building, deploying, and operating software.

### Main practices

- CI/CD automation.
- Infrastructure as Code.
- Automated testing.
- Monitoring and observability.
- Containerization.
- Configuration management.
- Automated deployment and rollback.

### Example workflow

```text
Developer
    |
    v
Git Push
    |
    v
CI Pipeline
    |
    +---- Tests
    |
    +---- Lint
    |
    +---- Build
    |
    v
Docker Image
    |
    v
Container Registry
    |
    v
Deployment
    |
    v
Monitoring
```

### Senior-Level Follow-up

**Is DevOps a job title or a culture?**

It is primarily a set of practices and a collaborative approach, although DevOps Engineer is also a common job title.

---

# 2. What Is Docker?

### Interview Question
What is Docker, and why do we use it?

### Answer

Docker is a platform used to package applications and their dependencies into containers.

A container provides an isolated environment for running an application.

Without Docker:

```text
Developer Machine
    |
    v
Works correctly

Production Server
    |
    v
Different dependencies
    |
    v
Application fails
```

With Docker:

```text
Application
    |
    v
Docker Image
    |
    v
Container
    |
    v
Consistent Runtime Environment
```

### Benefits

- Consistent environments.
- Dependency isolation.
- Portability.
- Faster deployment.
- Easier scaling.
- Better resource utilization than traditional full virtual machines in many workloads.

### Senior-Level Follow-up

**Does Docker provide a complete virtual machine?**

No.

Containers share the host operating system kernel but use isolation mechanisms such as namespaces and cgroups.

A virtual machine typically runs its own guest operating system kernel.

---

# 3. What Is the Difference Between Docker Image and Container?

### Interview Question
Explain Docker images and containers.

### Answer

**Docker Image:**

A read-only template containing the application and its required files.

**Docker Container:**

A running or stopped instance created from an image.

```text
Docker Image
     |
     +------> Container 1
     |
     +------> Container 2
     |
     +------> Container 3
```

You can create multiple containers from the same image.

### Example

Build an image:

```bash
docker build -t my-go-api:1.0 .
```

Run a container:

```bash
docker run -d \
  --name my-go-api \
  -p 8080:8080 \
  my-go-api:1.0
```

Useful commands:

```bash
docker ps
docker images
docker logs my-go-api
docker inspect my-go-api
docker exec -it my-go-api sh
docker stop my-go-api
```

### Senior-Level Follow-up

**What is the difference between an image layer and a container writable layer?**

Image layers are immutable layers forming the image.

A running container typically adds a writable layer on top of those image layers.

Changes in that writable layer aren't automatically persisted into a new image.

For persistent application data, use volumes or external storage.

---

# 4. How Do You Write an Optimized Dockerfile for Go?

### Interview Question
How would you Dockerize a Go application for production?

### Answer

I prefer a multi-stage Docker build.

Why?

Because we don't need the Go compiler and build tools inside the final production container.

### Example Dockerfile

```dockerfile
# Build stage
FROM golang:1.25-alpine AS builder

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 GOOS=linux \
    go build -trimpath \
    -ldflags="-s -w" \
    -o server ./cmd/server

# Runtime stage
FROM gcr.io/distroless/static-debian12:nonroot

WORKDIR /app

COPY --from=builder /app/server /app/server

EXPOSE 8080

USER nonroot:nonroot

ENTRYPOINT ["/app/server"]
```

### Why multi-stage builds?

```text
Build Stage
    |
    +---- Go Compiler
    +---- Source Code
    +---- Dependencies
    |
    v
Compiled Binary
    |
    v
Runtime Stage
    |
    +---- Binary
    +---- Minimal Runtime
```

Benefits:

- Smaller final image.
- Reduced attack surface.
- No unnecessary build tools.
- Better separation between build and runtime.

### Important considerations

1. Pin base image versions or digests according to your release policy.
2. Use `.dockerignore`.
3. Run as a non-root user.
4. Avoid embedding secrets in image layers.
5. Scan images for vulnerabilities.
6. Consider whether CGO is required.
7. Handle CA certificates and timezone data if your application needs them.

### Senior-Level Follow-up

**Why might `CGO_ENABLED=0` be problematic?**

Some Go dependencies require CGO or native libraries.

Disabling CGO can break those dependencies or change runtime behavior.

The build configuration must match the application's actual dependencies.

---

# 5. What Is Docker Networking?

### Interview Question
How do containers communicate with each other?

### Answer

Docker provides networking mechanisms that allow containers to communicate.

Common network types include:

- Bridge.
- Host.
- None.
- Overlay.

### Bridge Network

Commonly used for communication between containers on the same Docker host.

Example:

```text
             Docker Host
                  |
             Bridge Network
                  |
        +---------+---------+
        |                   |
        v                   v
    Go API               PostgreSQL
   Container              Container
        |                   |
        +-------------------+
```

Docker Compose automatically creates a default network for the application.

The Go API can connect to PostgreSQL using its service name:

```text
postgres:5432
```

Not:

```text
localhost:5432
```

Inside the Go container, `localhost` refers to the Go container itself.

### Senior-Level Follow-up

**What is the difference between host and bridge networking?**

- Bridge: Container receives an isolated network interface and communicates through a virtual bridge.
- Host: Container shares the host's network namespace, so it doesn't have its own separate container network stack.

Host networking can reduce network overhead in some cases, but reduces network isolation and changes port behavior.

---

# 6. What Are Docker Volumes?

### Interview Question
How do you persist data when containers restart?

### Answer

Container writable layers are ephemeral.

If a container is removed, data stored only in its writable layer is lost.

Docker volumes provide persistent storage independent of the container lifecycle.

Example:

```bash
docker volume create postgres_data
```

Run PostgreSQL:

```bash
docker run -d \
  --name postgres \
  -e POSTGRES_PASSWORD=secret \
  -v postgres_data:/var/lib/postgresql/data \
  postgres:16
```

Even if the container is removed, the volume can remain.

### Bind Mount vs Volume

| Bind Mount | Docker Volume |
|---|---|
| Maps a host path | Managed by Docker |
| Useful for development | Useful for persistent container data |
| Host path is explicit | Managed storage location |
| Depends on host filesystem | Docker manages the volume |

### Senior-Level Follow-up

**Do Docker volumes replace database backups?**

No.

Volumes protect data from container replacement, but they don't protect against every failure.

You still need backups, retention, off-host storage, and restoration testing.

---

# 7. What Is Docker Compose?

### Interview Question
What is Docker Compose, and when do you use it?

### Answer

Docker Compose allows us to define and run multi-container applications using a YAML file.

Example:

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      DATABASE_URL: postgres://app:password@postgres:5432/app?sslmode=disable

  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: password
      POSTGRES_DB: app
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 5

volumes:
  postgres_data:
```

Run:

```bash
docker compose up -d
```

Stop:

```bash
docker compose down
```

### Benefits

- Easy local development.
- Reproducible environments.
- Service networking.
- Environment configuration.
- Persistent volumes.

### Senior-Level Follow-up

**Does `depends_on` guarantee that a dependency is ready?**

Not by default.

It can control startup order, but readiness requires a health check and an appropriate dependency condition.

Even then, applications should implement connection retry and recovery logic because dependencies can become unavailable after startup.

---

# 8. What Is Kubernetes?

### Interview Question
What is Kubernetes, and why do we need it?

### Answer

Kubernetes is a container orchestration platform used to deploy, scale, manage, and recover containerized applications.

Docker helps package and run containers.

Kubernetes manages containers across a cluster of machines.

### Without Kubernetes

```text
Server 1
  |
  +---- Go API Container

Server 2
  |
  +---- Go API Container

Server 3
  |
  +---- Go API Container
```

We must manually manage:
- Container deployment.
- Scaling.
- Failure recovery.
- Networking.
- Configuration.

### With Kubernetes

```text
              Kubernetes Cluster
                      |
               Control Plane
                      |
                Worker Nodes
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        Pod 1       Pod 2       Pod 3
          |           |           |
          v           v           v
        Go API      Go API      Go API
```

Kubernetes provides:
- Automated scheduling.
- Self-healing.
- Horizontal scaling.
- Service discovery.
- Rolling updates.
- Configuration management.
- Resource management.

### Senior-Level Follow-up

**Does Kubernetes automatically make an application highly available?**

No.

Kubernetes provides mechanisms to improve availability, but the application and infrastructure must be designed correctly.

For example:
- Multiple replicas.
- Appropriate readiness probes.
- Pod anti-affinity.
- Multiple nodes and availability zones.
- Resilient dependencies.
- Proper resource configuration.

---

# 9. Explain Kubernetes Architecture

### Interview Question
What are the main components of Kubernetes?

### Answer

Kubernetes architecture consists of two major parts:

1. Control Plane.
2. Worker Nodes.

## Control Plane

Responsible for managing the cluster.

| Component | Responsibility |
|---|---|
| API Server | Exposes Kubernetes API |
| etcd | Stores cluster state |
| Scheduler | Assigns Pods to nodes |
| Controller Manager | Reconciles desired and actual state |
| Cloud Controller Manager | Integrates with cloud infrastructure |

## Worker Node

Runs application workloads.

| Component | Responsibility |
|---|---|
| Kubelet | Ensures assigned Pods are running |
| Container Runtime | Runs containers |
| Kube-proxy | Implements Service networking rules in common configurations |

Note: Modern Kubernetes clusters may use alternative networking implementations, so kube-proxy isn't mandatory in every cluster.

### Architecture

```text
                 Control Plane
                       |
           +-----------+-----------+
           |           |           |
           v           v           v
       API Server     etcd      Scheduler
           |
           v
      Controllers
           |
           v
      Worker Nodes
           |
      +----+----+
      |         |
      v         v
    Pod 1     Pod 2
      |         |
      v         v
   Container  Container
```

### Senior-Level Follow-up

**What happens when a worker node fails?**

The control plane detects that the node is unhealthy.

Controllers work toward the desired state.

If the workload is managed by a Deployment, Kubernetes can create replacement Pods on healthy nodes, subject to available capacity and scheduling constraints.

---

# 10. What Is a Pod, Deployment, ReplicaSet, and StatefulSet?

### Interview Question
Explain the most important Kubernetes workload resources.

### Answer

### Pod

The smallest deployable unit in Kubernetes.

A Pod contains one or more containers that share networking and can share storage volumes.

```text
Pod
 |
 +---- Go API Container
 |
 +---- Sidecar Container
```

### ReplicaSet

Ensures that a specified number of Pod replicas are running.

Example:

```text
Desired replicas: 3

Pod 1: Running
Pod 2: Running
Pod 3: Running
```

If one Pod disappears, the ReplicaSet attempts to create another.

### Deployment

Manages stateless application deployments.

It manages ReplicaSets and supports:
- Rolling updates.
- Rollbacks.
- Replica scaling.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: go-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: go-api
  template:
    metadata:
      labels:
        app: go-api
    spec:
      containers:
        - name: api
          image: my-go-api:1.0
          ports:
            - containerPort: 8080
```

### StatefulSet

Used for stateful workloads that require stable identities and persistent storage.

Examples:
- Databases.
- Stateful distributed systems.
- Some message brokers.

Unlike Deployment Pods, StatefulSet Pods have stable identities and predictable ordinal names.

### Comparison

| Resource | Purpose |
|---|---|
| Pod | Runs containers |
| ReplicaSet | Maintains replica count |
| Deployment | Manages stateless application rollout |
| StatefulSet | Manages stateful workloads |
| DaemonSet | Runs a Pod on selected nodes |
| Job | Runs tasks to completion |
| CronJob | Runs scheduled tasks |

### Senior-Level Follow-up

**Should we run PostgreSQL inside Kubernetes?**

It is possible, using StatefulSets and an operator, but it requires careful management of persistent storage, backups, failover, upgrades, and recovery.

For many applications, managed database services reduce operational complexity.

---

# 11. What Are Kubernetes Services and Ingress?

### Interview Question
How do Pods communicate with each other?

### Answer

Pods are ephemeral.

Their IP addresses can change when they are recreated.

Kubernetes Services provide stable network access to a group of Pods.

### Service Types

| Type | Purpose |
|---|---|
| ClusterIP | Internal cluster access |
| NodePort | Exposes a port on cluster nodes |
| LoadBalancer | Requests an external load balancer |
| ExternalName | Maps a Service to an external DNS name |

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: go-api
spec:
  selector:
    app: go-api
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP
```

Now other services can access the API using:

```text
http://go-api
```

### What Is Ingress?

Ingress defines HTTP/HTTPS routing rules into the cluster.

Example:

```text
api.example.com/users
        |
        v
     User Service

api.example.com/orders
        |
        v
     Order Service
```

An Ingress resource requires an Ingress Controller to implement the routing behavior.

### Senior-Level Follow-up

**What's the difference between a Service and Ingress?**

- Service: Provides stable access to Pods.
- Ingress: Defines external HTTP/HTTPS routing rules.

Ingress isn't a replacement for Services.

---

# 12. What Are ConfigMaps and Secrets?

### Interview Question
How do you manage application configuration in Kubernetes?

### Answer

Kubernetes provides ConfigMaps and Secrets.

### ConfigMap

Stores non-sensitive configuration.

Example:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: go-api-config
data:
  APP_ENV: production
  LOG_LEVEL: info
```

### Secret

Stores sensitive configuration such as:
- Database credentials.
- API keys.
- Signing keys.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: go-api-secret
type: Opaque
stringData:
  DB_PASSWORD: example-password
```

Mount them as environment variables:

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: go-api-secret
        key: DB_PASSWORD
```

### Senior-Level Follow-up

**Are Kubernetes Secrets encrypted?**

By default, Kubernetes Secret values are base64-encoded, not encrypted merely because they're stored as Secrets.

Production environments should configure encryption at rest and strict RBAC permissions.

For stronger centralized secret management, integrate with tools such as Vault or a cloud secrets manager.

---

# 13. What Are Kubernetes Resource Requests and Limits?

### Interview Question
What are CPU and memory requests and limits?

### Answer

Kubernetes uses resource requests and limits to manage resource allocation.

**Requests:**

The amount of CPU and memory the scheduler uses when deciding where to place a Pod.

**Limits:**

The maximum resource consumption allowed by the configured container limits.

Example:

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"

  limits:
    cpu: "1000m"
    memory: "512Mi"
```

### CPU

CPU is a compressible resource.

If a container reaches its CPU limit, it can be throttled.

### Memory

Memory is generally non-compressible.

If a container exceeds its memory limit, it may be terminated with an OOM kill.

### Important Kubernetes states

**OOMKilled**

Container exceeded its memory limit or was otherwise killed due to memory pressure.

**Pending**

Pod hasn't been scheduled or started successfully.

**CrashLoopBackOff**

Container repeatedly crashes and Kubernetes applies increasing restart delays.

### Senior-Level Follow-up

**What happens if CPU requests are too low?**

The scheduler may overcommit nodes relative to actual workload requirements.

Under contention, the application may experience CPU starvation or throttling.

Proper sizing requires measuring real workload behavior.

---

# 14. Explain Liveness, Readiness, and Startup Probes

### Interview Question
What's the difference between Kubernetes health probes?

### Answer

Kubernetes supports three important probes.

### Liveness Probe

Checks whether the container should be restarted.

If the liveness probe repeatedly fails, Kubernetes restarts the container.

### Readiness Probe

Checks whether the application is ready to receive traffic.

If readiness fails, the Pod is removed from the ready endpoints of its Service.

The container isn't necessarily restarted.

### Startup Probe

Allows slow-starting applications time to initialize before liveness and readiness checks become active.

### Example for a Go API

```yaml
startupProbe:
  httpGet:
    path: /health/startup
    port: 8080
  failureThreshold: 30
  periodSeconds: 5

readinessProbe:
  httpGet:
    path: /health/ready
    port: 8080
  periodSeconds: 5

livenessProbe:
  httpGet:
    path: /health/live
    port: 8080
  periodSeconds: 10
```

### Important distinction

Don't make liveness depend directly on every external dependency.

For example, if PostgreSQL becomes temporarily unavailable, restarting every Go API instance repeatedly may make the incident worse.

Readiness can reflect whether the instance should receive traffic, while liveness should detect whether the application itself is irrecoverably unhealthy.

### Senior-Level Follow-up

**What should happen during graceful shutdown?**

The application should:
1. Stop accepting new work.
2. Become unready.
3. Allow traffic routing to update.
4. Finish in-flight requests within a deadline.
5. Close resources.
6. Exit.

This is especially important for Go services handling HTTP requests and background workers.

---

# 15. What Is Kubernetes HPA?

### Interview Question
How does Kubernetes automatically scale application instances?

### Answer

HPA stands for Horizontal Pod Autoscaler.

It adjusts the number of Pod replicas based on observed metrics.

Example:

```text
Normal Traffic:
3 Pods

High Traffic:
8 Pods

Low Traffic:
2 Pods
```

Example configuration:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: go-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: go-api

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

### How does it work?

Kubernetes monitors metrics and compares them with the configured target.

For resource utilization, the autoscaler uses the observed average utilization across Pods.

### Senior-Level Follow-up

**Is CPU always the best scaling metric?**

No.

For a queue-based worker, CPU might be low even when the queue is growing.

Better metrics could include:
- Queue depth.
- Consumer lag.
- Queue age.
- Requests per second.
- Concurrent requests.

Custom or external metrics can be used when the workload requires them.

---

# 16. What Are Rolling Updates and Deployment Strategies?

### Interview Question
How do you deploy a new version without causing downtime?

### Answer

Kubernetes Deployments support rolling updates.

Instead of replacing every old Pod simultaneously, Kubernetes gradually replaces them.

```text
Version 1: 3 Pods

     |
     v

Version 1: 2 Pods
Version 2: 1 Pod

     |
     v

Version 1: 1 Pod
Version 2: 2 Pods

     |
     v

Version 2: 3 Pods
```

Configuration:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

This allows one additional Pod during the rollout while preventing the configured Deployment from intentionally reducing availability below the desired replica count.

### Other deployment strategies

**Blue-Green Deployment**

Maintain two environments:

- Blue: Current production version.
- Green: New version.

Switch traffic after validating Green.

**Canary Deployment**

Release the new version to a small percentage of traffic first.

Example:

```text
90% → Version 1
10% → Version 2
```

If metrics are healthy, gradually increase traffic to Version 2.

### Senior-Level Follow-up

**Can rolling deployments cause database compatibility problems?**

Yes.

During a rolling deployment, old and new application versions may run simultaneously.

Database changes should generally follow an expand-and-contract approach:

1. Add backward-compatible schema changes.
2. Deploy application code that supports the transition.
3. Migrate data if necessary.
4. Remove old schema elements only after old code is gone.

---

# 17. What Is Helm?

### Interview Question
What is Helm, and why do teams use it?

### Answer

Helm is a package manager for Kubernetes.

It helps define, configure, and deploy Kubernetes applications using reusable charts.

Instead of maintaining many separate YAML files for each environment, we can use templates and values.

Example:

```text
my-go-api/
    |
    +---- Chart.yaml
    |
    +---- values.yaml
    |
    +---- templates/
             |
             +---- deployment.yaml
             |
             +---- service.yaml
             |
             +---- ingress.yaml
```

Example values:

```yaml
replicaCount: 3

image:
  repository: my-go-api
  tag: "1.0"

service:
  port: 80
```

Deploy:

```bash
helm install my-api ./my-go-api
```

Upgrade:

```bash
helm upgrade my-api ./my-go-api
```

Rollback:

```bash
helm rollback my-api 1
```

### Senior-Level Follow-up

**Why use Helm instead of copying YAML files?**

Helm supports:
- Reusable templates.
- Environment-specific values.
- Versioned releases.
- Release history.
- Rollbacks.

However, templates can become complicated, so keep charts maintainable.

---

# 18. What Is Infrastructure as Code?

### Interview Question
What is Infrastructure as Code, and why use Terraform?

### Answer

Infrastructure as Code (IaC) means defining infrastructure using configuration files rather than manually creating resources.

Terraform is commonly used to provision and manage infrastructure.

Example:

Instead of manually creating:
- Virtual machines.
- Networks.
- Load balancers.
- Databases.
- Kubernetes clusters.

We define the desired infrastructure in code.

### Terraform Example

```hcl
resource "aws_instance" "api_server" {
  ami           = "ami-example"
  instance_type = "t3.micro"

  tags = {
    Name = "go-api-server"
  }
}
```

Typical workflow:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

### Important concepts

**Provider**

Connects Terraform to an infrastructure platform.

**Resource**

Represents infrastructure to manage.

**State**

Tracks the relationship between Terraform configuration and managed infrastructure.

**Plan**

Shows the proposed changes before applying them.

### Senior-Level Follow-up

**Why is Terraform state important?**

Terraform state records managed resource information and helps Terraform determine what needs to change.

In team environments, use remote state with appropriate locking and access controls.

Protect state because it may contain sensitive information.

---

# 19. How Do You Design a CI/CD Pipeline?

### Interview Question
Explain how you would build a CI/CD pipeline for a Go microservice.

### Answer

CI/CD automates testing, building, and deploying applications.

**Continuous Integration (CI)** verifies changes whenever developers push code or open pull requests.

**Continuous Delivery/Deployment (CD)** automates preparing or releasing the application.

### Example Pipeline

```text
Developer Push
      |
      v
GitHub / GitLab
      |
      v
   CI Pipeline
      |
      +---- gofmt
      |
      +---- go vet
      |
      +---- golangci-lint
      |
      +---- Unit Tests
      |
      +---- Integration Tests
      |
      +---- Security Scanning
      |
      v
Build Docker Image
      |
      v
Push to Registry
      |
      v
Deploy to Staging
      |
      v
Smoke / E2E Tests
      |
      v
Production Deployment
      |
      v
Monitoring
```

### Important practices

1. Use immutable image tags.
2. Avoid deploying `latest` in production.
3. Run automated tests before deployment.
4. Scan dependencies and container images.
5. Separate environments.
6. Use secrets management.
7. Support rollback.
8. Monitor deployments.

### Example Go CI commands

```bash
gofmt -w .
go vet ./...
go test ./...
go test -race ./...
go build ./...
```

### Senior-Level Follow-up

**How do you prevent a bad deployment from affecting all users?**

Use progressive deployment strategies such as canary or blue-green deployments.

Monitor:
- Error rate.
- Latency.
- Resource utilization.
- Business metrics.

Automatically stop or roll back a release when predefined health criteria are violated.

---

# 20. What Are the Main Cloud Computing Concepts?

### Interview Question
What should a backend engineer understand about cloud infrastructure?

### Answer

Cloud computing provides infrastructure and services on demand.

The three common service models are:

| Model | Description | Example |
|---|---|---|
| IaaS | Infrastructure as a Service | Virtual machines |
| PaaS | Platform as a Service | Managed application platforms |
| SaaS | Software as a Service | Ready-to-use applications |

### Important Cloud Components

| Component | Purpose |
|---|---|
| Compute | Run applications |
| Object Storage | Store files and objects |
| Managed Database | Database infrastructure |
| Load Balancer | Distribute traffic |
| VPC | Isolated network |
| IAM | Identity and permissions |
| DNS | Domain resolution |
| CDN | Cache and distribute content |
| Secrets Manager | Securely manage credentials |
| Monitoring | Collect infrastructure and application metrics |

### Examples using AWS

Amazon Web Services provides:

| Requirement | AWS Service |
|---|---|
| Virtual machines | EC2 |
| Kubernetes | EKS |
| Object storage | S3 |
| Relational database | RDS |
| Managed PostgreSQL-compatible database | Aurora |
| Managed Redis-compatible cache | ElastiCache |
| Load balancing | Elastic Load Balancing |
| Networking | VPC |
| DNS | Route 53 |
| Monitoring | CloudWatch |
| Secrets | Secrets Manager |

### Senior-Level Follow-up

**What's the difference between a managed database and running PostgreSQL yourself on a VM?**

A managed database handles many operational responsibilities, such as infrastructure maintenance, backups, and supported failover capabilities.

Running PostgreSQL yourself provides more control but requires more operational responsibility.

The right choice depends on cost, control, compliance, and operational expertise.

---

# 21. How Do You Troubleshoot Kubernetes in Production?

### Interview Question
A Kubernetes application isn't working. How do you investigate?

### Answer

I follow a structured troubleshooting process.

### Step 1: Check Pods

```bash
kubectl get pods
```

Look for:

- Pending.
- CrashLoopBackOff.
- ImagePullBackOff.
- OOMKilled.
- Running but not Ready.

### Step 2: Describe the Pod

```bash
kubectl describe pod <pod-name>
```

Check:
- Events.
- Scheduling failures.
- Image pulling.
- Probe failures.
- Resource constraints.

### Step 3: Check Logs

```bash
kubectl logs <pod-name>
```

For previous crashed containers:

```bash
kubectl logs <pod-name> --previous
```

### Step 4: Check Deployment

```bash
kubectl get deployments

kubectl describe deployment go-api
```

### Step 5: Check Services and Endpoints

```bash
kubectl get services

kubectl get endpointslices
```

Check whether the Service has healthy endpoints.

### Step 6: Check Resource Usage

```bash
kubectl top pods

kubectl top nodes
```

### Step 7: Check Configuration

Verify:
- ConfigMaps.
- Secrets.
- Environment variables.
- Network policies.
- Service DNS.
- Database connectivity.

### Common Problems

| Problem | Possible Cause |
|---|---|
| CrashLoopBackOff | Application crashes repeatedly |
| ImagePullBackOff | Invalid image or registry credentials |
| Pending | Insufficient resources or scheduling constraints |
| OOMKilled | Memory limit exceeded |
| Readiness failure | Application isn't ready |
| Connection refused | Application isn't listening or port is incorrect |
| Service unavailable | No ready endpoints or networking problem |

### Senior-Level Follow-up

**A Pod is Running, but users receive HTTP 503. What would you check?**

Running doesn't necessarily mean Ready.

I'd check:

1. Pod readiness.
2. Service selectors.
3. EndpointSlices.
4. Ingress configuration.
5. Application port.
6. Network policies.
7. Application logs.
8. Dependency availability.

---

# 22. What Are the Best Practices for Production Deployments?

### Interview Question
How would you deploy a Go microservice safely to production?

### Answer

I'd organize deployment into several stages.

### 1. Build

- Compile the Go application.
- Run tests.
- Build a minimal Docker image.
- Scan dependencies and image vulnerabilities.

### 2. Configuration

- Externalize configuration.
- Store secrets securely.
- Use environment-specific settings.
- Avoid hardcoded infrastructure addresses.

### 3. Deployment

- Deploy using Kubernetes Deployment.
- Configure resource requests and limits.
- Configure health probes.
- Use multiple replicas.
- Apply rolling or canary deployment.

### 4. Database Migration

Use backward-compatible migrations.

Avoid deploying a schema change that immediately breaks currently running application instances.

### 5. Health Verification

Check:

- Readiness.
- Error rate.
- Latency.
- CPU and memory.
- Dependency connectivity.
- Business-critical operations.

### 6. Rollback

Have a documented rollback strategy.

Remember that rolling back application code doesn't automatically reverse database migrations safely.

### Senior-Level Follow-up

**What if the new version starts successfully but introduces higher latency?**

I wouldn't consider the deployment successful just because the Pods are running.

I'd compare application metrics before and after deployment.

If latency or error rates exceed agreed thresholds, stop the rollout and investigate or roll back.

---

# Real-World Scenario — Deploying Your Go Microservice

Imagine you have a Go service with:

```text
Go API
PostgreSQL
Redis
Kafka
```

You need to deploy it to Kubernetes.

### Question 1: What components would you create?

A reasonable starting point:

```text
Kubernetes
    |
    +---- Deployment
    |
    +---- Service
    |
    +---- ConfigMap
    |
    +---- Secret
    |
    +---- HPA
    |
    +---- Ingress
```

You may also need:
- ServiceAccount.
- NetworkPolicy.
- PodDisruptionBudget.
- PersistentVolumeClaim for workloads requiring persistent storage.

### Question 2: How would you configure the application?

Example:

```yaml
containers:
  - name: go-api
    image: registry.example.com/go-api:1.0.0

    ports:
      - containerPort: 8080

    resources:
      requests:
        cpu: "250m"
        memory: "256Mi"

      limits:
        cpu: "1000m"
        memory: "512Mi"

    readinessProbe:
      httpGet:
        path: /health/ready
        port: 8080

    livenessProbe:
      httpGet:
        path: /health/live
        port: 8080
```

### Question 3: What if PostgreSQL becomes unavailable?

The Go service should:

1. Apply connection timeouts.
2. Avoid unlimited retries.
3. Stop accepting work it cannot safely process.
4. Expose appropriate readiness behavior.
5. Log and measure database failures.
6. Recover when PostgreSQL becomes available.

Don't make liveness fail simply because PostgreSQL is unavailable.

### Question 4: How would you scale the application?

Use HPA based on CPU, memory, or suitable custom metrics.

But remember:

Scaling API Pods doesn't automatically scale PostgreSQL, Redis, or Kafka.

Each dependency needs its own capacity strategy.

---

# Part 16 — Quick Assessment

Try answering these questions without looking at the explanations.

1. What is DevOps?
2. What's the difference between a Docker image and container?
3. Why do we use multi-stage Docker builds?
4. Why should production containers run as non-root?
5. Explain Docker bridge networking.
6. What's the difference between volumes and bind mounts?
7. What is Docker Compose?
8. What's the difference between Docker and Kubernetes?
9. Explain Kubernetes control plane components.
10. What's the difference between Pod, Deployment, and StatefulSet?
11. What's the difference between Service and Ingress?
12. What's the difference between ConfigMap and Secret?
13. Explain CPU requests and limits.
14. What's the difference between liveness and readiness?
15. What is HPA?
16. Explain rolling, blue-green, and canary deployments.
17. What is Helm?
18. What is Terraform state?
19. How do you troubleshoot CrashLoopBackOff?
20. How would you safely deploy a Go microservice to production?

---

**Next:** [Part 17 — Observability, Monitoring & Incident Management](part-17-observability-monitoring-and-incident-management.md)
