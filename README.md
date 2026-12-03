# Build and Deploy a Docker Image to a Kubernetes Cluster

## Scenario

A development team wants to adopt a containerized microservices architecture. This lab tests whether a sample Go application, `echo-web`, can be built into a Docker image, pushed to Google Container Registry, and deployed to a Google Kubernetes Engine (GKE) cluster.

The app reports configuration data about the system it runs on and listens on TCP port 8000 by default.

## Requirements

| Item | Value |
|------|-------|
| Cluster name | `echo-cluster` |
| Cluster zone | `us-central1-c` |
| Node count / machine type | 2 x `e2-standard-2` |
| Image repository name | `echo-app` |
| Image tag | `v1` |
| Registry hostname | `gcr.io` |
| Deployment name | `echo-web` |
| Service port | 80 (forwarding to container port 8000) |

## Prerequisites

- A Google Cloud project (the lab provides a temporary one)
- Cloud Shell (with `gcloud`, `kubectl`, and Docker preinstalled)
- The source archive `echo-web.tar.gz` in the bucket `gs://<PROJECT_ID>`

## Steps

### 1. Create the Kubernetes cluster

```bash
export PROJECT_ID=$(gcloud config get-value project)
gcloud config set compute/zone us-central1-c

gcloud container clusters create echo-cluster \
  --zone us-central1-c \
  --num-nodes 2 \
  --machine-type e2-standard-2

gcloud container clusters get-credentials echo-cluster --zone us-central1-c
kubectl get nodes
```

### 2. Build a tagged Docker image

```bash
gsutil cp gs://$PROJECT_ID/echo-web.tar.gz .
tar -xzf echo-web.tar.gz
cd echo-web

docker build -t echo-app:v1 .
docker images
```

### 3. Push the image to Google Container Registry

```bash
docker tag echo-app:v1 gcr.io/$PROJECT_ID/echo-app:v1

gcloud auth configure-docker
docker push gcr.io/$PROJECT_ID/echo-app:v1

gcloud container images list
gcloud container images list-tags gcr.io/$PROJECT_ID/echo-app
```

### 4. Deploy the application to the cluster

```bash
kubectl create deployment echo-web --image=gcr.io/$PROJECT_ID/echo-app:v1

kubectl expose deployment echo-web \
  --type=LoadBalancer --port 80 --target-port 8000

kubectl get pods
kubectl get service echo-web --watch
```

Once `EXTERNAL-IP` is assigned, verify the app:

```bash
curl http://<EXTERNAL-IP>
```
## Screenshots

[Screenshot 1](https://github.com/user-attachments/assets/422f1eea-7d79-4797-8080-e426d0a59a1e)

[Screenshot 2](https://github.com/user-attachments/assets/f20501c0-f3fb-4ee0-9670-84c4c7cf2da7)

[Screenshot 3](https://github.com/user-attachments/assets/277e988b-9411-4a76-96e0-3e7de4ad9f48)

[Screenshot 4](https://github.com/user-attachments/assets/1ebb2b00-9170-4ae8-a5e5-8373a33ad353)




## Troubleshooting

- **`ImagePullBackOff`:** Run `kubectl describe pod <pod-name>` and confirm the image path matches what was pushed.
- **Page doesn't load:** Confirm `--port 80` and `--target-port 8000` are not swapped, and check `kubectl get service echo-web`.
- **`gke-gcloud-auth-plugin` warning:** Run `gcloud components install gke-gcloud-auth-plugin`, then rerun `get-credentials`.
- **Push denied:** Rerun `gcloud auth configure-docker`.


## Key Concepts Practiced

- Building and tagging Docker images
- Pushing images to Google Container Registry
- Creating a GKE cluster with `gcloud`
- Deploying workloads and exposing them with a `LoadBalancer` service using `kubectl`
- Mapping a service port to a container port

## Disclaimer

This repository documents my own work on a training lab for learning purposes. Lab names, values, and project IDs may differ between runs.
