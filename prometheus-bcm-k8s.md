# Prometheus and Grafana setup on BCM Kubernetes


## Step 1: Add the Prometheus Community Helm Repo
```
helm repo add prometheus-community https://github.io
```

<img width="1589" height="242" alt="image" src="https://github.com/user-attachments/assets/a9cd76f9-2db9-4566-8c3f-bb43b6f548d9" />


```
helm repo update
```
<img width="1639" height="251" alt="image" src="https://github.com/user-attachments/assets/96413565-aed5-4a3c-bebd-34d0fc53795b" />



## Step 2: Create a Dedicated Namespace

```
$ kubectl create namespace monitoring
```
<img width="1323" height="659" alt="image" src="https://github.com/user-attachments/assets/70d3d547-759c-4d25-8a61-3986b76c8693" />


## Step 3: Install the Stack

```
$ helm install prometheus prometheus-community/kube-prometheus-stack  --namespace monitoring

```

<img width="1614" height="502" alt="image" src="https://github.com/user-attachments/assets/822e2773-4812-44ff-b932-7845b4d6610d" />


```
$ kubectl get pods -n monitoring
```
<img width="1242" height="819" alt="image" src="https://github.com/user-attachments/assets/1c41ee80-997c-4109-80c3-dfd61b9d295c" />



## Step 4: Access Grafana


### set the type to NodePort , add nodePort field in ports section, and set clusterIP to ip of a master node ( natted with public IP)
<img width="940" height="82" alt="image" src="https://github.com/user-attachments/assets/02ee40ac-34a8-482d-b55a-79f72e7e9d25" />

<img width="899" height="656" alt="image" src="https://github.com/user-attachments/assets/d3c7cb8a-95a4-4b41-8b7d-2b3c1732958f" />

```
kubectl  get svc -A|grep -i monitoring
```

<img width="1226" height="234" alt="image" src="https://github.com/user-attachments/assets/1273a823-faa8-4ca0-bac9-71ff29f8b5af" />


NOTE: Check the PXE IP of the kubernetes-master-01 server and request firewall rule to allow access from jump server to master-01 over port 31487
add the route from jump to PXE IP of server ( ping gateway)

```
root@<nodeIP edited and updated in yaml>:~# ip r add <jump server> via <PXE gateway> dev eno8303
```

check `prometheus-grafana` pod
```
kubectl  get pods -A -o wide|grep monitoring
```
<img width="1773" height="255" alt="image" src="https://github.com/user-attachments/assets/7f574c62-1612-417e-a3c4-73ee9645390c" />


access the <nodeIP>:<nodeport>
<img width="940" height="170" alt="image" src="https://github.com/user-attachments/assets/39ca258c-53ef-4ae3-9e09-7b2d482f9924" />


get Admin password for grafana

Username: admin
Password: `kubectl get secret prometheus-grafana -n monitoring -o jsonpath="{.data.admin-password}" | base64 --decode ; echo`




Verify grafana locally as:
```
kubectl port-forward svc/prometheus-grafana 3000:80 -n monitoring
```
Open http://localhost:3000

## Step 5: Access Prometheus (Optional – not required as we are using nodeport)

Verify Prometheus locally as:
```
kubectl port-forward svc/prometheus-kube-prometheus-prometheus 9090:9090 -n monitoring
```
and open http://localhost:9090


Step6: Access the Grafana portal

<img width="940" height="602" alt="image" src="https://github.com/user-attachments/assets/b8d75c37-58d9-409c-871b-a62a1f6ce50b" />



