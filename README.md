# devops-tp--equipe-

## Docker — Étudiant B (Le Maître des Conteneurs)

### Construction et vérification locale

```powershell
git switch develop
git pull
docker build -t tp-devops:local .
docker run --rm tp-devops:local whoami          # attendu : appuser
docker images tp-devops:local
```

### Application + Prometheus avec Docker Compose

Le port hôte `8000` est utilisé car le port `5000` peut être occupé sur la machine hôte ; le conteneur écoute sur `5000`.

```powershell
docker compose up --build -d
curl.exe http://localhost:8000/health          # {"status":"ok"}
docker compose ps                              # app : healthy
```

Prometheus : `http://localhost:9090`, requête `up` → `1` (`scrape_interval: 5s`, cible `app:5000`).

### Test manuel sur le port 5001 (si 5000 est occupé)

```powershell
docker run --rm -d --name tp-check -p 5001:5000 tp-devops:local
curl.exe http://localhost:5001/health          # {"status":"ok"}
docker stop tp-check
```

### Image publiée sur GHCR (après P5 par l'étudiant A)

Le nom d'image GHCR ne doit pas se terminer par un tiret : `ghcr.io/mohammedsai3/devops-tp--equipe`.

```powershell
docker pull ghcr.io/mohammedsai3/devops-tp--equipe:latest
docker run --rm -p 5001:5000 ghcr.io/mohammedsai3/devops-tp--equipe:latest
curl.exe http://localhost:5001/health          # {"status":"ok"}
```

Sur Mac Apple Silicon, ajouter `--platform linux/amd64` à `docker run` et `docker pull`.

### Arrêt

```powershell
docker compose down
```