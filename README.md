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
  root((Kubernetes Real-Time<br/>Challenges & Troubleshooting))
    Resource Management
      Resource Sharing
        Namespaces for team isolation
        Resource Quotas for namespace limits
        Resource Limits for pod-level restrictions
        Blast Radius reduction
      Performance Benchmarking
        Determining CPU/RAM requirements
        Scaling cluster based on data
    Common Pod Errors
      OOMKilled (Out of Memory)
        Memory leaks in applications
        Thread and Heap dump analysis
        Java tools jstack kill -3
        Developer root cause analysis
      ImagePullBackOff
        Invalid or non-existent image names
        Private registry access issues
        ImagePullSecrets Docker/ECR/ACR
        Incremental back-off delay
      CrashLoopBackOff
        Wrong CMD or entrypoint arguments
        Liveness/Readiness probe failures
        Configuration mistakes
    Scheduling & Node Placement
      Node Selector
        Hard match using labels
        Hardware specific scheduling ARM vs AMD
      Node Affinity
        Required Hard restriction
        Preferred Soft flexibility
      Taints and Tolerations
        Taints Restrict nodes NoSchedule NoExecute
        Tolerations Pod exceptions to taints
        Use case Master node isolation
    Cluster Operations
      Upgrades
        Detailed manual and backup steps
        Release notes review
        Draining and Cordoning nodes
        Control plane vs Data plane sequence
    Storage & StatefulSets
      Cloud migration storage class issues
      Persistent Volume Claims PVC
      CSI Drivers for external storage NetApp
      Sequential pod startup in StatefulSets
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
