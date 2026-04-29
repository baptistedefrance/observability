# Exercice 5 — Recording rules

## Objectif
Je crée une règle d’enregistrement pour pré-calculer une requête PromQL.

## Étapes
1. Je crée le fichier `rules/api_rules.yml` :
```yaml
groups:
  - name: api.rules
    interval: 30s
    rules:
      - record: job:http_requests:rate5m
        expr: sum by (job) (rate(http_requests_total[5m]))
```

2. J’ajoute les règles dans `prometheus.yml` :
```yaml
rule_files:
  - /etc/prometheus/rules/*.yml
```

3. Je monte le dossier `rules` dans Prometheus :
```bash
docker rm -f prometheus

docker run -d --name prometheus \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v $(pwd)/rules:/etc/prometheus/rules \
  prom/prometheus:latest \
  --config.file=/etc/prometheus/prometheus.yml \
  --web.enable-lifecycle
```

4. Je recharge Prometheus :
```bash
curl -X POST http://localhost:9090/-/reload
```

5. Je vérifie dans :
`Status → Rules`

6. Je teste la nouvelle métrique :
```text
job:http_requests:rate5m
```


