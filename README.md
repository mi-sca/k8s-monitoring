# Monitoraggio K8s con Grafana + Prometheus

Questa repository mostra come configurare uno **stack di monitoraggio esterno** per Kubernetes usando **Prometheus** e **Grafana** su una VM dedicata. Include i passaggi per raccogliere metriche dai nodi tramite **Node Exporter** e informazioni sul cluster tramite **Kube-State-Metrics**.

**NOTA:** i log devo ancora implementarli

![alt text](img/Selection_011.jpg)

## Configurazione del laboratorio
- VM `monitoring` --> `10.80.32.239`
- VM `k8s-master` --> `10.80.32.227`
- VM `k8s-worker` --> `10.80.32.34`

## Prerequisiti
- Nella vm `monitoring` installato docker e docker compose.
- Cluster k8s funzionante
- Nella vm `k8s-master` Helm installato

## Preparazione della VM `monitoring`:

### **1) Crea la struttura del progetto:**
```bash
mkdir -p ~/monitoring/{prometheus,grafana}
cd ~/monitoring
```

### **2) Crea il file docker-compose con questa struttura:**
```yaml
# docker-compose.yml
services:

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - ./prometheus:/etc/prometheus
    ports:
      - "9090:9090"
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    volumes:
      - ./grafana:/var/lib/grafana
    ports:
      - "3000:3000"
    restart: unless-stopped
```

### **3) Configura Prometheus:**
Crea:
```yaml
# vi ~/monitoring/prometheus/prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
```

### **4) Avvio di docker-compose:**

Dentro a `~/monitoring`:
```bash
docker compose up -d
```
Verifica:
```bash
docker compose ps
```

Entrambi devono essere in `Running` senza Restart.

### **5) Verifica veloce:**

Vedere se gli indirizzi web si vedono:
- Prometheus --> `http://<ip_monitoring>:9090`
- Grafana --> `http://<ip_monitoring>:3000`

## Preparazione della VM `k8s-master`
Obiettivo:
* installare Node Exporter
* installare Kube-State-Metrics

### **1) Aggiungi i repo Helm**
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/
helm repo update
```
### **2) Installa Node Exporter:**

Node Exporter funziona come DaemonSet quindi basta installarlo sul `master` e in automatico si distribuisce su tutti i nodi del cluster k8s.

Installa:
```bash
helm install node-exporter prometheus-community/prometheus-node-exporter -n monitoring --create-namespace
```

Verifica:
```bash
kubectl get pods -n monitoring -o wide
```

Devi vedere un pod `node-exporter` per ogni nodo del cluster k8s

### **3) Installa Kube-state-metrics:**

Procedisempre sul nodo `k8s-master`:
```bash
helm install kube-state-metrics prometheus-community/kube-state-metrics -n monitoring
```
Verifica:
```bash
kubectl get pods -n monitoring
```

![alt text](img/Selection_006.jpg)

### **4) Kube State Metrics espone la porta 8080 come service ClusterIP**

Siccome Prometheus è fuori dal cluster, dobbiamo esporre KSM come NodePort.

Recupera il Service:
```bash
kubectl get svc -n monitoring kube-state-metrics
```
Rendi il service NodePort:
```bash
kubectl patch svc kube-state-metrics -n monitoring \
  -p '{"spec": {"type": "NodePort"}}'
```
![alt text](img/Selection_007.jpg)

### **5) Verifica se KSM risponde:**

Testa se gli endpoint rispondono:
```bash
# se il comando funziona ti risponde con delle metriche
curl http://10.80.32.34:30521/metrics

# se il comando funziona ti risponde con `ok`
curl http://10.80.32.34:30521/healthz

# se il comando funziona ti risponde con `ok`
curl http://10.80.32.34:30521/livez
```

## Configura Prometheus sulla VM `monitoring`

### **1) Modifica il file:**

```bash
nano ~/monitoring/prometheus/prometheus.yml
```
E aggiungi queste scrape jobs:
```yaml
global:
  scrape_interval: 15s

scrape_configs:

  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node_exporter'
    static_configs:
      - targets:
          - '<ip-k8s-master>:9100'
          - '<ip-k8s-worker>:9100'

  - job_name: 'kube_state_metrics'
    static_configs:
      - targets:
          - '10.80.32.227:30521'
```

### **2) Ricarica Prometheus**

Dalla VM `monitoring`:
```bash
docker compose restart prometheus
```

Controlla da browser:
- `http://<ip_monitoring>:9090/targets`

![alt text](<img/Prometheus Time Series Collection and Processing Server — Original profile — Mozilla Firefox_002.jpg>)

**Devi vedere:**
- node_exporter -> UP (2 targets)
- kube_state_metrics -> UP (1 target)
- localhost -> UP (1 target)

## Configurare la Dashboard in Grafana
Dal browser:
- http://<ip_monitoring>:3000

Login iniziale con user/passwd: `admin/admin`

### **1) Aggiungere come `data source` Prometheus:**
- `http://prometheus:9090`

### **2) Importare le dashboard:**

* Node Exporter: 1860
* Kubernetes Nodes: 15759
* Kubernetes Deployments: 15758
* Kubernetes Cluster Overview: 15757

![alt text](img/Selection_008.jpg)