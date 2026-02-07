# Simple Python App for CrashLoopBackOff Demo

This directory contains a simple Python application designed to demonstrate **CrashLoopBackOff** scenarios. It is not a production application.

## Purpose

The app helps reproduce:
-   **Liveness Probe Failures**: `app.py` has a `/health` endpoint that can be configured to fail.
-   **Container Crashing**: If passed specific environment variables or args, the app can exit immediately.

## Usage

### 1. Build the Image
```bash
docker build -t my-crash-app .
# OR for multi-arch
docker build --platform=linux/amd64 -t my-crash-app .
```

### 2. Run locally (Optional)
```bash
docker run -p 8000:8000 my-crash-app
```
Access at `http://localhost:8000`.

### 3. Use in Kubernetes
Refer to the YAML files in the parent directory (`../02-CrashLoopBackOff`) to see how this image is used to simulate errors.

## Files
-   **app.py**: Simple Flask server.
-   **Dockerfile**: Instructions to containerize the app.