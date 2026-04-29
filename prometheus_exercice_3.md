# Exercice 3 — node_exporter

## Objectif
J’ajoute `node_exporter` pour récupérer les métriques système dans Prometheus.

## Étapes
1. Je lance `node_exporter` :
```bash
docker run -d --name node-exporter -p 9100:9100 prom/node-exporter:latest
```

2. J’ajoute ce job dans `prometheus.yml` :
```yaml
  - job_name: "node"
    static_configs:
      - targets: ["host.docker.internal:9100"]
```

3. Je recharge Prometheus :
```bash
curl -X POST http://localhost:9090/-/reload
```

4. Je vérifie dans :
`Status → Targets`

La cible `node` doit être **UP**.

5. Je teste la métrique dans l’expression browser :
```text
node_cpu_seconds_total
```

