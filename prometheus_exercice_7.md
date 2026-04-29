# Exercice 7 — PromQL (bases)

## Objectif
Je manipule les types de données PromQL : vecteur instantané, vecteur de plage et scalaire.

## Étapes

1. J’ouvre :
http://localhost:9090

2. Je teste :
```promql
demo_http_requests_total
```
Type : **vecteur instantané** (1 valeur par série à l’instant T)

3. Je teste :
```promql
demo_http_requests_total[1m]
```
Type : **vecteur de plage** (historique sur 1 minute)

4. Je teste :
```promql
rate(demo_http_requests_total[1m])
```
Type : **vecteur instantané**  
Représente le taux de requêtes par seconde  
Chaque série est identifiée par ses labels (job, instance, method, status…)

5. Je teste :
```promql
scalar(sum(demo_http_requests_total))
```
Type : **scalaire** (une seule valeur numérique)

## Résumé
- Vecteur instantané → valeur actuelle par série
- Vecteur de plage → historique (non affichable directement)
- rate() → transforme plage → instantané
- scalar() → transforme en valeur unique

## Sources
- PromQL Basics — https://prometheus.io/docs/prometheus/latest/querying/basics/
- PromQL Functions — https://prometheus.io/docs/prometheus/latest/querying/functions/
