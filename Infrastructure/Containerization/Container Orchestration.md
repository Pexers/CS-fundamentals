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

Persistent entities that Kubernetes uses to represent the state of the Cluster. They are usually written in **YAML**.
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
  - **StatefulSet**: runs stateful applications, such as databases, and gives each Pod a stable identity, network name and its own persistent storage. Many teams still run databases outside the Cluster, as managed cloud services, because stateful workloads need extra operational work such as backups, upgrades and failover. [Operators](#kubernetes-patterns) can automate that work inside the Cluster.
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

## Kubernetes patterns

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
  - _Controller_: a process that watches resources and moves the current state of the Cluster toward the desired state.
  - _Operator_: a controller with Custom Resource Definitions (CRDs) that automates the operation of a specific application, such as a database.
  - _Elastic Scale_: scale applications horizontally, vertically or by adding Nodes (see [Kubernetes autoscaling](#kubernetes-autoscaling)).

## Kubernetes autoscaling

Kubernetes can scale resources automatically instead of manually. It adds resources to handle peaks in demand, and removes them when they're not needed to save costs.
- **Horizontal Pod Autoscaling (HPA)**: changes the number of Pod replicas of a workload (such as a Deployment or StatefulSet) to match demand, based on metrics such as CPU usage. It isn't enabled by default: you create a HorizontalPodAutoscaler object for each workload, and the Cluster needs a metrics source, such as metrics-server, for CPU and memory metrics. Each Pod runs a single instance of the application, so scaling horizontally means running more Pods.
- **Vertical Pod Autoscaling (VPA)**: changes the CPU and memory requests and limits of Pods to match their actual usage. It's useful for workloads that can't scale horizontally. VPA is an add-on, not part of core Kubernetes. It applies new values by recreating Pods, or by resizing them in place where supported. Don't use it with HPA on the same CPU or memory metrics.
- **Cluster Autoscaling**: changes the number of Nodes. It adds Nodes when Pods can't be scheduled due to lack of resources, and removes underused Nodes when their Pods can run elsewhere. Tools include Cluster Autoscaler and Karpenter, and managed services such as GKE have it built in.

## Security and Multi-tenancy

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

PSA only checks Pod settings. For more specific rules, such as allowing images only from trusted registries, use a policy engine like Kyverno or OPA Gatekeeper, or the built-in _ValidatingAdmissionPolicy_.

### Tenants

Kubernetes has no single definition of a "tenant". It depends on whether the Cluster is shared by several teams or by several customers. Tenants are usually isolated with namespaces, RBAC, resource quotas, network policies and [Pod Security Admission](#pod-security-admission) levels.

In multi-team tenancy, a tenant is usually a team. Each team deploys a small number of workloads, which grows with the complexity of its service. The definition of "team" can be fuzzy, as teams may be grouped into divisions or split into smaller teams.

In multi-customer tenancy, teams deploy dedicated workloads for each client. A tenant is then a group of users who share a workload. It can be as large as an entire company, or as small as a single team at that company.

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
