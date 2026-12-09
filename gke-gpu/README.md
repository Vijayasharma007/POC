# Ollama on GKE with a T4 GPU and the Gateway API (demo)

This demo runs an open-source LLM (`gemma3:4b`) with **Ollama** on the cheapest GKE GPU, an **NVIDIA T4 on a Spot VM**. It exposes the model to the internet through the **GKE Gateway API**.

```
Internet ─► Gateway (Google external load balancer, public IP)
              │  HTTPRoute
              ▼
           ollama-service (ClusterIP :80)
              ▼
           Ollama pod ── nvidia.com/gpu: 1 ──► T4 node (n1-standard-4, Spot, any of zones a/b/c/f)
              │
              └── PVC 30Gi ──► persistent disk (/root/.ollama, keeps the model)
```

## Files
| File | What it contains |
|---|---|
| `k8s/ollama.yaml` | PVC, Deployment (Ollama on the GPU) and Service |
| `k8s/gateway.yaml` | Gateway, HTTPRoute and GCPBackendPolicy (300s timeout) |
| `frontend/index.html` | ChatGPT-style web chat UI (Step 6b) |

## Prerequisites
- `gcloud` and `kubectl` installed, and you're logged in (`gcloud auth login`)
- T4 GPU quota in the region (check in step 0)

---

## Step 0: Set variables and check quota
```bash
export PROJECT_ID=kubeflow-mlops-test
export REGION=us-central1
export ZONE=us-central1-c          # cluster zone (the GPU node may land in a, b, c or f)
export CLUSTER=ollama-demo

gcloud config set project $PROJECT_ID
gcloud services enable container.googleapis.com compute.googleapis.com

# Zones that have T4s
gcloud compute accelerator-types list --filter="name:nvidia-tesla-t4 AND zone:$REGION"

# T4 quota (want PREEMPTIBLE_NVIDIA_T4_GPUS limit >= 1)
gcloud compute regions describe $REGION --format=json | grep -B1 -A1 '"NVIDIA_T4\|PREEMPTIBLE_NVIDIA_T4'
```

## Step 1: Create the cluster
A small zonal Standard cluster with one CPU node for system pods, and Gateway API turned on.
```bash
gcloud container clusters create $CLUSTER \
  --location $ZONE \
  --machine-type e2-standard-2 \
  --num-nodes 1 \
  --gateway-api=standard

gcloud container clusters get-credentials $CLUSTER --location $ZONE
```
**Verify:**
```bash
kubectl get nodes
kubectl get gatewayclass        # must list gke-l7-global-external-managed
```

## Step 2: Create the T4 GPU node pool

> **Why several zones?** Spot T4s often run out in a single zone (`ZONE_RESOURCE_POOL_EXHAUSTED`). Listing all four T4 zones lets the autoscaler create the node wherever stock is available. `--total-max-nodes 1` keeps it to **one GPU in total**.

| Flag | Meaning |
|---|---|
| `--node-locations a,b,c,f` | The GPU node may be created in any of these zones |
| `gpu-driver-version=default` | GKE installs the NVIDIA driver automatically |
| `--spot` | About 60–90% cheaper (the node can be taken back at any time) |
| `--num-nodes 0` | No GPU node until a pod asks for one |
| `--total-min-nodes 0 --total-max-nodes 1` | Scale between 0 and 1 GPU node across all zones |
| `--location-policy ANY` | Use any zone that has capacity |

### Option A: Spot T4 (cheapest, recommended for a demo)
```bash
gcloud container node-pools create t4-pool \
  --cluster $CLUSTER \
  --location $ZONE \
  --node-locations us-central1-a,us-central1-b,us-central1-c,us-central1-f \
  --machine-type n1-standard-4 \
  --accelerator type=nvidia-tesla-t4,count=1,gpu-driver-version=default \
  --spot \
  --num-nodes 0 \
  --enable-autoscaling --total-min-nodes 0 --total-max-nodes 1 --location-policy ANY
```

### Option B: On-demand T4 (use if Spot is out of stock in every zone)
This costs about 2–3× more but is far less likely to run out, and it isn't taken back mid-demo. Use the same command **without `--spot`**:
```bash
gcloud container node-pools create t4-ondemand-pool \
  --cluster $CLUSTER \
  --location $ZONE \
  --node-locations us-central1-a,us-central1-b,us-central1-c,us-central1-f \
  --machine-type n1-standard-4 \
  --accelerator type=nvidia-tesla-t4,count=1,gpu-driver-version=default \
  --num-nodes 0 \
  --enable-autoscaling --total-min-nodes 0 --total-max-nodes 1 --location-policy ANY
```
You can create both pools. The autoscaler normally prefers whichever node is cheaper.

**Verify:**

With `--num-nodes 0`, **no GPU node exists yet**. It's created in Step 3 when the Ollama pod asks for a GPU. Run these checks after Step 3:
```bash
kubectl get nodes -L cloud.google.com/gke-accelerator,topology.kubernetes.io/zone,cloud.google.com/gke-spot
# A node shows: nvidia-tesla-t4   us-central1-X   true

# If no node appears, find out why the GPU VM wasn't created
gcloud compute instance-groups managed list --filter="name~t4"
gcloud compute instance-groups managed list-errors <MIG_NAME> --zone <ZONE> --limit 5

kubectl describe node -l cloud.google.com/gke-accelerator=nvidia-tesla-t4 | grep -E "nvidia.com/gpu|Taints"
# Expect: nvidia.com/gpu: 1
#         Taints: nvidia.com/gpu=present:NoSchedule

# Driver installer pods
kubectl get pods -n kube-system | grep -i nvidia
```

## Step 3: Deploy Ollama (PVC + Deployment + Service)
```bash
kubectl create namespace ollama
kubectl apply -n ollama -f k8s/ollama.yaml
```
**What happens next (about 5–8 min):**

1. The pod is **Pending**, showing `Insufficient nvidia.com/gpu` because no GPU node exists yet.
2. The cluster autoscaler sees it and **creates a T4 node** in a zone with capacity (`TriggeredScaleUp`).
3. GKE installs the NVIDIA driver, and the node advertises `nvidia.com/gpu: 1`.
4. The pod is **scheduled**, and the PVC disk is created and attached in the **same zone** as the node.
5. **ContainerCreating** while the Ollama image downloads, then **Running** while the model downloads, then **Ready**.

```bash
kubectl get pods -n ollama -w                              # watch Pending → ContainerCreating → Running
kubectl describe pod -n ollama -l app=ollama | tail -15    # TriggeredScaleUp, Scheduled, AttachVolume
```
**Verify:**
```bash
kubectl get pvc -n ollama               # STATUS = Bound
kubectl get pv                          # the persistent disk GKE created
kubectl get pods -n ollama -o wide      # Running, on the T4 node
kubectl get svc -n ollama               # ollama-service ClusterIP :80

kubectl logs -n ollama deploy/ollama -f # watch the "pulling gemma3:4b" progress, then Ctrl+C
```
**Check that the model runs on the GPU:**
```bash
kubectl exec -n ollama deploy/ollama -- ollama list                    # gemma3:4b listed
kubectl exec -n ollama deploy/ollama -- ollama run gemma3:4b "hi"       # loads it on the GPU
kubectl exec -n ollama deploy/ollama -- ollama ps                       # PROCESSOR = 100% GPU
kubectl logs -n ollama deploy/ollama | grep -i -E "cuda|Tesla T4"       # GPU detected
```

## Step 4: Test inside the cluster (before exposing it)
```bash
kubectl port-forward -n ollama svc/ollama-service 11434:80
```
In a second terminal:
```bash
curl http://localhost:11434/
# Ollama is running

curl http://localhost:11434/api/generate \
  -d '{"model":"gemma3:4b","prompt":"What is Kubernetes?","stream":false}'
```
Press `Ctrl+C` in the first terminal to stop the port-forward.

## Step 5: Expose it with the Gateway API
```bash
kubectl apply -n ollama -f k8s/gateway.yaml
```
**Verify** (the load balancer takes about 3–5 minutes):
```bash
kubectl get gateway -n ollama -w
# Wait for ADDRESS = <public IP> and PROGRAMMED = True, then Ctrl+C

kubectl describe gateway -n ollama ollama-gateway
kubectl describe httproute -n ollama ollama-route      # Accepted / ResolvedRefs = True
kubectl get gcpbackendpolicy -n ollama

# Google Cloud resources the Gateway created
gcloud compute forwarding-rules list
gcloud compute backend-services list
```

## Step 6: Call the model from the internet
```bash
IP=$(kubectl get gateway ollama-gateway -n ollama -o jsonpath='{.status.addresses[0].value}')
echo $IP
```
**Health:**
```bash
curl http://$IP/
# Ollama is running
```
**List models:**
```bash
curl http://$IP/api/tags
```
**Generate (Ollama API):**
```bash
curl http://$IP/api/generate \
  -d '{"model":"gemma3:4b","prompt":"Explain GPU in one line","stream":false}'
```
**Chat (Ollama API):**
```bash
curl http://$IP/api/chat \
  -d '{"model":"gemma3:4b","messages":[{"role":"user","content":"Hello from GKE"}],"stream":false}'
```
**OpenAI-compatible API:**
```bash
curl http://$IP/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"gemma3:4b","messages":[{"role":"user","content":"What is a T4 GPU?"}]}'
```
**Streaming (tokens appear as they're generated):**
```bash
curl http://$IP/api/generate -d '{"model":"gemma3:4b","prompt":"Write a haiku about Kubernetes"}'
```
If you get `502` or "no healthy upstream" right after step 5, the load balancer is still setting up. Wait 2–3 minutes and try again.

## Step 6b: ChatGPT-style web UI
`frontend/index.html` is a single-file chat page with no build step and no dependencies. It streams answers token by token from Ollama through **localhost (port-forward)** or the **Gateway IP**.

Features: streaming replies, chat history, a model picker (from `/api/tags`), a system prompt, a Stop button, tokens/sec stats, and code-block formatting.

**1. Serve the page from localhost.** Ollama only accepts browser (CORS) requests from `http://localhost:*` pages, so don't open the file directly with `file://`.
```bash
cd frontend
python3 -m http.server 5500
# open http://localhost:5500 in your browser
```

**2. Pick the endpoint** in the left sidebar:

| Mode | What to run first | Endpoint in the UI |
|---|---|---|
| Local (port-forward) | `kubectl port-forward -n ollama svc/ollama-service 11434:80` | `http://localhost:11434` (the **localhost** button) |
| Public (Gateway) | Step 5 done; `kubectl get gateway -n ollama` shows an ADDRESS | `http://<GATEWAY_IP>` (the **Gateway IP** button) |

**3. Chat.** Type a message and press Enter. The header shows tokens/sec, which is the GPU at work (a T4 with `gemma3:4b` gives about 50 tok/s).

```
Browser (http://localhost:5500)
   │  POST /api/chat  {"stream": true}   ← NDJSON stream, one token chunk per line
   ▼
localhost:11434 (port-forward)   or   http://<GATEWAY_IP> (Gateway → HTTPRoute)
   ▼
ollama-service → Ollama pod → T4 GPU
```

**Troubleshooting the UI**

| Problem | Fix |
|---|---|
| "Cannot reach …" | Is the port-forward running, or does the Gateway have an IP? Test with `curl <endpoint>/` |
| `HTTP 403` on every request | You opened the file via `file://` or a non-localhost URL. Serve it with `python3 -m http.server 5500` and open `http://localhost:5500` |
| Port already in use | Another app has the port (8080 is often Jenkins). Use a different local port, e.g. `11434:80` |
| To host the UI elsewhere (not localhost) | Add env `OLLAMA_ORIGINS` with your UI's URL (e.g. `http://my-ui.example.com`) to the Ollama Deployment |

## Step 7: Show that the PVC keeps the model
```bash
kubectl delete pod -n ollama -l app=ollama        # kill the pod
kubectl get pods -n ollama -w                     # a new pod starts (Ctrl+C)
kubectl exec -n ollama deploy/ollama -- ollama list   # gemma3:4b is still there, no re-download
```

## Step 8: Pause without deleting (saves GPU cost)
```bash
kubectl scale deploy/ollama -n ollama --replicas=0   # the GPU node scales down to 0 after ~10 min
kubectl scale deploy/ollama -n ollama --replicas=1   # resume (node comes back, model is still on the PVC)
```

## Step 9: Delete the entire setup

Delete things **in this order**. Kubernetes objects go first so that GKE removes the cloud resources it created (load balancer, NEGs, persistent disk). Deleting the cluster first can leave those resources behind and still billing.

```bash
# Re-set the variables if this is a new terminal
export PROJECT_ID=kubeflow-mlops-test
export ZONE=us-central1-c
export CLUSTER=ollama-demo
gcloud config set project $PROJECT_ID
```

### 9.1 Delete the Gateway (removes the external load balancer and public IP)
```bash
kubectl delete -n ollama -f k8s/gateway.yaml
kubectl get gateway -n ollama                 # No resources found
```

### 9.2 Delete Ollama (Deployment, Service, PVC → persistent disk)
```bash
kubectl delete -n ollama -f k8s/ollama.yaml
kubectl get pvc -n ollama                     # No resources found
kubectl get pv                                # the pvc-xxxx volume is gone
```

### 9.3 Delete the namespace
```bash
kubectl delete namespace ollama
```

### 9.4 Delete the GPU node pool (optional; the cluster delete also removes it)
```bash
gcloud container node-pools delete t4-pool \
  --cluster $CLUSTER --location $ZONE --quiet
# If you created the on-demand pool too
gcloud container node-pools delete t4-ondemand-pool \
  --cluster $CLUSTER --location $ZONE --quiet
```

### 9.5 Delete the cluster (removes all nodes, the control plane and GKE firewall rules)
```bash
gcloud container clusters delete $CLUSTER --location $ZONE --quiet
```

### 9.6 Check that nothing is left over (each should return nothing for this demo)
```bash
gcloud container clusters list
gcloud compute instances list
gcloud compute disks list --filter="name~pvc OR name~gke-$CLUSTER"
gcloud compute forwarding-rules list
gcloud compute target-http-proxies list
gcloud compute url-maps list
gcloud compute backend-services list
gcloud compute network-endpoint-groups list
gcloud compute health-checks list
gcloud compute addresses list
gcloud compute firewall-rules list --filter="name~gke-$CLUSTER"
```

### 9.7 Remove leftovers by hand (only if 9.6 still shows demo resources)
GKE Gateway resource names start with `gkegw1-`.
```bash
# Persistent disks from the PVC
gcloud compute disks list --filter="name~pvc" --format="value(name,zone)"
gcloud compute disks delete <DISK_NAME> --zone <DISK_ZONE> --quiet   # the disk is in the GPU node's zone

# Load balancer pieces (delete in this order)
gcloud compute forwarding-rules delete <NAME> --global --quiet
gcloud compute target-http-proxies delete <NAME> --global --quiet
gcloud compute url-maps delete <NAME> --global --quiet
gcloud compute backend-services delete <NAME> --global --quiet
gcloud compute network-endpoint-groups delete <NAME> --zone <NEG_ZONE> --quiet
gcloud compute health-checks delete <NAME> --global --quiet

# Firewall rules created for the cluster
gcloud compute firewall-rules delete <NAME> --quiet
```

### 9.8 Clean up locally
```bash
kubectl config get-contexts
kubectl config delete-context gke_${PROJECT_ID}_${ZONE}_${CLUSTER}
kubectl config delete-cluster gke_${PROJECT_ID}_${ZONE}_${CLUSTER}
```

### One-shot teardown (copy and paste)
```bash
kubectl delete namespace ollama --wait=true
gcloud container clusters delete $CLUSTER --location $ZONE --quiet
gcloud compute disks list --filter="name~pvc"
gcloud compute forwarding-rules list
```

---

## Approximate cost (us-central1, check current pricing)
| Item | ≈ per hour |
|---|---|
| n1-standard-4 + T4 (Spot) | $0.15–0.25 |
| n1-standard-4 + T4 (on-demand, Option B) | ~$0.55 |
| e2-standard-2 (system node) | ~$0.07 |
| Load balancer forwarding rule | ~$0.025 |
| 30Gi persistent disk | ~$0.005 |
| Zonal cluster management fee | covered by the GKE free-tier credit |

A 2–3 hour demo costs about **$1**.

## Troubleshooting
| Problem | Check / fix |
|---|---|
| Pod stays `Pending` | `kubectl describe pod -n ollama -l app=ollama`. Look for a wrong nodeSelector, no GPU node, or insufficient CPU or memory |
| `Pod didn't trigger scale-up: max node group size reached` | The pool is already trying to create its one node and failing. Check `instance-groups managed list-errors` (Step 2) |
| `ZONE_RESOURCE_POOL_EXHAUSTED` (no GPU node appears) | Spot T4s are out of stock. Use the multi-zone pool (Step 2 Option A), or create the on-demand pool (Option B) |
| `volume node affinity conflict` | The PVC disk was created in a different zone from the GPU node. Run `kubectl delete -n ollama -f k8s/ollama.yaml`, then apply it again |
| `Insufficient nvidia.com/gpu` | The driver isn't ready yet. Wait 2–3 min and check `kubectl get pods -n kube-system \| grep nvidia` |
| PVC `Pending` | Normal until the pod is scheduled (`WaitForFirstConsumer`). The disk is then created in the node's zone |
| `ollama ps` shows CPU, not GPU | Check `kubectl logs` for CUDA errors and that `nvidia.com/gpu: 1` is in the limits |
| `502` / `no healthy upstream` | The LB is still setting up, or the pod isn't Ready. Run `kubectl get pods -n ollama` |
| Gateway has no ADDRESS | `kubectl describe gateway -n ollama ollama-gateway` and check that `--gateway-api=standard` is on the cluster |
| Response cut off after 30s | Check that the GCPBackendPolicy is applied (`kubectl get gcpbackendpolicy -n ollama`) |

## Lighter or faster models for a T4 (16 GB)
| Model | Size | Notes |
|---|---|---|
| `qwen2.5:1.5b` | ~1 GB | Fastest download and replies |
| `llama3.2:3b` | ~2 GB | Good general chat |
| `gemma3:4b` | ~3.3 GB | Default in this demo |
| `llama3.1:8b` | ~4.9 GB | Better quality, slower on a T4 |

To change the model, edit `MODEL` in `k8s/ollama.yaml`, run `kubectl apply -n ollama -f k8s/ollama.yaml`, and use the new name in your curl commands.

## Security note
The Gateway IP is **public**, and Ollama has **no login**. Anyone who finds the IP can use your GPU. This is fine for a short demo, but delete it afterwards (step 9). For anything longer, add a Cloud Armor IP allowlist or IAP.

---

## Command cheat sheet
| Task | Command |
|---|---|
| Create cluster | `gcloud container clusters create $CLUSTER --location $ZONE --machine-type e2-standard-2 --num-nodes 1 --gateway-api=standard` |
| Get kubeconfig | `gcloud container clusters get-credentials $CLUSTER --location $ZONE` |
| Create T4 pool (Spot, multi-zone) | `gcloud container node-pools create t4-pool --cluster $CLUSTER --location $ZONE --node-locations us-central1-a,us-central1-b,us-central1-c,us-central1-f --machine-type n1-standard-4 --accelerator type=nvidia-tesla-t4,count=1,gpu-driver-version=default --spot --num-nodes 0 --enable-autoscaling --total-min-nodes 0 --total-max-nodes 1 --location-policy ANY` |
| Create T4 pool (on-demand) | Same command, pool name `t4-ondemand-pool`, without `--spot` |
| Why no GPU node? | `gcloud compute instance-groups managed list-errors <MIG_NAME> --zone <ZONE>` |
| Deploy Ollama | `kubectl create ns ollama && kubectl apply -n ollama -f k8s/ollama.yaml` |
| Expose with a Gateway | `kubectl apply -n ollama -f k8s/gateway.yaml` |
| Get public IP | `kubectl get gateway ollama-gateway -n ollama -o jsonpath='{.status.addresses[0].value}'` |
| GPU nodes | `kubectl get nodes -L cloud.google.com/gke-accelerator` |
| Model on GPU? | `kubectl exec -n ollama deploy/ollama -- ollama ps` |
| Logs | `kubectl logs -n ollama deploy/ollama -f` |
| Pod problems | `kubectl describe pod -n ollama -l app=ollama` |
| Test | `curl http://$IP/api/generate -d '{"model":"gemma3:4b","prompt":"hi","stream":false}'` |
| Chat UI | `cd frontend && python3 -m http.server 5500` → open http://localhost:5500 |
| Pause | `kubectl scale deploy/ollama -n ollama --replicas=0` |
| Delete everything | `kubectl delete ns ollama && gcloud container clusters delete $CLUSTER --location $ZONE --quiet` |

---

## Appendix A: `k8s/ollama.yaml`
```yaml
# Ollama on a T4 GPU node: PVC (model storage) + Deployment + Service
---
# 1) PVC: a 30Gi persistent disk so the downloaded model survives pod restarts
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ollama-models-pvc
spec:
  accessModes:
    - ReadWriteOnce            # one node at a time (fine for 1 replica)
  storageClassName: standard-rwo   # GKE default: balanced persistent disk
  resources:
    requests:
      storage: 30Gi
---
# 2) Deployment: runs Ollama on the T4 GPU and pulls the model at startup
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ollama
spec:
  replicas: 1
  strategy:
    type: Recreate             # avoid two pods fighting over the RWO disk
  selector:
    matchLabels:
      app: ollama
  template:
    metadata:
      labels:
        app: ollama
    spec:
      nodeSelector:
        cloud.google.com/gke-accelerator: nvidia-tesla-t4   # GKE label on T4 nodes
      tolerations:                                          # GKE taints GPU nodes
        - key: nvidia.com/gpu
          operator: Equal
          value: present
          effect: NoSchedule
      containers:
        - name: ollama
          image: ollama/ollama:latest
          ports:
            - containerPort: 11434
          env:
            - name: OLLAMA_HOST
              value: "0.0.0.0"
            - name: OLLAMA_KEEP_ALIVE
              value: "-1"      # keep the model loaded in GPU memory
            - name: MODEL
              value: "gemma3:4b"
          command: ["/bin/sh", "-c"]
          args:
            - |
              ollama serve &
              until ollama list >/dev/null 2>&1; do sleep 1; done
              ollama pull "$MODEL"
              wait
          resources:
            requests:
              cpu: "2"
              memory: "8Gi"
              nvidia.com/gpu: 1
            limits:
              memory: "12Gi"
              nvidia.com/gpu: 1   # <- request 1 T4 GPU
          volumeMounts:
            - name: ollama-data
              mountPath: /root/.ollama   # Ollama stores models here
          readinessProbe:
            httpGet:
              path: /
              port: 11434
            periodSeconds: 10
      volumes:
        - name: ollama-data
          persistentVolumeClaim:
            claimName: ollama-models-pvc
---
# 3) Service: internal ClusterIP; the Gateway sends traffic here
apiVersion: v1
kind: Service
metadata:
  name: ollama-service
spec:
  type: ClusterIP
  selector:
    app: ollama
  ports:
    - protocol: TCP
      port: 80
      targetPort: 11434
```

## Appendix B: `k8s/gateway.yaml`
```yaml
# Expose Ollama to the internet with the GKE Gateway API
---
# 1) Gateway: GKE creates a Global External Application Load Balancer (public IP)
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: ollama-gateway
spec:
  gatewayClassName: gke-l7-global-external-managed
  listeners:
    - name: http
      protocol: HTTP
      port: 80
---
# 2) HTTPRoute: sends all traffic from the Gateway to ollama-service
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: ollama-route
spec:
  parentRefs:
    - name: ollama-gateway
  rules:
    - backendRefs:
        - name: ollama-service
          port: 80
---
# 3) Backend policy: the LB's default timeout is 30s, too short for LLM answers
apiVersion: networking.gke.io/v1
kind: GCPBackendPolicy
metadata:
  name: ollama-timeout
spec:
  default:
    timeoutSec: 300
  targetRef:
    group: ""
    kind: Service
    name: ollama-service
```
