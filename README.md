# Prometheus and Grafana Monitoring

## About

This project demonstrates monitoring and observability in Kubernetes using Prometheus and Grafana.

Prometheus was installed using Helm and configured to scrape metrics from the Kubernetes cluster.

Grafana was used to visualize metrics such as CPU usage, Memory usage, Disk usage and Uptime.

---

## Files Included

- prometheus.yml
- README.md

### Assets

- grafana-dashboard.png
- prometheus.png
- CPU-graph.png

---

## Commands Used

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack

kubectl get pods -A

kubectl get services

kubectl port-forward service/monitoring-grafana 3000:80

---

## Output

Grafana dashboard was successfully accessed at:

http://localhost:3000

The dashboard displayed:

- CPU Usage
- Memory Usage
- Disk Usage
- Uptime
- Network Metrics

This confirmed that Prometheus was successfully collecting metrics and Grafana was visualizing them.
