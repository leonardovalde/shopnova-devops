# Monitoreo

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm upgrade --install monitoreo prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace -f monitoring/values.yaml

# Dashboard de la API (el sidecar de Grafana carga los ConfigMap con la etiqueta grafana_dashboard=1)
kubectl -n monitoring create configmap grafana-dashboard-shopnova \
  --from-file=monitoring/dashboard-shopnova.json --dry-run=client -o yaml \
  | kubectl label --local -f - grafana_dashboard=1 -o yaml | kubectl apply -f -

kubectl -n monitoring port-forward svc/monitoreo-grafana 3001:80   # http://localhost:3001
```
