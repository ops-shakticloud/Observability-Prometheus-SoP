# Prometheus and Grafana setup on BCM Kubernetes

## Step 1: Add the Prometheus Community Helm repo

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

<img width="1589" height="242" alt="helm repo add" src="https://github.com/user-attachments/assets/a9cd76f9-2db9-4566-8c3f-bb43b6f548d9" />

```bash
helm repo update
```

<img width="1639" height="251" alt="helm repo update" src="https://github.com/user-attachments/assets/96413565-aed5-4a3c-bebd-34d0fc53795b" />

## Step 2: Create a dedicated namespace

```bash
kubectl create namespace monitoring
```

<img width="1323" height="659" alt="kubectl create namespace" src="https://github.com/user-attachments/assets/70d3d547-759c-4d25-8a61-3986b76c8693" />

## Step 3: Install the stack

```bash
helm install prometheus prometheus-community/kube-prometheus-stack --namespace monitoring
```

<img width="1614" height="502" alt="helm install output" src="https://github.com/user-attachments/assets/822e2773-4812-44ff-b932-7845b4d6610d" />

```bash
kubectl get pods -n monitoring
```

<img width="1242" height="819" alt="monitoring pods" src="https://github.com/user-attachments/assets/1c41ee80-997c-4109-80c3-dfd61b9d295c" />

## Step 4: Access Grafana

Edit the `prometheus-grafana` service: set the type to `NodePort`, add a `nodePort` field in the `ports` section, and set `clusterIP` to the IP of a master node (NATed with a public IP).

<img width="940" height="82" alt="edit grafana service" src="https://github.com/user-attachments/assets/02ee40ac-34a8-482d-b55a-79f72e7e9d25" />

<img width="899" height="656" alt="grafana service yaml" src="https://github.com/user-attachments/assets/d3c7cb8a-95a4-4b41-8b7d-2b3c1732958f" />

```bash
kubectl get svc -A | grep -i monitoring
```

<img width="1226" height="234" alt="monitoring services" src="https://github.com/user-attachments/assets/1273a823-faa8-4ca0-bac9-71ff29f8b5af" />

> [!NOTE]
> Check the PXE IP of the `kubernetes-master-01` server and request a firewall rule to allow access from the jump server to master-01 over port `31487`.
> Add a route from the jump server to the PXE IP of the server (ping the gateway).

```bash
ip r add <jump server> via <PXE gateway> dev eno8303
```

Check the `prometheus-grafana` pod:

```bash
kubectl get pods -A -o wide | grep monitoring
```

<img width="1773" height="255" alt="grafana pod" src="https://github.com/user-attachments/assets/7f574c62-1612-417e-a3c4-73ee9645390c" />

Open `http://<nodeIP>:<nodePort>`:

<img width="940" height="170" alt="grafana login page" src="https://github.com/user-attachments/assets/39ca258c-53ef-4ae3-9e09-7b2d482f9924" />

Get the Grafana admin password:

- Username: `admin`
- Password:

```bash
kubectl get secret prometheus-grafana -n monitoring -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

To verify Grafana locally:

```bash
kubectl port-forward svc/prometheus-grafana 3000:80 -n monitoring
```

Then open http://localhost:3000

## Step 5: Access Prometheus (optional – not needed when using NodePort)

To verify Prometheus locally:

```bash
kubectl port-forward svc/prometheus-kube-prometheus-prometheus 9090:9090 -n monitoring
```

Then open http://localhost:9090

## Step 6: Access the Grafana portal

<img width="940" height="602" alt="grafana dashboard" src="https://github.com/user-attachments/assets/b8d75c37-58d9-409c-871b-a62a1f6ce50b" />
