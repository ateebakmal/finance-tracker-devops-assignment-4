# Cluster monitoring setup

## Node Exporter on both K3s hosts

Run this on the master and worker (replace `NODE_EXPORTER_VERSION` if the pinned tag is updated):

```sh
docker run -d --name node-exporter --restart unless-stopped \
  --net=host --pid=host \
  -v /:/host:ro,rslave \
  quay.io/prometheus/node-exporter:v1.9.1 \
  --path.rootfs=/host
```

The host network exposes port 9100. Restrict inbound access to the two-node security group.

## Prometheus, Alertmanager, Blackbox, and Grafana on the master

1. Copy this folder to the master and put the Gmail App Password in `smtp_password` (one line). Do not commit that file. The Alertmanager container runs as UID 65534; make the file readable only by that UID with `sudo chown 65534:65534 smtp_password && sudo chmod 600 smtp_password`.
2. Copy `.env.example` to `.env` and set a unique Grafana admin password.
3. Replace `MASTER_PRIVATE_IP` and `WORKER_PRIVATE_IP` in `prometheus.yml`.
4. Start the stack with `docker compose --env-file .env up -d`.
5. Grafana loads the Prometheus data source and `FA23-BDS-004 Cluster Monitoring` dashboard from the provisioning files under `grafana/provisioning/` at startup. Confirm the dashboard appears under **Dashboards**.

Prometheus is available on port 9090, Grafana on 3000, Alertmanager on 9093. Keep all three ports open in the master security group for evaluation; 9093 is useful for setup checks.

## Grafana panel PromQL

| Panel | Query |
| --- | --- |
| CPU usage (%) | `100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))` |
| Memory usage (%) | `100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)` |
| Disk usage (%) | `100 * (1 - node_filesystem_avail_bytes{mountpoint="/",fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes{mountpoint="/",fstype!~"tmpfs|overlay"})` |
| Network traffic | `rate(node_network_receive_bytes_total[5m])` and `rate(node_network_transmit_bytes_total[5m])` |
| Database status | `probe_success{job="blackbox-database"}` |
| Page response time | `probe_duration_seconds{job="blackbox-web"}` |

For the HPA evidence, run `kubectl apply -f k8s/load-generator.yaml`, capture `kubectl get hpa` and `kubectl get pods -o wide` after replicas rise, then stop the generator with `kubectl delete pod finance-load-generator` and capture the scale-down.

## Jenkins pipeline

Create a Pipeline job that uses this repository's `main` branch and set **Script Path** to `Jenkinsfile.a4`. Configure the GitHub webhook to POST to `http://<MASTER_PUBLIC_IP>:8080/github-webhook/`. The Jenkins host needs Docker access, an authenticated Docker Hub CLI session for the `jenkins` user, and `/etc/rancher/k3s/k3s.yaml` readable by the Jenkins service account. A push validates `RESPONSE_DELAY` (0 to 5 seconds), builds and pushes a numbered image, runs the database migration job, and rolls out the web deployment. Keep `RESPONSE_DELAY` at `0` for submission.

## Alert email

`alertmanager.yml` sends firing and resolved alerts through Gmail SMTP using the password file mounted by Compose. Keep the App Password in the ignored `smtp_password` file only. During testing, set the receiver to your own address; before submission set it to `qasimalik@gmail.com`.
