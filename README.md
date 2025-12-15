Sample `kind` project (Windows PowerShell)

This repository contains a minimal example you can run with `kind` on Windows.

Files added:
- `kind-config.yaml` - `kind` config that maps `localhost:8080` to the cluster node `30080`.
- `namespace.yaml` - a `demo` namespace.
- `deployment.yaml` - `nginx` Deployment (2 replicas) in `demo` namespace.
- `service.yaml` - `NodePort` Service exposing the nginx deployment on `nodePort: 30080`.

Goal: access the demo nginx at `http://localhost:8080` from Windows host.

Prerequisites
- Docker Desktop installed and running.
- PowerShell (you're using it already).
- `kind` and `kubectl` installed and on `PATH`.

Quick steps (PowerShell)

1) Create the cluster using the provided `kind` config:

```powershell
kind create cluster --name kind-cluster --config "c:\Users\Prashant\kindcluster\kind-config.yaml"
```

2) Verify cluster is ready:

```powershell
kind get clusters
kubectl cluster-info --context kind-kind-cluster
kubectl get nodes
```

3) Deploy the demo manifests:

```powershell
kubectl apply -f "c:\Users\Prashant\kindcluster\namespace.yaml"
kubectl apply -f "c:\Users\Prashant\kindcluster\deployment.yaml"
kubectl apply -f "c:\Users\Prashant\kindcluster\service.yaml"
```

4) Confirm pods and service:

```powershell
kubectl -n demo get pods
kubectl -n demo get svc demo-nginx -o wide
```

5) Open the app in your browser:

- The `kind` config maps `localhost:8080` -> node `30080`. The `Service` uses `nodePort: 30080`, so open:

  http://localhost:8080

If it doesn't load immediately, wait a few seconds for pods to become Ready, or check logs:

```powershell
kubectl -n demo get pods
kubectl -n demo logs deployment/demo-nginx -l app=demo-nginx
```

Alternative: `kubectl port-forward` (PowerShell-safe ways)

- New PowerShell window (keeps output):

```powershell
Start-Process powershell -ArgumentList '-NoExit','-Command','kubectl -n demo port-forward svc/demo-nginx 8080:80'
```

- Background job (no new window; capture output later):

```powershell
Start-Job -ScriptBlock { kubectl -n demo port-forward svc/demo-nginx 8080:80 }
Get-Job
Receive-Job -Id <jobId> -Keep
```

- Start as a background process (no output to host console):

```powershell
Start-Process "kubectl" -ArgumentList "-n demo port-forward svc/demo-nginx 8080:80"
```

Cleaning up

```powershell
kubectl delete -f "c:\Users\Prashant\kindcluster\service.yaml" -n demo
kubectl delete -f "c:\Users\Prashant\kindcluster\deployment.yaml" -n demo
kubectl delete -f "c:\Users\Prashant\kindcluster\namespace.yaml"
kind delete cluster --name kind-cluster
```

Notes
- `nodePort` uses the range 30000-32767. We intentionally set `nodePort: 30080` and mapped host `8080 -> 30080` so you can use `http://localhost:8080`.
- If Docker restarts and `kind` node containers are only stopped, run `docker start <container-name>` then `kubectl get nodes`.
- If containers are removed, re-run `kind create cluster`.

If you want, I can now:
- create the cluster for you (I can only produce commands for you to run in your PowerShell), or
- walk you through executing these steps in your terminal one-by-one.

Which would you like next?
