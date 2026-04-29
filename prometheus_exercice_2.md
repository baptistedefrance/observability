# Exercice 2 — prometheus.yml

## Objectif
Je remplace la configuration par défaut par mon propre fichier `prometheus.yml`.

## Étapes
1. Je supprime l’ancien conteneur :
```bash
docker rm -f prometheus
```

2. Je crée un fichier `prometheus.yml` :
```yaml
global:
  scrape_interval: 10s
  external_labels:
    environment: lab

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]
```

3. Je relance Prometheus avec le fichier monté :
```bash
docker run -d --name prometheus \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus:latest \
  --config.file=/etc/prometheus/prometheus.yml \
  --web.enable-lifecycle
```

4. Après modification du fichier, je recharge Prometheus :
```bash
curl -X POST http://localhost:9090/-/reload
```

5. Je vérifie dans :
`Status → Configuration`


