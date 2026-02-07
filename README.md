# Kubernetes Troubleshooting Guide

Welcome to the Kubernetes Troubleshooting Guide! This repository contains practical examples and explanations for resolving common Kubernetes issues. Each directory focuses on a specific problem, providing context, causes, and solutions.

## Table of Contents

1.  [ImagePullBackOff](#imagepullbackoff)
2.  [CrashLoopBackOff](#crashloopbackoff)
3.  [Pods Not Schedulable](#pods-not-schedulable)
4.  [StatefulSet & PersistentVolumes](#statefulset--persistentvolumes)
5.  [Network Policies](#network-policies)

## Troubleshooting Mind Map

```mermaid
mindmap
  root((🎯 Kubernetes<br/>Troubleshooting))
    🔧 Resource Management
      Isolation Strategy
        Namespaces
          Team separation
          Multi-tenancy
        Resource Quotas
          Namespace-level limits
          CPU/Memory caps
        Resource Limits
          Pod-level restrictions
          Container limits
        Blast Radius
          Failure isolation
          Security boundaries
      📊 Performance
        Benchmarking
          Load testing
          Baseline metrics
        Capacity Planning
          CPU requirements
          RAM requirements
          Auto-scaling triggers
    
    ⚠️ Common Pod Errors
      💥 OOMKilled
        Memory Issues
          Application leaks
          Insufficient limits
        Analysis Tools
          Heap dumps
          Thread dumps
          jstack, jmap
          kill -3 pid
        Resolution
          Increase limits
          Fix memory leaks
          Developer analysis
      
      🖼️ ImagePullBackOff
        Root Causes
          Invalid image name
          Missing image tag
          Wrong registry
        Private Registry
          ImagePullSecrets
          Docker Hub auth
          ECR/ACR credentials
        Retry Behavior
          Exponential backoff
          Incremental delays
      
      🔄 CrashLoopBackOff
        Configuration
          Wrong CMD/entrypoint
          Missing arguments
          Invalid config files
        Health Probes
          Liveness failures
          Readiness failures
          Startup probe timeout
        App Issues
          Runtime errors
          Dependency failures
    
    📍 Scheduling & Placement
      🏷️ Node Selector
        Label Matching
          Hard requirement
          Simple key-value
        Use Cases
          Hardware specific
          GPU nodes
          ARM vs AMD
      
      🧲 Node Affinity
        Required Rules
          Hard constraint
          Must match
        Preferred Rules
          Soft constraint
          Best effort
        Operators
          In, NotIn, Exists
      
      🚫 Taints & Tolerations
        Taints
          NoSchedule
          PreferNoSchedule
          NoExecute
        Tolerations
          Pod exceptions
          Matching rules
        Use Cases
          Master isolation
          Dedicated nodes
          Special hardware
    
    ⚙️ Cluster Operations
      🔄 Upgrades
        Pre-upgrade
          Backup ETCD
          Review release notes
          Test in staging
        Process
          Drain nodes
          Cordon nodes
          Control plane first
          Data plane second
        Post-upgrade
          Validation
          Monitoring
          Rollback plan
      
      🔍 Monitoring
        Metrics
          Prometheus
          Grafana
        Logs
          EFK/ELK Stack
          Loki
        Alerts
          Critical thresholds
          On-call rotation
    
    💾 Storage & StatefulSets
      Persistent Storage
        PVC Lifecycle
          Claim creation
          Volume binding
          Retention policy
        Storage Classes
          Cloud providers
          Dynamic provisioning
          ReclaimPolicy
        CSI Drivers
          NetApp
          Portworx
          AWS EBS/EFS
      
      📦 StatefulSets
        Characteristics
          Stable network IDs
          Ordered deployment
          Sequential startup
        Challenges
          Cloud migrations
          Storage migration
          Volume snapshots
        Best Practices
          Headless services
          Pod disruption budgets
          Volume templates
```

## Common Production Challenges & Strategies

```mermaid
graph TD
    subgraph Challenges[Production Challenges & Errors]
        style Challenges fill:#f9f,stroke:#333,stroke-width:2px
        C1[Reduce Blast Radius]
        C2[Maintenance / Upgrades]
        C3[Storage Migration]
        C4[ImagePullBackOff]
        C5[CrashLoopBackOff]
        C6[OOMKilled Out of Memory]
    end

    subgraph Resolutions[Isolation & Resolution]
        style Resolutions fill:#bbf,stroke:#333,stroke-width:2px
        R1[Apply Resource Quotas to Namespaces<br/>& Limits to Pods]
        R2[Taint nodes as 'NoSchedule'<br/>to prevent new pods]
        R3[Ensure StorageClass names align<br/>between clouds]
        R4[Verify Image Names &<br/>Use ImagePullSecrets]
        R5[Fix Incorrect Entrypoint<br/>or Failing Liveness Probes]
        R6[Analyze Java Heap Dumps<br/>to Identify Leaks]
    end

    C1 --> R1
    C2 --> R2
    C3 --> R3
    C4 --> R4
    C5 --> R5
    C6 --> R6
    C6 --> R1
```

---

## [ImagePullBackOff](01-ImagePullBackOff)

**Status:** `Waiting: ImagePullBackOff`

This error occurs when Kubernetes cannot pull the container image. Common causes include:
*   Invalid image name or tag.
*   The image does not exist in the registry.
*   Authentication failure (missing or incorrect `imagePullSecret` for private registries).
*   Network connectivity issues between the node and the registry.

[-> Go to ImagePullBackOff Guide](01-ImagePullBackOff)

---

## [CrashLoopBackOff](02-CrashLoopBackOff)

**Status:** `CrashLoopBackOff`

This indicates that a pod is repeatedly crashing and restarting. Common causes include:
*   **Application Errors:** Unhandled exceptions, missing dependencies, or bugs in the code.
*   **Misconfigurations:** Missing environment variables or incorrect config files.
*   **Liveness Probes:** Probes failing due to incorrect paths, ports, or timeouts.
*   **Resource Limits:** OOMKilled (Out of Memory) errors when memory limits are too low.

[-> Go to CrashLoopBackOff Guide](02-CrashLoopBackOff)

---

## [Pods Not Schedulable](03-pods-not-schedulable)

**Status:** `Pending`

Pods may remain in a `Pending` state if the scheduler cannot find a suitable node. This is often due to:
*   **Resource Constraints:** Insufficient CPU or Memory on available nodes.
*   **Taints and Tolerations:** Nodes have taints that the pod does not tolerate.
*   **Node Affinity/Selector:** specific node requirements that cannot be met.

[-> Go to Scheduling Guide](03-pods-not-schedulable)

---

## [StatefulSet & PersistentVolumes](04-statefulset-pv)

StatefulSets manage stateful applications, ensuring the ordering and uniqueness of pods. Common issues involve:
*   **PersistentVolumeClaims (PVCs):** PVCs remaining in `Pending` state if no suitable PersistentVolume (PV) or StorageClass is available.
*   **Pod Identity:** Stateful pods have sticky identities (e.g., `web-0`, `web-1`). Disruption can occur if the identity is lost or unrelated pods block valid indices.

[-> Go to StatefulSet Example](04-statefulset-pv)

---

## [Network Policies](05-networkpolicy)

NetworkPolicies control traffic flow between pods. Issues here often manifest as connectivity timeouts. Key concepts:
*   **Default Deny:** If a policy selects a pod, all unallowed traffic is blocked.
*   **Ingress/Egress:** Rules to allow incoming (Ingress) or outgoing (Egress) traffic based on labels, namespaces, or IP blocks.

[-> Go to NetworkPolicy Example](05-networkpolicy)
