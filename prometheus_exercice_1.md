# Module 1 — Prometheus  
## Exercice 1 : Installer Prometheus et accéder à l'interface web

### Objectif
Dans cet exercice, je vais :
- Lancer un conteneur Prometheus
- Accéder à son interface web (port 9090)
- Vérifier qu’il se scrape lui-même

---

### Prérequis
Avant de commencer, je vérifie que :
- Docker est installé et fonctionnel
- Le port 9090 est libre sur ma machine

---

### Étapes

#### 1. Récupération de l’image
Je récupère l’image officielle Prometheus :
docker pull prom/prometheus:latest

#### 2. Lancement du conteneur
Je lance le conteneur avec exposition du port 9090 :
docker run -d --name prometheus -p 9090:9090 prom/prometheus:latest

#### 3. Accès à l’interface web
J’ouvre mon navigateur et je vais à l’adresse suivante :
http://localhost:9090

#### 4. Vérification du scraping
Je me rends dans :
Status → Targets

Je vérifie que :
- La cible "prometheus" est présente
- Son état est **UP**

#### 5. Vérification des logs
Je consulte les logs du conteneur :
docker logs prometheus

Je repère la ligne indiquant le répertoire de stockage des données
Je n'ai pas pu trouvé cette ligne

---

### Résultat attendu
À la fin :
- L’interface Prometheus est accessible
- La target "prometheus" est en état UP
- Les logs confirment un démarrage correct

---


