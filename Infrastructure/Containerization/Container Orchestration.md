<h1 align='center'>Container Orchestration</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Container orchestration automates deploying, scaling, networking and healing containers across a cluster of machines. A [container engine](./Container%20Engines.md) such as Docker runs containers on a single host. An orchestrator decides where they run, restarts them when they fail, and scales them with demand. **Kubernetes** is the most widely used orchestrator and the focus of this doc. Others include Docker Swarm and HashiCorp Nomad.

Kubernetes, also known as _K8s_ or _kube_, was originally developed at Google and is now maintained by the Cloud Native Computing Foundation (CNCF). Kubernetes and Docker are complementary, not alternatives: Docker builds images and runs containers, while Kubernetes orchestrates those containers across many machines.

## Kubernetes components

> A Kubernetes **Cluster** is a set of worker machines, called **Nodes**, that run containerized applications. Every Cluster has at least one worker Node.
>
> Worker Nodes host the **Pods** that make up the application workload. The **Control Plane** manages the worker Nodes and the Pods. In production, the Control Plane usually runs on several machines and a Cluster has several Nodes, for fault tolerance and high availability.

<p align="center">
  <img alt="Kubernetes cluster architecture" src="https://user-images.githubusercontent.com/47757441/213886253-a9ce21d2-ab9c-464d-a255-48f1aa38c9ec.png" width="600">
</p>

- **Pod**: the smallest deployable unit in Kubernetes. A Pod has one or more containers that share storage and network resources, plus a spec for how to run them (the name comes from a pod of whales or a pea pod). Each Pod should run a single microservice, with one or more containers. Don't put several microservices in one Pod, or they can't scale independently.
- **Node**: a physical or virtual machine in the Cluster (1 Node = 1 machine). Nodes are interchangeable, and developers rarely address them directly except for maintenance. Each Node can run many Pods.
- **Namespaces**: isolate groups of resources within a single Cluster. For example, an organization can use one Cluster for development, testing and production, with a namespace for each. RBAC roles can be scoped to a namespace, so each team only gets the permissions it needs.
- **Cluster**: a set of Nodes managed by the Control Plane. Clusters make it easy to deploy, move and manage applications, and to scale by adding or removing Nodes with the same configuration.
- **Control Plane**: makes global decisions about the Cluster (e.g. scheduling) and detects and responds to Cluster events (e.g. starting a new Pod when a Deployment has fewer replicas than requested). It deploys containers and manages their lifecycle.
- **Node Components**: run on every Node, keep its Pods running and provide the Kubernetes runtime environment.
  - _kubelet_: makes sure the containers described in the PodSpecs assigned to its Node are running and healthy.
  - _kube-proxy_: maintains network rules on the Node, so that traffic from inside or outside the Cluster reaches the right Pods.
  - _container runtime_: the software that runs the containers. Kubernetes supports _containerd_, CRI-O, and any other implementation of the Kubernetes CRI (Container Runtime Interface). Docker Engine can no longer be used directly as a runtime (_dockershim_ was removed), but images built with Docker run on any CRI runtime.
- **Control Plane Components**: can run on any machine in the Cluster. For simplicity, setup scripts usually start them all on the same machine and don't run user containers there.
  - _kube-apiserver_: exposes the Kubernetes API. It's the front end of the Control Plane and scales horizontally, by running more instances.
  - _etcd_: consistent and highly available key-value store that holds all Cluster data.
  - _kube-scheduler_: watches for new Pods with no assigned Node, and selects a Node for them to run on.
  - _kube-controller-manager_: runs the controller processes, which move the current state of the Cluster toward the desired state.
  - _cloud-controller-manager_: links the Cluster to a cloud provider's API, and keeps the components that interact with the cloud separate from those that only interact with the Cluster.

## Kubernetes objects

Persistent entities stored in the Cluster (`etcd`) and managed through the Kubernetes API, usually written in **YAML**. Every object has `apiVersion`, `kind`, and `metadata` (such as `name` and `labels`), and usually a `spec` (desired state) and `status` (observed state). A **resource** is the type or API endpoint (e.g., `deployments`), while an **object** is a specific instance of it (e.g., `calculator-deployment`). Cluster components (such as `kubelet` or `etcd`) and individual containers inside a Pod are not standalone objects; [Custom Resources](#custom-resources-and-crds) are.

A **workload** is any application running on Kubernetes, executing inside one or more Pods. Because bare Pods are ephemeral and aren't recreated when they fail, you normally manage them through **workload resources**—higher-level objects whose controllers maintain a set of Pods for you: **Deployment** (which manages **ReplicaSets**), **StatefulSet**, **DaemonSet**, **Job** and **CronJob**. Infrastructure agents run via a **DaemonSet** (such as log collectors or security sensors) are workloads too. Other objects—such as **Service**, **Ingress**, **ConfigMap**, **Secret** and **PVC**—aren't workloads themselves; they provide networking, configuration or storage for workloads.

  - **Deployment**: despite the name, it doesn't refer to deploying an application in general. A Deployment declares the desired state of a set of Pods, and its controller changes the current state to match it. It manages ReplicaSets and provides declarative updates to Pods, such as rolling updates. Use Deployments instead of ReplicaSets directly, unless you need a custom update orchestration.
    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: calculator-deployment
      labels:
        app: calculator-app
    spec:           # 'spec' properties are specific to the resource 'kind'
      replicas: 1   # Ensures there is always a stable set of running Pods
      selector:
        matchLabels:
          app: calculator-app
      template:
        metadata:
          labels:
            app: calculator-app
        spec:
          containers:
          - name: calculator-app
            image: pexers/calculator:latest
            imagePullPolicy: Always   # Always pull the image from the registry when starting a container
            ports:
            - containerPort: 8080     # The actual port where the container is running (=targetPort)
    ```
  - **Service**: Pods are created and destroyed to match the desired state of the Cluster, and each new Pod gets a new IP address. A Service gives a set of Pods a stable IP address and DNS name, so clients don't need to track Pod IPs. It finds its Pods by their labels, using `spec.selector`. When it targets several Pod replicas, it also spreads the traffic across them, like a load balancer. A _headless_ Service has `spec.clusterIP` set to _None_: it gets no Cluster IP, and DNS returns the Pod IPs directly.
    There are four types of Services:
      - _ClusterIP_ (default): internal clients send requests to a stable internal IP address.
        ```yaml
        apiVersion: v1
        kind: Service
        metadata:
          name: addition
          labels:
            app: addition-app
        spec:
          type: ClusterIP     # No external IP exposed, only internal
          selector: 
            app: addition-app
          ports:
          - protocol: TCP
            port: 80          # The exposed port within the Cluster
            targetPort: 8080  # The actual port where the container is running (=containerPort)
        ```
      - _LoadBalancer_: the standard way to expose a Service to the internet. The cloud provider creates a network load balancer, and clients send requests to its external IP address.
        ```yaml
        apiVersion: v1
        kind: Service
        metadata:
          name: calculator-service
          labels:
            app: calculator-app
        spec:
          type: LoadBalancer  # Exposes an external IP
          selector: 
            app: calculator-app
          ports:
          - protocol: TCP
            port: 80          # The exposed port outside/within the Cluster
            targetPort: 8080  # The actual port where the container is running (=containerPort)
        ```
      - _NodePort_: opens the same port on every Node of the Cluster and forwards the traffic sent to it to the Service. Downsides: (i) only one Service per port and (ii) ports must be in the 30000–32767 range by default.
      - _ExternalName_: maps the Service to an external DNS name. Instead of a Cluster IP, the Cluster DNS returns a CNAME record with the value of the `externalName` attribute.
  - **Ingress**: an API object that manages external access to the Services in a Cluster, typically HTTP. It needs an Ingress controller, such as Traefik, HAProxy or the F5 NGINX Ingress Controller, which is exposed through a NodePort or LoadBalancer Service and acts as a proxy. The community _ingress-nginx_ controller is retired. Rules route requests to different Services based on the host and URL path. The Ingress API is frozen, and Kubernetes now recommends the [Gateway API](https://gateway-api.sigs.k8s.io/) instead.
    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: Ingress
    metadata:
      name: calculator-ingress
    spec:
      ingressClassName: traefik   # The Ingress controller that handles this Ingress
      rules:
      - http:
          paths:  # Proxy incoming requests to internal services
          - path: /addition
            pathType: Prefix
            backend:
              service: 
                name: addition
                port:
                  number: 80    # The exposed port within the Cluster
          - path: /division
            pathType: Prefix
            backend:
              service: 
                name: division
                port:
                  number: 80    # The exposed port within the Cluster
    ```
  - **StatefulSet**: runs stateful applications, such as databases, and gives each Pod a stable identity, network name and its own persistent storage. Many teams still run databases outside the Cluster, as managed cloud services, because stateful workloads need extra operational work such as backups, upgrades and failover. [Operators](#operators) can automate that work inside the Cluster.
  - **DaemonSet**: runs a copy of a Pod on all (or some) Nodes. When Nodes join the Cluster, Pods are added to them. When Nodes leave, their Pods are garbage collected. Deleting a DaemonSet deletes the Pods it created.
  - **Job**: creates one or more Pods and retries them until a given number of them finish successfully. Then the Job is complete. A Job can run Pods in parallel, and deleting it deletes the Pods it created. A **CronJob** creates Jobs on a repeating schedule, written in cron format.
  - **PersistentVolume (PV)** and **PersistentVolumeClaim (PVC)**: a PV is a piece of storage in the Cluster, such as a cloud disk, whose lifecycle is independent of any Pod. A Pod requests storage through a PVC, which states the size and access mode it needs, and Kubernetes binds the PVC to a matching PV. A _StorageClass_ lets Kubernetes create PVs on demand (_dynamic provisioning_).

### Init containers

Init containers run before the application containers start. They run one after another, and each must finish successfully before the next one starts. They exist to prepare the environment for the workload.

You could add this setup logic to the application image instead, but that gives the image another responsibility. Setup often has several steps, each with its own dependencies, and adding them all to the main image quickly makes it bloated and hard to maintain.

Use cases:
- Block app startup until another system is available, such as a database.
- Fetch encrypted secrets from a vault and write them to the file system.

### ConfigMaps and Secrets

ConfigMaps and Secrets keep configuration out of container images, so the same image can run in any environment. Pods can use them as environment variables or as files mounted in a volume.
- **ConfigMap**: stores non-confidential data as key-value pairs.
- **Secret**: stores sensitive data, such as passwords, tokens and keys. By default, Secrets are only base64-encoded, **not encrypted**, and are stored unencrypted in etcd. Enable [encryption at rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/) and restrict access to Secrets with RBAC.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: calculator-config
data:
  LOG_LEVEL: info
---
apiVersion: v1
kind: Secret
metadata:
  name: calculator-secret
type: Opaque
stringData:           # Written as plain text, stored base64-encoded under 'data'
  DB_PASSWORD: changeme
```

```yaml
# In the Deployment's container spec, load all keys as environment variables
containers:
- name: calculator-app
  image: pexers/calculator:latest
  envFrom:
  - configMapRef:
      name: calculator-config
  - secretRef:
      name: calculator-secret
```

### Health probes

The kubelet runs probes against each container to check its health. A probe can send an HTTP request, open a TCP connection, run a command inside the container, or call a gRPC health check.
- **Liveness probe**: checks whether the container still works. If it fails, the kubelet restarts the container.
- **Readiness probe**: checks whether the container can serve requests. If it fails, the Pod stops receiving traffic from Services until it passes again. The container isn't restarted.
- **Startup probe**: checks whether the application has finished starting. The other probes wait until it succeeds, so the liveness probe doesn't kill slow-starting apps.

```yaml
# In the Deployment's container spec
containers:
- name: calculator-app
  image: pexers/calculator:latest
  readinessProbe:
    httpGet:
      path: /ready
      port: 8080
    periodSeconds: 5
  livenessProbe:
    httpGet:
      path: /healthz
      port: 8080
    periodSeconds: 10
    failureThreshold: 3   # Restart after 3 consecutive failures
```

### Resource requests and limits

- **Request**: the CPU and memory reserved for a container. The scheduler only places a Pod on a Node with enough unreserved resources for the requests of all its containers.
- **Limit**: the most a container can use. A container that goes over its CPU limit is throttled. A container that goes over its memory limit is killed (_OOMKilled_).

CPU is measured in cores (`500m` is half a core) and memory in bytes (`256Mi` is 256 mebibytes).

```yaml
# In the Deployment's container spec
containers:
- name: calculator-app
  image: pexers/calculator:latest
  resources:
    requests:
      cpu: 250m
      memory: 128Mi
    limits:
      memory: 256Mi
```

Based on these values, Kubernetes assigns every Pod a **Quality of Service (QoS)** class:
- **Guaranteed**: every container sets both CPU and memory requests and limits, and `request == limit` for each. Guaranteed Pods are the last to be evicted under Node resource pressure, but they can't burst above their CPU limit.
- **Burstable**: at least one container sets a CPU or memory request or limit, without meeting the Guaranteed rule (like the example above).
- **BestEffort**: no container sets any CPU or memory requests or limits. BestEffort Pods are evicted first when a Node runs out of resources.

## Networking

### CNI and Network Policies

Every Pod in a Cluster gets its own IP address and can reach any other Pod directly without NAT. **Container Network Interface (CNI)** plugins implement this Pod network (e.g., Cilium, Calico, Flannel).

By default, all Pods can talk to each other. A **NetworkPolicy** restricts incoming (ingress) and outgoing (egress) traffic at Layer 3 and Layer 4 using Pod labels, namespaces and IP blocks, like firewall rules enforced by the CNI plugin. Services handle internal discovery and load balancing, while Ingress and the Gateway API handle external HTTP and TCP traffic (see [Kubernetes objects](#kubernetes-objects)).

### Service Mesh

A **service mesh** is a dedicated infrastructure layer that manages service-to-service (_east-west_) communication inside a Cluster, or across multiple Clusters. It moves cross-cutting networking concerns out of application code, so teams don't have to reimplement them in every language and service. Common implementations include **Istio** (Envoy-based, supports sidecar and ambient modes), **Linkerd** (lightweight Rust proxy) and **Cilium** (eBPF-based CNI with built-in sidecarless mesh features).

Core capabilities:
- **Traffic management**: weighted traffic splitting (e.g., for canary releases), retries, timeouts, circuit breaking and fault injection.
- **Security**: automatic **mutual TLS (mTLS)** between workloads (both sides authenticate each other using short-lived certificates) and Layer 7 authorization policies (e.g., allowing service A to call only `GET /orders` on service B).
- **Observability**: automatic metrics (latency, traffic, errors), access logs and distributed trace propagation without changing application code (see [Telemetry](../Observability/Telemetry.md)).

A service mesh splits into two layers:
- **Data plane**: lightweight network proxies (such as Envoy) that intercept traffic between Pods and enforce routing and security policies.
- **Control plane**: distributes configuration to the data plane, issues and rotates mTLS certificates, and collects telemetry.

There are two main data plane models:
- **Sidecar mode**: injects a proxy container into every Pod alongside the application container. It gives strong per-Pod isolation, but adds CPU and memory overhead to every Pod and requires restarting Pods when upgrading proxies.
- **Sidecarless (ambient) mode**: runs proxies at the Node level (often using eBPF in the Linux kernel for Layer 4 mTLS) with optional shared Layer 7 proxies per namespace or workload. It lowers resource overhead and decouples proxy upgrades from application Pods.

A service mesh adds operational complexity and latency overhead, so small clusters with a few services rarely need one.

### Request Flow

Example of an HTTPS request (`https://api.example.com/orders`) traveling from a client on the internet to an application container inside a Pod:

```text
Internet Client
  │  (DNS -> Load Balancer IP)
  ▼
Cloud Load Balancer
  ▼
Ingress Controller / Gateway
  ▼
Service (kube-proxy / CNI)
  ▼
NetworkPolicy (CNI)
  ▼
Service Mesh Proxy (optional)
  ▼
Application Container (Pod)
```

1. **DNS**: resolves `api.example.com` to the public IP of the external load balancer (see [Domain Name System](../../Networking/Domain%20Name%20System.md)).
2. **Cloud Load Balancer**: provisioned by a `LoadBalancer` Service; distributes traffic to a worker Node (via a NodePort, or directly to Pod IPs in VPC-native clusters).
3. **Ingress Controller / Gateway** (e.g., NGINX, Envoy Gateway): terminates TLS and routes the request by host and path (`/orders`) to the target internal Service (`orders-svc`).
4. **Service & kube-proxy / CNI**: translates the Service's virtual IP (`ClusterIP`) to a healthy backend Pod IP from its _EndpointSlice_, and the CNI routes the packet to the Node running that Pod.
5. **NetworkPolicy**: enforced by the CNI plugin on the destination Node to allow or drop the traffic at Layer 3/Layer 4.
6. **Service Mesh Proxy** _(optional)_: verifies mTLS, applies Layer 7 policies (such as authorization) and records telemetry before forwarding the request over localhost.
7. **Application Container**: receives the request on its listening port inside the Pod and sends the response back along the same path.

## Cluster Operations

### Autoscaling

Kubernetes can scale resources automatically instead of manually. It adds resources to handle peaks in demand, and removes them when they're not needed to save costs.
- **Horizontal Pod Autoscaling (HPA)**: changes the number of Pod replicas of a workload (such as a Deployment or StatefulSet) to match demand, based on metrics such as CPU usage. It isn't enabled by default: you create a HorizontalPodAutoscaler object for each workload, and the Cluster needs a metrics source, such as metrics-server, for CPU and memory metrics. Each Pod runs a single instance of the application, so scaling horizontally means running more Pods.
- **Vertical Pod Autoscaling (VPA)**: changes the CPU and memory requests and limits of Pods to match their actual usage. It's useful for workloads that can't scale horizontally. VPA is an add-on, not part of core Kubernetes. It applies new values by recreating Pods, or by resizing them in place where supported. Don't use it with HPA on the same CPU or memory metrics.
- **Cluster Autoscaling**: changes the number of Nodes using tools such as Cluster Autoscaler, Karpenter, or built-in autoscaling in managed services like GKE. It adds Nodes when Pods can't be scheduled due to lack of resources, and removes underused Nodes when their Pods can run elsewhere.

### Priority, Preemption and Eviction

Pods can be terminated before they finish for three different reasons, each controlled by a different mechanism:

- **Priority and Preemption**: a **PriorityClass** assigns an integer priority to Pods (default is `0`). Built-in classes like `system-node-critical` and `system-cluster-critical` reserve the highest values for critical system workloads (such as CNI, DNS or security DaemonSets). When a higher-priority Pod cannot fit on any Node, `kube-scheduler` **preempts** (terminates) lower-priority Pods to free space. Setting `preemptionPolicy: Never` on a PriorityClass lets Pods queue ahead of lower-priority Pods without preempting already-running Pods.
- **Node-pressure eviction**: when a Node runs low on memory, disk or PIDs, `kubelet` evicts Pods to keep the Node stable. It evicts in [QoS class](#resource-requests-and-limits) order: `BestEffort` first, then `Burstable`, and `Guaranteed` last.
- **Voluntary disruptions**: planned actions such as Node drains, Cluster upgrades and Cluster Autoscaler scale-down. A **PodDisruptionBudget (PDB)** limits how many Pods of a replicated workload can be down at once (`minAvailable` or `maxUnavailable`). Autoscalers also honor opt-out annotations on Pods (such as `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"` or `karpenter.sh/do-not-disrupt: "true"`).

| Mechanism | Trigger | Handled by | What protects a Pod |
| --- | --- | --- | --- |
| **Preemption** | Higher-priority Pod needs room | `kube-scheduler` | Higher `PriorityClass` (cannot outrank `system-node-critical`) |
| **Node-pressure eviction** | Node low on memory or disk | `kubelet` | `Guaranteed` QoS class |
| **Voluntary disruption** | Scale-down, drain, upgrade | Autoscaler / Eviction API | `PodDisruptionBudget`, scale-down opt-out annotations |

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority-nonpreempting
value: 100000
preemptionPolicy: Never   # Queue ahead of lower-priority Pods, but don't evict running ones
description: "Priority class for workloads that should avoid preemption without displacing others."
```

### Pod Security Admission

**Pod Security Admission (PSA)** is the built-in admission controller that checks Pods against the **Pod Security Standards** before they're created. It replaced the removed _PodSecurityPolicy_. The standards define three policy levels:
- **Privileged**: no restrictions. Only for trusted system workloads, such as networking or storage plugins.
- **Baseline**: blocks known privilege escalations, such as privileged containers, sharing the host's network or process namespaces, and `hostPath` volumes, while still running most applications unchanged.
- **Restricted**: follows hardening best practices. Containers must run as a non-root user, disallow privilege escalation, drop all Linux capabilities and use the `RuntimeDefault` seccomp profile.

Policies are applied per namespace with labels, in three modes:
- **enforce**: Pods that violate the policy are rejected.
- **audit**: violations are recorded in the audit log, but allowed.
- **warn**: the user gets a warning, but the Pod is allowed.

Only Pods are rejected by `enforce`. A Deployment with a non-compliant Pod template is still created, but its Pods are not, while `audit` and `warn` also flag the Deployment itself. A common rollout is to set `warn` and `audit` to the target level first, fix the violations, and then turn on `enforce`.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: calculator
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
```

```yaml
# In the Deployment's Pod spec, a container that complies with the restricted level
containers:
- name: calculator-app
  image: pexers/calculator:latest
  securityContext:
    runAsNonRoot: true
    allowPrivilegeEscalation: false
    capabilities:
      drop: ["ALL"]
    seccompProfile:
      type: RuntimeDefault
```

PSA only checks Pod settings. For more specific rules, such as allowing images only from trusted registries, use a policy engine like Kyverno or OPA Gatekeeper, or the built-in _ValidatingAdmissionPolicy_ (see [Policy-as-Code](#platform-and-architecture-patterns)).

### Multi-tenancy

Kubernetes has no single definition of a "tenant". It depends on whether the Cluster is shared by several teams or by several customers. Tenants are usually isolated with namespaces, RBAC, resource quotas, [network policies](#cni-and-network-policies) and [Pod Security Admission](#pod-security-admission) levels.

In multi-team tenancy, a tenant is usually a team. Each team deploys a small number of workloads, which grows with the complexity of its service. The definition of "team" can be fuzzy, as teams may be grouped into divisions or split into smaller teams.

In multi-customer tenancy, teams deploy dedicated workloads for each client. A tenant is then a group of users who share a workload. It can be as large as an entire company, or as small as a single team at that company.

## Extending Kubernetes

Kubernetes relies on automated control loops to keep the Cluster matching its declared configuration, and lets you extend its API with custom resource types and automation.

### Controllers

A **controller** watches the Kubernetes API for changes to resources and runs a **reconciliation loop**:
1. Read the desired state from a resource's `spec`.
2. Observe the actual state in the Cluster (or an external system).
3. Take actions to narrow the gap between actual and desired state.
4. Record the observed outcome in the resource's `status`.

Reconciliation is **level-triggered**: a controller reacts to the current state rather than relying on a sequence of individual events. Because a reconcile can fire repeatedly (on periodic resyncs, updates or Pod restarts), controller logic should be **idempotent** and safe to retry.

Built-in controllers (such as the Deployment, ReplicaSet and Job controllers) run inside _kube-controller-manager_.

### Custom Resources and CRDs

Kubernetes lets you extend its API with your own resource types. Think of a CRD and a CR like a schema (or class) and an instance of it:
- **Custom Resource Definition (CRD)**: defines a new resource kind and its schema (for example, `kind: PostgresCluster`). CRDs are cluster-scoped, and deleting a CRD deletes all instances of it across the Cluster.
- **Custom Resource (CR)**: a Kubernetes [object](#kubernetes-objects) created from a CRD that declares the desired `spec` for one specific instance (for example, `name: orders-db`). Once its CRD is installed, a CR is stored in `etcd` and managed with `kubectl` just like built-in objects.

A CRD alone only teaches the API server how to validate and store CRs—nothing acts on them until a controller watches that resource type and reconciles it.

### Operators

An **Operator** packages one or more **CRDs** together with **controllers** that encode domain-specific operational tasks—such as installation, upgrades, rollbacks, backups and failover—into software. Common examples include the Prometheus Operator (manages Prometheus via `ServiceMonitor` and `PrometheusRule` CRs), the OpenTelemetry Operator (manages collectors and auto-instrumentation), cert-manager, and GitOps controllers such as Argo CD and Flux.

An Operator runs inside a normal container and Pod, but behaves differently from a typical stateless application:

| Aspect | Stateless application | Operator |
|---|---|---|
| Execution model | Request/response (serves traffic) | Continuous reconciliation loop watching the Kubernetes API |
| Scaling and HA | Horizontal replicas behind a Service | Multiple replicas with **leader election** so only one active leader reconciles at a time |
| Permissions | Minimal or no Kubernetes API access | Broad RBAC to create, update and delete Cluster resources |
| Upgrades and rollbacks | Replace container image tag | Must handle CRD schema compatibility and in-flight state safely |

## Kubernetes patterns

### Workload and Application Patterns

Reusable solutions for designing cloud-native applications on Kubernetes. This list follows the book _Kubernetes Patterns_ (O'Reilly), which describes each pattern in detail.
- **Foundational patterns**: the core principles for building container-based cloud-native applications.
  - _Predictable Demands_: every container declares its runtime dependencies and resource requirements (CPU and memory requests and limits), and stays within them (see [Resource requests and limits](#resource-requests-and-limits)).
  - _Declarative Deployment_: describe the desired version in a Deployment and let Kubernetes roll it out. Deployments support the _RollingUpdate_ (default) and _Recreate_ strategies. Blue-green and canary releases need extra tooling, such as a second Deployment or a progressive delivery tool like Argo Rollouts (see [Deployment Strategies](../Automation/Continuous%20Integration%20%26%20Deployment.md#deployment-strategies)).
  - _Health Probe_: every container exposes health checks (liveness, readiness and startup probes), so Kubernetes can tell whether it's up and ready to serve requests (see [Health probes](#health-probes)).
  - _Managed Lifecycle_: containers react to lifecycle events from the platform, such as the `SIGTERM` signal before shutdown, or `postStart` and `preStop` hooks.
  - _Automated Placement_: influence how the scheduler assigns Pods to Nodes, using resource requests, node selectors, affinity rules, taints and tolerations.
- **Behavioral patterns**: build on the foundational patterns to manage how Pods interact with the platform.
  - _Batch Job_: run an isolated, atomic unit of work until it completes, using a Job.
  - _Periodic Job_: run a Job on a schedule, using a CronJob.
  - _Daemon Service_: run infrastructure Pods, such as log collectors, on every Node, using a DaemonSet.
  - _Stateful Service_: run distributed stateful applications that need a stable identity, network name, storage and ordering, using a StatefulSet.
  - _Service Discovery_: give clients a stable way to find the instances of a service, inside or outside the Cluster, using Services and Ingress.
- **Structural patterns**: organize containers within a Pod.
  - _Init Container_: run initialization tasks in containers that finish before the application starts (see [Init containers](#init-containers)).
  - _Sidecar_: extend an existing container without changing it, by running a helper container next to it in the same Pod (e.g. a log shipper). Kubernetes supports native sidecars: init containers with `restartPolicy: Always`, which start before the application and keep running alongside it.
  - _Adapter_: a sidecar that converts the output of the main container to a standard format, e.g. exposing metrics in the format a monitoring system expects.
  - _Ambassador_: a sidecar that proxies the main container's access to external services, hiding details such as service location or retries.
- **Configuration patterns**: keep configuration out of the image, e.g. in environment variables or in [ConfigMaps and Secrets](#configmaps-and-secrets).
- **Advanced patterns**:
  - _Controller_: a process that watches resources and moves the current state of the Cluster toward the desired state (see [Controllers](#controllers)).
  - _Operator_: a controller with Custom Resource Definitions (CRDs) that automates the operation of a specific application, such as a database (see [Operators](#operators)).
  - _Elastic Scale_: scale applications horizontally, vertically or by adding Nodes (see [Autoscaling](#autoscaling)).

### Platform and Architecture Patterns

Higher-level patterns build on Kubernetes's API, [CRDs and controllers](#extending-kubernetes) to standardize infrastructure provisioning, application delivery and cluster governance across teams:
- **Universal Control Plane (Crossplane, ACK, Config Connector)**: uses Kubernetes CRDs and controllers to provision and continuously reconcile external cloud infrastructure (databases, VPCs, buckets, queues), correcting drift automatically rather than relying on one-shot [IaC](../Automation/Infrastructure%20as%20Code.md) runs. **Crossplane** adds _compositions_, letting platform teams wrap complex cloud resources into simple self-service APIs (such as a `PostgreSQLDatabase` CR), while AWS Controllers for Kubernetes (ACK) and Google Config Connector provide cloud-specific CRDs.
- **Application Abstraction / Open Application Model (OAM, KubeVela, Score, kro)**: separates _what_ an application is from _how_ it runs. Developers declare high-level application components, while platform teams define reusable operational traits (scaling, ingress, TLS) and infrastructure bindings, hiding raw Kubernetes YAML. **OAM** specifies this model and is implemented by **KubeVela**, while **Score** defines a platform-agnostic workload spec and **kro** (Kube Resource Orchestrator) groups multiple Kubernetes resources into custom higher-level APIs.
- **GitOps (Argo CD, Flux)**: stores the desired state of clusters and applications in Git, while an in-cluster controller continuously reconciles the live Cluster to match the repository (see [GitOps](../Automation/Infrastructure%20as%20Code.md#gitops) and [Push Vs Pull-based Deployment](../Automation/Continuous%20Integration%20%26%20Deployment.md#push-vs-pull-based-deployment)).
- **Distributed Application Runtime (Dapr)**: applies the sidecar pattern to offload microservice building blocks—pub/sub messaging, state storage, service invocation and secrets—out of application code behind HTTP and gRPC APIs. Applications stay decoupled from specific infrastructure backends, which can be swapped through Kubernetes configuration.
- **Serverless and Event-Driven Workloads (Knative, KEDA)**: adds request-driven or event-driven autoscaling—including **scale-to-zero** when idle—and revision-based traffic splitting on top of Kubernetes. **Knative** provides serverless HTTP serving and event routing as CRDs, while **KEDA** scales workloads from external event sources such as message queues (see [Backpressure](../Distributed%20Systems/Message%20Brokers.md#backpressure)).
- **Policy-as-Code (Kyverno, OPA Gatekeeper)**: enforces security, compliance and operational guardrails declaratively at admission time—validating, mutating or generating resources—using admission controllers or the built-in `ValidatingAdmissionPolicy`.
- **Multi-Cluster Management (Cluster API, Karmada, OCM)**: uses a management cluster to declaratively provision, upgrade and schedule workloads across multiple clusters. **Cluster API (CAPI)** manages cluster lifecycles across cloud and on-premises providers, while federation tools such as **Karmada** and **Open Cluster Management (OCM)** distribute workloads across clusters for high availability or regional locality.

## Tools

### Kubectl CLI cheatsheet

_kubectl_ (Kubernetes Control) is the command-line tool for communicating with a Cluster's Control Plane through the Kubernetes API.

#### _Syntax_

```sh
$ kubectl [command] [TYPE] [NAME] [flags]

# command: The operation to perform on one or more resources, for example: create, get, describe, delete
# TYPE: The resource type. Resource types are case-insensitive and can be specified in singular, plural, or abbreviated forms
# NAME: The name of the resource. Names are case-sensitive. If the name is omitted, all resources are displayed, for example 'kubectl get pods'
# flags: Optional flags. For example, use the -s or --server flags to specify the address and port of the Kubernetes API server
```

#### _Manage Pods and Services_

```sh
# Show the documentation of a resource type or field, e.g. 'kubectl explain pods.spec.containers'
$ kubectl explain TYPE[.FIELD]

# List all namespaces
$ kubectl get namespaces

# List all pods in the namespace
$ kubectl get pods

# List all services in the namespace
$ kubectl get services

# List all pods with extra information, such as IP addresses
$ kubectl get pods -o wide

# List all pods in all namespaces
$ kubectl get pods --all-namespaces

# Get a pod's YAML
$ kubectl get pod POD -o yaml

# Create or update the resources defined in the manifests of the pods directory
$ kubectl apply -f ./pods

# Restart a Deployment's Pods gradually, replacing old Pods with new ones (rolling restart)
$ kubectl rollout restart deployment DEPLOYMENT

# Print a pod's logs (stdout)
$ kubectl logs POD

# Delete a pod
$ kubectl delete pod POD

# Start an interactive shell in a pod
$ kubectl exec -it POD -- sh
```

#### _Manage configurations_

```sh
# Add or update a cluster entry in the kubeconfig
$ kubectl config set-cluster CLUSTER --server=https://HOST:PORT

# Add a user that authenticates with a bearer token to the kubeconfig (basic auth is no longer supported)
$ kubectl config set-credentials USER --token=TOKEN

# Remove a user from the kubeconfig
$ kubectl config delete-user USER

# List available contexts
$ kubectl config get-contexts

# Switch to a specific context
$ kubectl config use-context CONTEXT
```

#### _Manage Nodes and Cluster_

```sh
# List all nodes
$ kubectl get nodes

# Show the CPU and memory usage of a node (requires metrics-server)
$ kubectl top node NODE

# Show the addresses of the Control Plane and Cluster services
$ kubectl cluster-info

# Dump current cluster state to stdout
$ kubectl cluster-info dump

# Dump current cluster state to /path/to/cluster-state
$ kubectl cluster-info dump --output-directory=/path/to/cluster-state
```

#### _Other_

```sh
# Check the authenticated account
$ kubectl auth whoami

# List your permissions in a namespace
$ kubectl auth can-i --list -n NAMESPACE

# Show the Kubernetes version of the client and server
$ kubectl version
```

### Helm

Helm is the package manager for Kubernetes. A **chart** is a package of templated Kubernetes manifests, with default settings in a `values.yaml` file. Installing a chart in a Cluster creates a **release**. Each upgrade of a release creates a new revision, which can be rolled back.

```sh
# Add a chart repository
$ helm repo add REPOSITORY URL

# Install a chart as a release, overriding its default values
$ helm install RELEASE REPOSITORY/CHART -f VALUES_FILE

# Upgrade a release to a new chart version or new values
$ helm upgrade RELEASE REPOSITORY/CHART -f VALUES_FILE

# Roll back a release to a previous revision
$ helm rollback RELEASE REVISION

# List the releases in the namespace
$ helm list
```

## Managed Kubernetes Services

Cloud providers offer Kubernetes as a managed service, where the provider runs and upgrades the Control Plane (see [CaaS](../Cloud%20Computing/Cloud%20Environments.md#iaas-vs-caas-vs-paas-vs-faas-vs-saas)). The main ones are Amazon Elastic Kubernetes Service (EKS), Azure Kubernetes Service (AKS) and Google Kubernetes Engine (GKE).

### Google Kubernetes Engine (GKE)

GKE is Google Cloud's managed Kubernetes service. Clusters use one of two modes of operation:
- _Autopilot_: Google also manages the Nodes. Clusters come with an optimized, production-ready configuration, and you can't access or manage the Nodes directly.
- _Standard_: you manage the Nodes and their configuration, which gives more flexibility over the Cluster's underlying infrastructure.
