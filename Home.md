Welcome to the GCP_notes wiki!

* Check gcp project:
```bash
gcloud config list project
```

# Switch gcp project:
```bash
gcloud config set project hack-disability3

```

# Get project id:
```bash
export PROJECT_ID=$(gcloud config get-value core/project)
```

# Enable API:
```bash
gcloud services enable texttospeech.googleapis.com
```


* Create k8s cluster:

```bash
gcloud container clusters create hello-world \
                --num-nodes 2 \
                --machine-type n1-standard-1 \
                --zone us-central1-a
```

* Create deployment:
```bash
kubectl create deployment hello-node \
    --image=gcr.io/PROJECT_ID/IMAGE_NAME:TAG

```

* Create service:
```bash
kubectl expose deployment hello-node --type="LoadBalancer" --port=8080

```

