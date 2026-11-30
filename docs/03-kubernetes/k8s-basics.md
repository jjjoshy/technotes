# Kubernetes: From First Workload to Production Operations

Kubernetes is an open-source system for orchestrating containerized workloads. You declare the desired state of a cluster's objects; controllers continuously work to move actual state toward it. This guide explains the building blocks, then connects them to the operations, security, and design discussions expected in a senior platform engineering interview.

## Learning goals

- Explain the control plane, nodes, API, and reconciliation model
- Deploy and expose a workload using Kubernetes objects
- Understand scheduling, health checks, storage, and configuration
- Apply safe rollout, security, and reliability practices
- Troubleshoot common failures systematically

## Cluster architecture

A Kubernetes cluster has a **control plane** and **worker nodes**. Managed services such as EKS, AKS, or GKE operate some control-plane responsibilities, but teams still own workload configuration, access, capacity, and operational decisions.

```text
kubectl / automation
        │ Kubernetes API
        ▼
API server ── etcd (cluster configuration/state)
    │
    ├── scheduler: assigns pending Pods to nodes
    └── controllers: reconcile desired and observed state
                         │
                  kubelet on each node
                         │
                 container runtime
```

- **API server:** authenticated and authorized interface to cluster objects.
- **etcd:** key-value store for cluster state; managed clusters typically operate it for you.
- **Scheduler:** chooses a suitable node for each unscheduled Pod based on requests, constraints, and available capacity.
- **Controllers:** observe state and create/update resources to satisfy desired state.
- **kubelet:** ensures assigned Pods run on a node.
- **Container runtime:** runs containers, commonly through the Container Runtime Interface.

Kubernetes is declarative and controller-driven. A Deployment does not directly run a container; it manages ReplicaSets, which manage Pods. A Service continuously selects matching Pods and provides a stable network endpoint.

## Objects and namespaces

Objects are submitted through the API and usually described in YAML. Namespaces group names and help with access and policy boundaries, but are not a complete security boundary on their own.

```bash
kubectl get nodes
kubectl get pods -A
kubectl get deployments -n default
kubectl explain deployment.spec
```

Use labels to identify and select objects consistently. A selector must match the labels on the intended Pods. Annotations hold metadata for tools and integrations that should not be used for selection.

## Workload controllers

- **Pod:** smallest schedulable unit; one or more tightly coupled containers sharing network and volumes. Pods are replaceable, not durable identities.
- **Deployment:** stateless replicated workloads with declarative rolling updates and rollback history.
- **StatefulSet:** workloads needing stable identities and ordered operations, often paired with persistent storage. It does not itself make an application highly available.
- **DaemonSet:** a Pod on each eligible node, useful for node-level agents.
- **Job / CronJob:** finite work and scheduled finite work. Ensure retries are safe and jobs are idempotent where possible.

A typical application should use a Deployment rather than creating Pods directly. Set an appropriate replica count, resource requests, probes, security context, and rollout strategy.

## A basic Deployment and Service

This example demonstrates the relationship between a Deployment's Pod labels and a Service selector. Use a real image pinned by immutable digest for production; the image below is illustrative.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports:
            - name: http
              containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              memory: 256Mi
          readinessProbe:
            httpGet:
              path: /
              port: http
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: http
            initialDelaySeconds: 10
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: http
  type: ClusterIP
```

Apply and inspect in a learning cluster:

```bash
kubectl apply -f web.yaml
kubectl rollout status deployment/web
kubectl get pods,service -l app=web
kubectl describe deployment web
```

`ClusterIP` is reachable within the cluster. External access commonly uses an Ingress or Gateway API implementation, or a cloud load balancer through `Service` type `LoadBalancer`. The relevant controller, DNS, certificates, and network policies must also be configured.

## Scheduling and capacity

The scheduler uses Pod resource **requests** as a key input to placement. Requests are also used by the scheduler to reason about capacity and by some runtime behaviors. **Limits** constrain resource usage according to the resource and runtime behavior; CPU limits can throttle, while memory-limit breaches commonly result in an OOM kill. Set requests and limits based on measured behavior and service needs, not arbitrary copy-paste values.

Scheduling can also be influenced by:

- Node selectors, node affinity, and Pod affinity/anti-affinity
- Taints and tolerations
- Topology spread constraints
- Persistent-volume and zone constraints
- Available node capacity and quotas

A Pod stuck in `Pending` may have insufficient requested capacity, unmet affinity, an untolerated taint, an unavailable volume, or a quota issue. Cluster autoscaling helps only when its prerequisites and capacity limits permit adding a suitable node.

## Health checks and graceful shutdown

- **Startup probe:** allows a slow-starting application time to initialize before liveness/readiness checks apply.
- **Readiness probe:** indicates whether the Pod should receive traffic. A failing readiness probe removes it from ready endpoints; it does not restart the container.
- **Liveness probe:** detects a container that should be restarted. A badly designed liveness check can cause restart loops during load or dependency outages.

Use probes that test the application's ability to serve or recover appropriately. Configure termination grace periods and application signal handling so in-flight work can drain. Probe thresholds should reflect startup and failure characteristics.

## Services and networking

A Service provides a stable virtual endpoint for a changing set of Pod IPs. Core DNS allows service discovery by name. Network plugins provide Pod networking; implementation and policy capabilities vary by cluster. NetworkPolicy only has an effect if the installed network implementation enforces it.

Common exposure patterns:

- `ClusterIP`: internal cluster service.
- `NodePort`: port exposed on nodes; often a building block rather than the preferred user-facing interface.
- `LoadBalancer`: asks an integration to provision or attach an external load balancer.
- Ingress: HTTP(S) routing API that requires an ingress controller.
- Gateway API: a newer, extensible API model that also requires an implementation.

Use TLS, authentication, rate limiting, and appropriate network controls at the correct layers. A Service is not an application firewall.

## Configuration and secrets

ConfigMaps hold non-secret configuration; Secrets are intended for sensitive values but are not automatically safe merely because of their type. Configure encryption at rest where supported, limit RBAC access, avoid exposing secret values in logs or manifests, and consider an external secret manager integration. Mount or inject only the values each workload needs. Rotate credentials and test rotation behavior.

## Persistent data

A `PersistentVolumeClaim` requests storage; a `StorageClass` can provision volumes dynamically. Storage topology and access modes depend on the driver and cloud. Stateful workloads need deliberate backup, restore, consistency, performance, and failure-domain planning. A persistent volume is not a backup. Test restores, and understand what happens when a Pod, node, zone, or cluster is lost.

## Rollouts and reliability

Deployments support rolling updates controlled by settings such as `maxSurge` and `maxUnavailable`. Keep enough capacity for the rollout and use readiness checks that represent user-serving readiness. A rollout can be paused or rolled back, but rollback only works if the previous image/configuration and compatible data still exist.

A robust release process includes:

- Immutable image references and provenance/scanning controls
- Staging or progressive rollout and health-based verification
- Database migration compatibility across old and new application versions
- A clear rollback or forward-fix decision
- Monitoring user-facing SLOs, not just Pod status

A Pod being `Running` does not prove that the application is healthy or reachable.

## Security foundations

- Use least-privilege RBAC; distinguish authentication (who are you?) from authorization (what may you do?).
- Prefer dedicated service accounts and workload identity integrations over static cloud credentials in Pods.
- Set Pod/container security contexts: non-root where possible, drop unnecessary Linux capabilities, use read-only filesystems where practical, and avoid privileged mode.
- Apply admission controls, image policy, resource quotas, and NetworkPolicies appropriate to the environment.
- Keep control-plane and node versions supported; plan upgrades and test API deprecations.
- Separate workload identities and permissions; namespace separation alone is not sufficient isolation for hostile tenants.
- Protect secrets and audit administrative access to the API.

## Troubleshooting workflow

Start with the exact namespace, object, recent change, and user impact. Follow the control path rather than randomly restarting everything.

```bash
kubectl get pods -n <namespace> -o wide
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --all-containers
kubectl logs <pod> -n <namespace> --previous
kubectl get events -n <namespace> --sort-by=.lastTimestamp
kubectl get endpointslice -n <namespace>
```

Common signals:

| Symptom | First checks |
|---|---|
| `Pending` | Events, requests, quota, affinity/taints, PVC binding, node capacity |
| `ImagePullBackOff` | Image name/tag, registry credentials, network and registry access |
| `CrashLoopBackOff` | Current and previous logs, exit code, config, probes, dependencies |
| `OOMKilled` | Memory usage and limit, workload pattern, leak, node pressure |
| Service has no traffic | Selector/labels, ready endpoints, ports, NetworkPolicy, DNS and routing |
| Rollout stuck | New Pod readiness, events, capacity, image and application logs |

Use port forwarding or temporary debugging tools only with appropriate access controls. Avoid dumping secrets into terminal recordings or shared incident channels. Make one evidence-based change at a time and verify the user-facing result.

## Senior-level interview questions

**What happens after applying a Deployment?** The API validates and stores the object; controllers create or update a ReplicaSet and Pods; the scheduler assigns Pods to nodes; kubelets make containers run; readiness and endpoints determine when traffic can reach them. This is asynchronous reconciliation, not one atomic operation.

**A Pod is Running but users get errors. What do you check?** Readiness, application logs, Service selectors and EndpointSlices, ports, DNS, policy, ingress/gateway/load-balancer health, and dependency/network behavior. Then correlate with rollout and metrics.

**How do requests and limits differ?** Requests guide scheduling and capacity decisions. Limits constrain resource consumption according to resource semantics. Poor values can cause unschedulable Pods, throttling, or OOM kills, so tune from evidence and workload requirements.

**How do you safely upgrade a cluster?** Review supported version skew and deprecated APIs, test add-ons and workloads in a representative environment, validate backups and recovery, plan control plane/node sequencing, use maintenance windows or staged pools where appropriate, and watch SLOs and disruption budgets.

**What does a PodDisruptionBudget guarantee?** It constrains certain voluntary disruptions to help preserve availability. It does not prevent involuntary failures, guarantee application correctness, or replace enough replicas and capacity.

**How would you isolate teams on a shared cluster?** Use layered controls: RBAC, quotas, admission policy, network policy, workload identity, runtime security, and appropriate node/cluster boundaries for the threat model. Namespaces are useful organization, not a complete hostile-tenant security boundary.

## Practice exercise

In a disposable local or managed cluster, deploy the sample workload, scale it, change the image, observe rollout history, and expose it internally. Then intentionally use a wrong Service selector and inspect endpoints; set an unrealistic CPU request and investigate `Pending`; and make a readiness check fail to see how traffic changes. Restore the configuration and delete lab resources when finished.
