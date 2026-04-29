# Exercice 6 — Alerting avec Alertmanager

## Objectif
Je crée une alerte qui se déclenche si le taux d’erreur de `demo-api` dépasse 5 % pendant 2 minutes.

## Étapes
1. Je lance Alertmanager :
```bash
docker run -d --name alertmanager -p 9093:9093 prom/alertmanager:latest
```

2. Je crée `alerts/api_alerts.yml` :
```yaml
groups:
  - name: api.alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          /
          sum(rate(http_requests_total[5m]))
          > 0.05
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Taux d'erreur élevé sur demo-api"
```

3. J’ajoute les règles dans `prometheus.yml` :
```yaml
rule_files:
  - /etc/prometheus/rules/*.yml
  - /etc/prometheus/alerts/*.yml
```

4. J’ajoute Alertmanager dans `prometheus.yml` :
```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093
```

5. Je relance Prometheus et Alertmanager sur le même réseau Docker :
```bash
docker network create monitoring

docker rm -f prometheus alertmanager

docker run -d --name alertmanager \
  --network monitoring \
  -p 9093:9093 \
  -v $(pwd)/alertmanager.yml:/etc/alertmanager/alertmanager.yml \
  prom/alertmanager:latest

docker run -d --name prometheus \
  --network monitoring \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v $(pwd)/rules:/etc/prometheus/rules \
  -v $(pwd)/alerts:/etc/prometheus/alerts \
  prom/prometheus:latest \
  --config.file=/etc/prometheus/prometheus.yml \
  --web.enable-lifecycle
```

6. Je recharge Prometheus :
```bash
curl -X POST http://localhost:9090/-/reload
```

7. J’injecte des erreurs dans `demo-api`, puis je vérifie :
- Prometheus : `Status → Rules`
- Alertmanager : `http://localhost:9093`


## Sources
- Prometheus Alerting — https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/
- Prometheus Configuration — https://prometheus.io/docs/prometheus/latest/configuration/configuration/
- Alertmanager Documentation — https://prometheus.io/docs/alerting/latest/alertmanager/
- Docker Hub Alertmanager — https://hub.docker.com/r/prom/alertmanager

