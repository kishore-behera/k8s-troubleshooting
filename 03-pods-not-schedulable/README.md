# Pods Not Schedulable

In Kubernetes, the scheduler assigns pods to nodes. If a pod stays in `Pending` state, it means the scheduler cannot find a suitable node.

## Common Causes

-   **Resource Constraints**: No node has enough CPU/Memory.
-   **Taints**: Nodes have taints that the pod does not tolerate.
-   **Affinity/Selectors**: Strict node requirements (e.g., specific hardware).

## Diagnosis

1.  **Describe the Pod**:
    This is the most effective way to find the cause. The scheduler will post an event explaining why the pod cannot be scheduled.
    ```bash
    kubectl describe pod <pod-name>
    ```
    **Example Output:**
    > 0/3 nodes are available: 1 node(s) had taint {node-role.kubernetes.io/master: }, that the pod didn't tolerate, 2 Insufficient cpu.

## Scheduling Concepts & Examples

### 1. Node Selector
Constrain pods to nodes with specific labels.
```yaml
spec:
  nodeSelector:
    disktype: ssd
```

### 2. Node Affinity
More expressive rules (Required vs Preferred).
```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd
```

### 3. Taints
Applied to **nodes** to repel pods.
```bash
kubectl taint nodes node1 disktype=ssd:NoSchedule
```

### 4. Tolerations
Applied to **pods** to allow them to schedule on tainted nodes.
```yaml
spec:
  tolerations:
  - key: "disktype"
    operator: "Equal"
    value: "ssd"
    effect: "NoSchedule"
```