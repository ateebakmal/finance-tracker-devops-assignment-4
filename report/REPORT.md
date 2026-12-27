# Assignment 4 Report

**Student:** Ateeb Akmal (`FA23-BDS-004`)  
**Course:** CSC418 DevOps for Cloud Computing  
**Region:** AWS `ap-southeast-2`  
**Repository:** https://github.com/ateebakmal/finance-tracker-devops-assignment-4

## Architecture and deployment

The finance tracker frontend and FastAPI backend are packaged into one image and deployed to a two-node K3s cluster. PostgreSQL runs in its own Deployment and NodePort Service with a PersistentVolumeClaim. The web service is exposed on NodePort 30080 and has an HPA with CPU requests configured. The master runs Jenkins and the Prometheus, Alertmanager, Blackbox Exporter, and Grafana containers.

| Resource | Value |
| --- | --- |
| AWS region | `ap-southeast-2` |
| Master | `m7i-flex.large`, public IP `15.134.12.52`, Elastic IP associated |
| Worker | `t3.small`, public IP `3.106.204.217` |
| Web application | http://15.134.12.52:30080/ |
| Prometheus | http://15.134.12.52:9090/ |
| Grafana | http://15.134.12.52:3000/ |
| Docker Hub image | `ateebakmal/finance-tracker-a4` |

The master type provides the assignment's required 2 vCPUs and 8 GiB memory. The AWS account rejected `t3.large` with its Free Tier guardrail, so the available `m7i-flex.large` shape was used.

## Deployment status

The cluster has two Ready nodes. PostgreSQL and the web pods are Running; the migration job completed. Prometheus scrapes both Node Exporters and the HTTP and TCP Blackbox probes. The required alerts are loaded as `NodeDown`, `HighCPUUsage`, `DatabaseDown`, and `HighPageResponseTime`. Grafana provisions its Prometheus datasource and six-panel dashboard from the repository. Jenkins is active with the `finance-tracker-assignment-4` pipeline job and repository push webhook; final build 9 succeeded. The two-second delay test was measured and alerted, then `RESPONSE_DELAY` was restored to `0`. The instructor's GitHub account `malik-qasim` has a pending write-access invitation.

## Screenshots and runtime evidence

Runtime checks were observed live. The HPA reached 6 replicas at 266% CPU against its 60% target, with pods on both nodes, then returned to its 2 replica minimum after the load generator was stopped. The delay test returned HTTP 200 in 2.51 seconds; Prometheus recorded 2.00 seconds and `HighPageResponseTime` entered firing. After the delay was reset, the page returned to normal latency and the alert cleared. Jenkins build 9 completed successfully after the final pipeline health check was corrected.

The required screenshots still need to be captured from the browser and added under `report/screenshots/`:

- HPA scaling and pod placement: `report/screenshots/hpa-scale-up.png`
- HPA scale down: `report/screenshots/hpa-scale-down.png`
- Grafana dashboard under load: `report/screenshots/grafana-load.png`
- Jenkins delay build and rollout: `report/screenshots/jenkins-delay-build.png`
- HighPageResponseTime alert email: `report/screenshots/alert-email.png`

## Grafana queries

| Panel | PromQL |
| --- | --- |
| CPU usage (%) | `100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))` |
| Memory usage (%) | `100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)` |
| Disk usage (%) | `100 * (1 - node_filesystem_avail_bytes{mountpoint="/",fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes{mountpoint="/",fstype!~"tmpfs|overlay"})` |
| Network received | `rate(node_network_receive_bytes_total[5m])` |
| Network transmitted | `rate(node_network_transmit_bytes_total[5m])` |
| Database status | `probe_success{job="blackbox-database"}` |
| Page response time | `probe_duration_seconds{job="blackbox-web"}` |

## Secret handling

The Gmail App Password is stored in the ignored `monitoring/smtp_password` file and mounted into Alertmanager. The Docker Hub token and Grafana passwords are held in local ignored files and are not in the repository. The SMTP sender configured in Alertmanager is `ateebakmal009@gmail.com`; the receiver is set to the instructor address `qasimalik@gmail.com` for submission.

## Configuration appendix

The following files are included verbatim from the repository. Secrets remain in the separate ignored password file.



### `Dockerfile.assignment`

```text
# Build the React UI, then bundle it with the FastAPI web application.
FROM node:22-alpine AS frontend-build
WORKDIR /src/frontend
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/ ./
RUN npm run build

FROM python:3.12-slim
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
ARG RESPONSE_DELAY=0
ENV RESPONSE_DELAY=${RESPONSE_DELAY}
COPY backend/requirements.txt ./requirements.txt
RUN pip install --no-cache-dir -r requirements.txt
COPY backend/ ./
COPY --from=frontend-build /src/frontend/dist ./static
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### `k8s/database.yaml`

```text
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: finance-db-data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 8Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: finance-db
spec:
  replicas: 1
  selector:
    matchLabels:
      app: finance-db
  template:
    metadata:
      labels:
        app: finance-db
    spec:
      containers:
        - name: postgres
          image: postgres:17
          ports:
            - name: postgres
              containerPort: 5432
          env:
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: finance-db-secrets
                  key: POSTGRES_USER
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: finance-db-secrets
                  key: POSTGRES_PASSWORD
            - name: POSTGRES_DB
              valueFrom:
                secretKeyRef:
                  name: finance-db-secrets
                  key: POSTGRES_DB
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
          readinessProbe:
            exec:
              command: ["sh", "-c", "pg_isready -U $POSTGRES_USER -d $POSTGRES_DB"]
            initialDelaySeconds: 10
            periodSeconds: 5
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              memory: 1Gi
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: finance-db-data
---
apiVersion: v1
kind: Service
metadata:
  name: finance-db
spec:
  type: NodePort
  selector:
    app: finance-db
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
      nodePort: 30432
```

### `k8s/web.yaml`

```text
apiVersion: apps/v1
kind: Deployment
metadata:
  name: finance-web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: finance-web
  template:
    metadata:
      labels:
        app: finance-web
    spec:
      containers:
        - name: web
          image: ateebakmal/finance-tracker-a4:latest
          imagePullPolicy: Always
          ports:
            - name: http
              containerPort: 8000
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: finance-web-secrets
                  key: DATABASE_URL
            - name: DB_SSL
              value: ""
            - name: FRONTEND_URL
              value: http://localhost:30080
            - name: SESSION_SECRET
              valueFrom:
                secretKeyRef:
                  name: finance-web-secrets
                  key: SESSION_SECRET
            - name: JWT_SECRET
              valueFrom:
                secretKeyRef:
                  name: finance-web-secrets
                  key: JWT_SECRET
            - name: REFRESH_TOKEN_EXPIRE_DAYS
              value: "30"
            - name: ACCESS_TOKEN_EXPIRE_MINUTES
              value: "30"
            - name: AUTH_GOOGLE_ENABLED
              value: "false"
            - name: AUTH_PASSWORD_ENABLED
              value: "true"
          resources:
            requests:
              cpu: 200m
              memory: 256Mi
            limits:
              cpu: "1"
              memory: 768Mi
          readinessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 30
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: finance-web
spec:
  type: NodePort
  selector:
    app: finance-web
  ports:
    - name: http
      port: 80
      targetPort: http
      nodePort: 30080
```

### `k8s/hpa.yaml`

```text
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: finance-web
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: finance-web
  minReplicas: 2
  maxReplicas: 6
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 60
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
```

### `k8s/migration-job.yaml`

```text
apiVersion: batch/v1
kind: Job
metadata:
  name: finance-db-migrate
spec:
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: ateebakmal/finance-tracker-a4:latest
          imagePullPolicy: Always
          command: ["alembic", "upgrade", "head"]
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: finance-web-secrets
                  key: DATABASE_URL
            - name: SESSION_SECRET
              valueFrom:
                secretKeyRef:
                  name: finance-web-secrets
                  key: SESSION_SECRET
            - name: JWT_SECRET
              valueFrom:
                secretKeyRef:
                  name: finance-web-secrets
                  key: JWT_SECRET
            - name: FRONTEND_URL
              value: http://localhost:30080
            - name: REFRESH_TOKEN_EXPIRE_DAYS
              value: "30"
            - name: ACCESS_TOKEN_EXPIRE_MINUTES
              value: "30"
            - name: AUTH_GOOGLE_ENABLED
              value: "false"
            - name: AUTH_PASSWORD_ENABLED
              value: "true"
```

### `k8s/load-generator.yaml`

```text
apiVersion: v1
kind: Pod
metadata:
  name: finance-load-generator
spec:
  restartPolicy: Always
  containers:
    - name: load-generator
      image: busybox:1.36
      command: ["/bin/sh", "-c"]
      args:
        - |
          i=0
          while [ "$i" -lt 8 ]; do
            (while true; do wget -q -O /dev/null --header='Content-Type: application/json' --post-data='{"email":"a4-load@example.com","password":"intentionally-invalid"}' http://finance-web/api/auth/login || true; done) &
            i=$((i + 1))
          done
          wait
```

### `monitoring/docker-compose.yml`

```text
name: finance-monitoring
services:
  prometheus:
    image: prom/prometheus:v3.5.0
    command: ["--config.file=/etc/prometheus/prometheus.yml", "--storage.tsdb.path=/prometheus", "--web.enable-lifecycle"]
    ports: ["9090:9090"]
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./alerts.yml:/etc/prometheus/alerts.yml:ro
      - prometheus-data:/prometheus
    depends_on: [alertmanager, blackbox]
    restart: unless-stopped

  alertmanager:
    image: prom/alertmanager:v0.28.1
    command: ["--config.file=/etc/alertmanager/alertmanager.yml"]
    ports: ["9093:9093"]
    volumes:
      - ./alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro
      - alertmanager-data:/alertmanager
    secrets:
      - smtp_password
    restart: unless-stopped

  blackbox:
    image: prom/blackbox-exporter:v0.27.0
    ports: ["9115:9115"]
    restart: unless-stopped

  grafana:
    image: grafana/grafana:12.1.0
    ports: ["3000:3000"]
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD:?Set GRAFANA_ADMIN_PASSWORD in a private .env file}
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./FA23-BDS-004-Cluster-Monitoring.json:/var/lib/grafana/dashboards/cluster.json:ro
    restart: unless-stopped

volumes:
  prometheus-data:
  alertmanager-data:
  grafana-data:

secrets:
  smtp_password:
    file: ./smtp_password
```

### `monitoring/prometheus.yml`

```text
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - /etc/prometheus/alerts.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: node-exporter
    static_configs:
      - targets: ["MASTER_PRIVATE_IP:9100", "WORKER_PRIVATE_IP:9100"]

  - job_name: blackbox-web
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets: ["http://MASTER_PRIVATE_IP:30080/"]
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox:9115

  - job_name: blackbox-database
    metrics_path: /probe
    params:
      module: [tcp_connect]
    static_configs:
      - targets: ["MASTER_PRIVATE_IP:30432"]
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox:9115
```

### `monitoring/alerts.yml`

```text
groups:
  - name: webapp-alerts
    rules:
      - alert: NodeDown
        expr: up{job="node-exporter"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Node exporter is down on {{ $labels.instance }}"

      - alert: HighCPUUsage
        expr: 100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{job="node-exporter",mode="idle"}[2m]))) > 80
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "CPU usage is above 80% on {{ $labels.instance }}"

      - alert: DatabaseDown
        expr: probe_success{job="blackbox-database"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Finance database TCP probe failed"

      - alert: HighPageResponseTime
        expr: probe_duration_seconds{job="blackbox-web"} > 1
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Finance Tracker home page response time exceeded one second"
```

### `monitoring/alertmanager.yml`

```text
global:
  smtp_smarthost: smtp.gmail.com:587
  smtp_from: ateebakmal009@gmail.com
  smtp_auth_username: ateebakmal009@gmail.com
  smtp_auth_password_file: /run/secrets/smtp_password
  smtp_require_tls: true

route:
  receiver: instructor-email
  group_by: [alertname, instance]
  group_wait: 20s
  group_interval: 1m
  repeat_interval: 4h

receivers:
  - name: instructor-email
    email_configs:
      - to: qasimalik@gmail.com
        send_resolved: true
```

### `Jenkinsfile.a4`

```text
pipeline {
  agent any
  options { disableConcurrentBuilds(); timeout(time: 20, unit: 'MINUTES') }
  triggers { githubPush() }
  environment {
    IMAGE = 'ateebakmal/finance-tracker-a4'
    KUBECONFIG = '/etc/rancher/k3s/k3s.yaml'
  }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Validate delay') {
      steps {
        sh '''
          test -f RESPONSE_DELAY
          DELAY="$(tr -d '[:space:]' < RESPONSE_DELAY)"
          case "$DELAY" in ''|*[!0-9]*) echo 'RESPONSE_DELAY must be whole seconds'; exit 1;; esac
          test "$DELAY" -le 5 || { echo 'RESPONSE_DELAY must be at most 5'; exit 1; }
        '''
      }
    }
    stage('Build and push') {
      steps {
        sh '''
          set -eu
          docker build -f Dockerfile.assignment --build-arg RESPONSE_DELAY="$(tr -d '[:space:]' < RESPONSE_DELAY)" -t "$IMAGE:$BUILD_NUMBER" .
          docker push "$IMAGE:$BUILD_NUMBER"
        '''
      }
    }
    stage('Roll out to K3s') {
      steps {
        sh '''
          set -eu
          kubectl apply -f k8s/database.yaml
          kubectl rollout status deployment/finance-db --timeout=5m
          kubectl delete job finance-db-migrate --ignore-not-found
          kubectl apply -f k8s/migration-job.yaml
          kubectl wait --for=condition=complete job/finance-db-migrate --timeout=5m
          kubectl apply -f k8s/web.yaml
          kubectl apply -f k8s/hpa.yaml
          kubectl set image deployment/finance-web web="$IMAGE:$BUILD_NUMBER"
          kubectl rollout status deployment/finance-web --timeout=5m
          curl --fail --retry 12 --retry-delay 5 http://172.31.35.214:30080/health
        '''
      }
    }
  }
}
```
