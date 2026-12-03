# Kubernetes Quiz

## Architecture and Fundamentals

### 1. What happens when you apply a Deployment manifest?

`kubectl` sends the object to the API server, which authenticates and authorizes the request, runs admission checks, validates it, and persists the desired state in etcd. Controllers reconcile the Deployment into a ReplicaSet and Pods. The scheduler binds unscheduled Pods to nodes; each node's kubelet asks its runtime to start the containers and reports status.

### 2. What is the difference between a Pod and a container?

A container is an isolated process with its image and runtime configuration. A Pod is Kubernetes' smallest scheduling unit and can contain one or more tightly coupled containers sharing a network namespace and declared volumes.

### 3. How do ConfigMaps differ from Secrets?

Both provide configuration separately from an image. ConfigMaps are for non-sensitive values; Secrets are intended for sensitive values and support distinct access controls. Secret data is base64-encoded, not encrypted by that encoding.

### 4. What do the API server, etcd, scheduler, and controller manager do?

The API server is the authenticated, validated interface to cluster state; etcd stores that state; the scheduler selects nodes for unscheduled Pods; controllers reconcile observed state toward declared desired state.

### 5. What is the reconciliation loop?

A controller observes resources, compares actual state to desired state, and takes idempotent actions to reduce the difference. It repeats after events or retries.

### 6. What is the difference between liveness, readiness, and startup probes?

Liveness determines whether a container should be restarted. Readiness controls whether a Pod receives Service traffic. A startup probe gives a slow-starting application time to initialize.

## Workloads, Networking, and Storage

### 7. When would you use a Deployment, StatefulSet, or DaemonSet?

Use a Deployment for interchangeable, usually stateless replicas; a StatefulSet for stable Pod identity and per-replica storage or ordered operations; and a DaemonSet to run a Pod on every eligible node.

### 8. What are the common Service types?

`ClusterIP` provides an internal virtual IP; `NodePort` exposes a port on nodes; `LoadBalancer` requests an external load balancer. A headless Service (`clusterIP: None`) publishes individual endpoint addresses through DNS.

### 9. How do PVs, PVCs, and StorageClasses relate?

A PersistentVolume represents provisioned storage; a PersistentVolumeClaim requests storage; a StorageClass describes dynamic provisioning behavior. Kubernetes binds a matching volume to a claim that a Pod can mount.

### 10. What is the role of a CNI plugin?

The CNI plugin configures Pod networking and connectivity on nodes. Implementations differ in routing, encapsulation, policy, and observability.

### 11. What happens during a rolling Deployment update?

The controller creates or scales a new ReplicaSet and scales down the old one according to readiness and availability limits. Configure readiness checks, `maxSurge`, `maxUnavailable`, and rollback practices.

### 12. What are requests and limits?

Requests reserve resources and influence scheduling; limits cap usage where enforced. CPU limits can cause throttling, while memory-limit breaches commonly result in an OOM kill.

## Control Plane and Extensibility

### 13. How does an Operator avoid repeatedly querying the API server?

Controllers use watches and shared informers to maintain a local cache, then enqueue object keys for reconciliation. Work queues coalesce duplicate keys and apply rate-limited retries.

### 14. How do mutating and validating admission webhooks differ?

Mutating webhooks modify incoming objects; validating webhooks accept or reject them. Configure matching, timeouts, and failure behavior carefully to avoid cluster-wide recovery deadlocks.

### 15. How would you plan a Kubernetes minor-version upgrade?

Check version-skew and provider guidance, inventory deprecated APIs, test workloads and add-ons, and verify backups. Upgrade control planes and nodes in supported order using staged node pools or surge capacity.

### 16. Compare kube-proxy iptables, IPVS, and eBPF service handling.

iptables and IPVS are kernel mechanisms kube-proxy can use to implement Services. eBPF CNIs can replace kube-proxy and may improve programmability and visibility, but require feature and kernel compatibility validation.

### 17. What happens to external traffic reaching a LoadBalancer Service?

The cloud load balancer forwards traffic to configured nodes or endpoints. The Service data plane selects a ready endpoint and forwards traffic; the CNI routes it to the Pod. Behavior depends on provider, implementation, and traffic policy.

## Security and Multi-Tenancy

### 18. How would you design soft multi-tenancy?

Use namespace-scoped least-privilege RBAC, default-deny NetworkPolicies, ResourceQuotas, LimitRanges, Pod Security Standards, and controlled admission policies. It reduces accidental interference but is not a strong hostile-tenant boundary.

### 19. What changes for hard multi-tenancy?

For untrusted tenants, prefer separate clusters or dedicated isolation. Options include dedicated nodes, sandboxed runtimes, and virtual clusters. Evaluate control-plane, kernel, network, storage, and operational isolation.

### 20. How should workloads authenticate to cloud APIs?

Use workload identity federation, such as IAM Roles for Service Accounts or cloud Workload Identity. A short-lived projected ServiceAccount token is exchanged for temporary cloud credentials. Scope trust to issuer, audience, namespace, and account.

## Troubleshooting and Reliability

### 21. A Pod is Pending. What do you check?

Inspect `kubectl describe pod` events and check node capacity, requests, selectors, affinity, taints, topology constraints, PVC binding, and admission failures.

### 22. A Pod is in CrashLoopBackOff. How do you investigate?

Check current and previous logs, events, termination state, configuration, dependencies, probes, permissions, and resource limits. Exit code 137 can indicate an OOM kill, but confirm the recorded reason.

### 23. How do you safely take a node offline?

Cordon the node, confirm capacity and PDBs, then drain it to evict eligible Pods. Perform maintenance, validate node health, and uncordon it when ready.

### 24. How do you diagnose an etcd quorum or latency incident?

Check API timeouts, member health, leader changes, disk latency, WAL fsync duration, and network issues. Quorum is `floor(n/2)+1`. Preserve evidence and follow the distribution's documented snapshot restore procedure.

### 25. A critical Pod is CPU-throttled while the node appears idle. Why?

CPU limits are enforced through scheduling quota, so a container can exhaust its quota within a period even when the node is idle. Inspect container throttling metrics and consider workload benchmarking and limit tuning.

### 26. An init container fails. What happens?

Application containers do not start until init containers succeed. A failing init container prevents Pod startup and is retried according to the Pod restart policy and backoff behavior.

### 27. A rollout is stuck and users see errors. What is your response?

Stop or roll back the rollout if impact is ongoing. Inspect Deployment conditions, ReplicaSets, Pod readiness, events, and application telemetry. Correct capacity, probes, configuration, image, or PDB issues before retrying.
