# ImagePullBackoff

When a kubelet starts creating containers for a Pod, the container might enter a **Waiting** state with the reason `ImagePullBackOff`.

The status `ImagePullBackOff` means that Kubernetes could not pull the container image. The "BackOff" part indicates that Kubernetes will keep trying to pull the image with an increasing delay (exponential backoff) until it hits a limit (usually 5 minutes).

## Common Causes

-   **Invalid image name**: The image does not exist or the tag is incorrect.
-   **Private Registry Auth**: Pulling from a private registry without a valid `imagePullSecret`.
-   **Network Issues**: Connectivity problems between the node and the registry.

## Diagnosis

1.  **Check Pod Status**:
    ```bash
    kubectl get pods
    ```
2.  **Describe the Pod** to see the events:
    ```bash
    kubectl describe pod <pod-name>
    ```
    Look at the **Events** section at the bottom. You will typically see messages like:
    -   `Failed to pull image "my-image:latest": rpc error: code = Unknown desc = Error response from daemon: manifest for my-image:latest not found`
    -   `pulling image "private/image:v1" ... unauthorized: authentication required`

## Resolution

-   **Fix Image Name**: specific the correct image name and tag in your YAML.
-   **Create ImagePullSecret**:
    If using a private registry, create a secret:
    ```bash
    kubectl create secret docker-registry my-registry-key \
      --docker-server=DOCKER_REGISTRY_SERVER \
      --docker-username=DOCKER_USER \
      --docker-password=DOCKER_PASSWORD \
      --docker-email=DOCKER_EMAIL
    ```
    Then add it to your Pod definition:
    ```yaml
    spec:
      containers:
      - name: my-container
        image: private/image:v1
      imagePullSecrets:
      - name: my-registry-key
    ```