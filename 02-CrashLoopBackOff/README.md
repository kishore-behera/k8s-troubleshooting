# CrashLoopBackOff

`CrashLoopBackOff` indicates that a pod is starting, crashing, and being restarted by Kubernetes repeatedly.

## Common Causes

-   **Application Errors**: Unhandled exceptions, missing dependencies, or bugs.
-   **Misconfigurations**: Missing environment variables or config files.
-   **Liveness Probes**: Probes failing due to timeouts or wrong paths.
-   **Resource Limits**: Memory limits too low (OOMKilled).

## Diagnosis / Debugging Workflow

1.  **Check Logs**:
    See the logs of the crashing container:
    ```bash
    kubectl logs <pod-name>
    ```
    If the pod has already restarted, check the previous instance:
    ```bash
    kubectl logs <pod-name> --previous
    ```

2.  **Describe Pod**:
    Check specific exit codes (e.g., `Exit Code: 137` usually means OOMKilled):
    ```bash
    kubectl describe pod <pod-name>
    ```

## Examples in this Directory

*   [Wrong Command](01-wrong-cmd-crashloop.yml): Demonstrates a crash caused by an invalid start command.
*   [Liveness Probe Failure](02-livenessprobe-crashloop.yml): Demonstrates a loop caused by a failing health check.
*   [OOMKilled](03-out-of-memory-crashloop.yml): Demonstrates a crash caused by exceeding memory limits.