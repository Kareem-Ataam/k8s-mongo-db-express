# MongoDB + Mongo-express (Kubernetes)

This repository contains a minimal set of Kubernetes manifests to run a MongoDB instance and the mongo-express web UI that connects to it.

## Application Workflow:

The figure below shows the workflow of the app:
![](./images/MONGO.png)

## Files in this folder

- `mongo-express-dep.yaml` — Deployment for `mongo-express`.
- `mongo-express-service.yaml` — Service for `mongo-express`.
- `mongo-express-configmap.yaml` — ConfigMap used by `mongo-express` for the Mongo server hostname.
- `mongodb-dep.yaml` — Deployment for MongoDB.
- `mongodb-service.yaml` — Service for MongoDB.
- `mongodb-secret.yaml` — Secret containing `MONGO_INITDB_ROOT_USERNAME` and `MONGO_INITDB_ROOT_PASSWORD`.

## What this repo does:

- Inputs: the YAML manifest files in this folder.
- Outputs: a running MongoDB database and the mongo-express admin UI in your Kubernetes cluster.
- Success criteria: Pods are Running, `mongo-express` UI reachable in browser, mongo-express connects to the MongoDB pod.
- Error modes: missing/incorrect secret keys, wrong configmap, or resource name typos.

## Prerequisites

- kubectl configured to communicate with your cluster (e.g., minikube, kind, a cloud cluster).
- If using Minikube, `minikube` CLI is installed and the cluster is running.
- You should run commands from this folder (where the YAML files live).

## Recommended deployment order

1. Apply the secret and configmap (they are referenced by deployments):

```bash
kubectl apply -f mongodb-secret.yaml
kubectl apply -f mongo-express-configmap.yaml
```

2. Deploy MongoDB and its Service:

```bash
kubectl apply -f mongodb-dep.yaml
kubectl apply -f mongodb-service.yaml
```

3. Deploy mongo-express and its Service:

```bash
kubectl apply -f mongo-express-dep.yaml
kubectl apply -f mongo-express-service.yaml
```

## How to access mongo-express

Option A — Use `minikube service` (recommended when using Minikube):

1. Run `kubectl get svc` to list services and note the mongo-express service name (it will be one of the `Service` resources in this folder).
2. Use `minikube service <service-name>` to get a URL you can open in your browser. Example:

```powershell
minikube service <service-name> --url
# a URL will be automatically opened in the browser to access the express UI
```

Option B — Port-forward to your local machine (works for any cluster):

```powershell
# replace <service-name> with the mongo-express service name from `kubectl get svc`
kubectl port-forward svc/<service-name> 8081:8081
# then open http://localhost:8081
```

## Verification & debugging

- Check pods and their status:

```powershell
kubectl get pods -o wide
kubectl describe pod <pod-name>
```

- Check logs (helpful for mongo-express start/connect issues):

```powershell
kubectl logs deployment/<deployment-name>
# e.g.
kubectl logs deployment/monogexpress-deployment
```

- Verify services:

```powershell
kubectl get svc
kubectl describe svc <service-name>
```

Notes and common issues

- Secrets: `mongodb-secret.yaml` must include the correct keys referenced by `mongo-express` env vars:

  - `MONGO_INITDB_ROOT_USERNAME`
  - `MONGO_INITDB_ROOT_PASSWORD`

  If you need to create the secret manually (instead of applying the file), you can run:

```powershell
kubectl create secret generic mongodb-secret --from-literal=MONGO_INITDB_ROOT_USERNAME=<username> --from-literal=MONGO_INITDB_ROOT_PASSWORD=<password>
```

- ConfigMap: `mongo-express` reads the Mongo hostname from the configmap key `ME_CONFIG_MONGODB_SERVER`. Make sure the value matches the DNS name of the MongoDB service (usually the `mongodb` service name defined in `mongodb-service.yaml`).

## Cleanup

To remove everything created by these manifests (run from the folder containing the YAMLs):

```powershell
kubectl delete -f .
```

Or delete individual resources:

```powershell
kubectl delete -f mongo-express-dep.yaml
kubectl delete -f mongo-express-service.yaml
kubectl delete -f mongodb-dep.yaml
kubectl delete -f mongodb-service.yaml
kubectl delete -f mongodb-secret.yaml
kubectl delete -f mongo-express-configmap.yaml
```

## Troubleshooting checklist

- Are pods `CrashLoopBackOff` or failing to start? Check `kubectl describe pod` and `kubectl logs`.
- Does mongo-express fail to connect? Confirm the secret values and that the configmap's server name matches the MongoDB service name. Use `kubectl exec` into a pod or `kubectl run -it --rm --image=appropriate/curl curl-test -- bash` for network checks inside the cluster.
- If the service doesn't expose a port externally, use `kubectl port-forward` or change the Service type to `NodePort` (careful: exposing services publicly may have security implications).

## Edge cases

- Running multiple namespaces: these commands assume `default` namespace. If you use another namespace, add `-n <namespace>` to kubectl commands.
- Using external MongoDB: update the configmap or env vars so `mongo-express` points to the external address and make sure network rules allow access.

## Testing and verification:

The URL that will open in the browser will ask you about a name and password, use the defaults which are **_admin_** as username and **_pass_** as password:
![](./images/express-1.png)

Then I created a database called **_Testing_DB_** just for testing:
![](./images/express-2.png)
