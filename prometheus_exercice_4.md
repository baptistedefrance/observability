# Exercice 4 — Découverte de service

## Objectif
Je remplace les `static_configs` par une découverte de service avec `file_sd_configs`.

## Étapes
1. Je crée un fichier `targets.json` avec mes endpoints :
```json
[
  {
    "targets": ["localhost:9090", "host.docker.internal:9100"],
    "labels": {
      "environment": "lab"
    }
  }
]
```

2. Je modifie `prometheus.yml` :
```yaml
global:
  scrape_interval: 10s
  external_labels:
    environment: lab

scrape_configs:
  - job_name: "file-discovery"
    file_sd_configs:
      - files:
          - /etc/prometheus/sd/*.json
        refresh_interval: 5s
```

3. Je relance Prometheus avec le fichier de découverte monté :
```bash
docker rm -f prometheus

docker run -d --name prometheus \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v $(pwd)/targets.json:/etc/prometheus/sd/targets.json \
  prom/prometheus:latest \
  --config.file=/etc/prometheus/prometheus.yml \
  --web.enable-lifecycle
```

4. Je vérifie dans :
`Status → Targets`

5. Je modifie `targets.json` et Prometheus le prend en compte automatiquement.


