# Day 25 - Kubernetes: Rollout, DaemonSet, Services, ConfigMap

## Rolling update and rollout

- A rolling update swaps old pods for new ones a few at a time. No downtime.
- Rollout commands work on a Deployment. Add `-n NAMESPACE` if it is not in default.

| Command | What it does |
| --- | --- |
| `kubectl set image deployment/web nginx=nginx:1.25` | Changes the image. This starts the rolling update. |
| `kubectl rollout status deployment/web` | Shows the update live until it finishes. |
| `kubectl rollout history deployment/web` | Lists the old versions (revisions). |
| `kubectl rollout undo deployment/web` | Goes back one version. |
| `kubectl rollout undo deployment/web --to-revision=1` | Goes back to a chosen revision. |
| `kubectl describe deployment web` | Shows the current image, replicas and update strategy. |

- In set image, `nginx` before the equals sign is the container name, not the image.
- A wrong image name leaves new pods stuck. Run rollout undo to fix it fast.

## DaemonSet

- A DaemonSet runs one pod on every node. A Deployment runs the number you choose.
- Use it for things every node needs, like log collectors or monitoring agents.
- A new node joins and it gets its pod by itself.
- In daemonset.yml: kind is DaemonSet, there is a selector and a template, and no replicas line.

| Command | What it does |
| --- | --- |
| `kubectl apply -f daemonset.yml` | Creates the DaemonSet from the file. |
| `kubectl get daemonsets` | Lists DaemonSets and how many pods are ready. |
| `kubectl get pods -o wide` | Shows which node each pod runs on. |
| `kubectl describe daemonset NAME` | Shows details and events if a pod fails. |
| `kubectl delete -f daemonset.yml` | Deletes the DaemonSet and its pods. |

## Services (short points)

- Pods die and their IPs change. A Service gives them one steady address.
- The pod wears a label. The Service has a selector. The selector matches the label.
- Three types: ClusterIP, NodePort, LoadBalancer.
- ClusterIP: inside the cluster only, for example backend to frontend. It is the default.
- NodePort: opens one port on every node, so traffic from outside can reach it. Range is 30000 to 32767.
- LoadBalancer: one cloud load balancer in front of the Service.
- Ingress is a separate thing. It sits in front of Services and routes by path.
- Empty endpoints means the selector does not match the label.

## Service commands

| Command | What it does |
| --- | --- |
| `kubectl expose deployment web --port=80 --type=NodePort` | Makes a Service for the deployment web. Port 80 is the Service port. |
| `kubectl expose deployment web --port=80 --type=ClusterIP` | Same, but only reachable inside the cluster. |
| `kubectl apply -f service.yml` | Creates the Service from a file (declarative way). |
| `kubectl get services` | Lists Services, their type, cluster IP and ports. |
| `kubectl get svc -n NAMESPACE` | Short name svc, and looks in one namespace. |
| `kubectl describe service web` | Shows the selector, ports and endpoints. |
| `kubectl get endpoints` | Shows the pod IPs behind each Service. Empty means a mismatch. |
| `kubectl get pods --show-labels` | Shows each pod's labels, to compare with the selector. |
| `kubectl edit service web` | Opens the Service to fix the selector. |
| `kubectl delete service web` | Deletes the Service. The pods stay. |

- To reach a NodePort from your browser: open that port in the EC2 security group, then use the Elastic IP and the port.
- Path of a request: you, EC2, Service, pod.

## ConfigMap

- A ConfigMap holds normal settings, like a server address. Not passwords.
- One key as an env variable: `env` with `configMapKeyRef`. The word Key means one key.
- All keys at once: `envFrom` with `configMapRef`. The word From means take everything.
- The ConfigMap and the pod must be in the same namespace. A mismatch was a slip on 26 Nov.

| Command | What it does |
| --- | --- |
| `kubectl create configmap app-config --from-literal=COLOR=blue -n NAMESPACE` | Makes a ConfigMap with one key and value. |
| `kubectl apply -f configmap.yml` | Makes it from a YAML file instead. |
| `kubectl get configmap -n NAMESPACE` | Lists ConfigMaps in that namespace. |
| `kubectl describe configmap app-config -n NAMESPACE` | Shows the keys and values inside. |
| `kubectl exec -it POD -n NAMESPACE -- printenv` | Opens the pod and prints its env variables, to prove they arrived. |
| `kubectl delete configmap app-config -n NAMESPACE` | Deletes the ConfigMap. |

- `printenv` is one word, no space.

## Secret (class on 27 Nov)

- A Secret is for passwords.
- It is only base64 encoded, not encrypted. Hidden, not locked.
- Anyone with access can decode it to plain text.
- To do in class: make a Secret, then decode it yourself.
