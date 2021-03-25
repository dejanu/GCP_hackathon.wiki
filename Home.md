GCP cheatsheet

**gcloud SDK**
```bash



### list/set gcp project:
```bash
gcloud projects create <PROJECT_ID> --organization=<ORGANIZATION_ID>
gcloud config list project
gcloud config set project <my-project>
```

### Get project id:
```bash
export PROJECT_ID=$(gcloud config get-value core/project)
export PROJECT=$(gcloud info --format='value(config.project)')
```
### Get/Set compute zone/region:
```bash
gcloud config get-value compute/region
gcloud config get-value compute/zone

gcloud config set compute/zone us-east1-d
gcloud config set compute/region us-east1
```
### Enable API:
```bash
gcloud services enable texttospeech.googleapis.com
```


### Create k8s cluster:

```bash
gcloud container clusters create hello-world \
                --num-nodes 2 \
                --machine-type n1-standard-1 \
                --zone us-central1-a
```

### list k8s cluster
```bash
gcloud container clusters list
```

###  Create deployment:
```bash
kubectl create deployment hello-node \
    --image=gcr.io/PROJECT_ID/IMAGE_NAME:TAG

```

### Create service:
```bash
kubectl expose deployment hello-node --type="LoadBalancer" --port=8080

```

### Create deployment and service imperative:
```bash
kubectl create -f deployment.yaml
kubectl create -f service.yaml
```

###  Get external IP, nodes, pods
```bash

kubectl get service
kubectl get deployments
kubectl get nodes
kubectl get pods
kubectl get pods -o=jsonpath='{range .items[*]}{"\n"}{.metadata.name}{":\t"}{range .spec.containers[*]}{.image}{", "}{end}{end}' |sort
```

