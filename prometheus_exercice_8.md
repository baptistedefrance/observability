# Exercice 8 — PromQL : agrégations et jointures

## Objectif
Je calcule des requêtes PromQL avec `sum by`, `rate()` et `topk()`.

## Prérequis
- `demo-api` est en cours d’exécution
- Prometheus scrape bien `demo-api`
- Un trafic régulier est généré vers `/api/users` et `/api/orders`

## 1. Génération de trafic
Je génère du trafic sur plusieurs endpoints :

```bash
while true; do
  curl -s http://localhost:8000/api/users > /dev/null
  curl -s http://localhost:8000/api/orders > /dev/null
  sleep 1
done
```

## 2. Taux de requêtes total par endpoint
```promql
sum by (endpoint) (
  rate(demo_http_requests_total[1m])
)
```

Cette requête calcule le nombre moyen de requêtes par seconde pour chaque endpoint.

## 3. Ratio d’erreurs par endpoint
```promql
sum by (endpoint) (
  rate(demo_http_requests_total{status=~"5.."}[1m])
)
/
sum by (endpoint) (
  rate(demo_http_requests_total[1m])
)
```

Cette requête calcule la proportion d’erreurs HTTP 5xx par endpoint.

## 4. Taux de requêtes par pod avec topk
```promql
topk(3,
  sum by (pod) (
    rate(demo_http_requests_total[1m])
  )
)
```

Cette requête affiche les 3 pods qui reçoivent le plus de requêtes.

## Résumé
- `rate()` calcule une évolution par seconde
- `sum by (...)` agrège les séries par label
- `topk(3, ...)` garde les 3 plus grandes valeurs
- Pour les erreurs serveur, j’utilise `status=~"5.."`

## Sources
- PromQL Operators — https://prometheus.io/docs/prometheus/latest/querying/operators/
- PromQL Functions — https://prometheus.io/docs/prometheus/latest/querying/functions/
- PromQL Basics — https://prometheus.io/docs/prometheus/latest/querying/basics/
