# TP3 DevOps — Déploiement Docker + Jenkins sur Azure

Déploiement d'une **landing page** et d'une **API NodeJS** conteneurisées avec Docker,
publiées sur DockerHub et déployées via un pipeline **Jenkins** sur une VM **Azure** (Ubuntu).

## Structure du dépôt

```
tp3-devops/
├── landing-page/        # Page statique servie par Nginx (port 80)
│   ├── index.html
│   ├── Dockerfile
│   └── Jenkinsfile
└── api-node/            # API Express NodeJS (port 3000)
    ├── server.js
    ├── package.json
    ├── Dockerfile
    └── Jenkinsfile
```

## Pipelines Jenkins

Chaque projet a son `Jenkinsfile` (mode *Pipeline script from SCM*) avec les étapes :
**Checkout → Build image → Login & Push DockerHub → Deploy**.

| Job Jenkins   | Script Path              | Image DockerHub              | Port |
|---------------|--------------------------|------------------------------|------|
| `tp3-landing` | `landing-page/Jenkinsfile` | `<user>/tp3-landing-page`    | 80   |
| `tp3-api`     | `api-node/Jenkinsfile`     | `<user>/tp3-api-node`        | 3000 |

> Credentials Jenkins requis : *Username with password* DockerHub, **ID `dockerhub-creds`**.

## Build / run manuel (sur la VM)

```bash
# Landing page
docker build -t tp3-landing-page landing-page/
docker run -d -p 80:80 tp3-landing-page

# API NodeJS
docker build -t tp3-api-node api-node/
docker run -d -p 3000:3000 tp3-api-node
```

## Infrastructure Azure

- VM Ubuntu Server 24.04 LTS (taille `Standard_B2ts_v2` — `Standard_B1s` indisponible sur l'abonnement Azure for Students)
- Ports ouverts (NSG) : 22 (SSH), 80 (HTTP), 3000 (API), 8080 (Jenkins)
