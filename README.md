# microservices-frontend-service

The **frontend** for the microservices demo: a **React + TypeScript** single-page app
built with **Vite** and served by **nginx**. nginx also acts as a small
Backend-for-Frontend (BFF), forwarding the browser's `/api/*` calls to the backend
services over the internal network.

This repository contains **application source code only**. All Kubernetes manifests
live in the GitOps repo
[`microservices-app-config`](https://github.com/microservices-web-test/microservices-app-config)
under `apps/microservices-frontend-service/`, and are deployed by Argo CD.

## How it works

```
browser ──▶ nginx :8080 ──┬─ /                 static React bundle
                          ├─ /api/auth     ──▶ auth-service.microservices.svc.cluster.local:3000
                          ├─ /api/payment  ──▶ payment-service.microservices.svc.cluster.local:5000
                          ├─ /healthz          probe endpoint (returns {"status":"ok"})
                          └─ /stub_status      nginx metrics (localhost only, for the exporter)
```

The browser cannot resolve in-cluster service names, so nginx forwards the calls from
inside the cluster and relays the responses. Routing lives in `nginx.conf`.

## Layout

```
src/                  React app
index.html            Vite entry
vite.config.ts        build config + dev-server proxy for /api/*
nginx.conf            production config (cluster service names)
nginx.local.conf      config used by docker-compose
Dockerfile            multi-stage: node build → nginx-unprivileged runtime (:8080, non-root)
```

## Develop

```bash
npm ci
npm run dev           # Vite dev server; proxies /api/* (see vite.config.ts)
npm run lint
npm run typecheck
npm test
npm run build         # production bundle in dist/
```

## Run the production image locally

```bash
docker network create microservices-net     # once, shared with the other services
docker compose up -d --build
# open http://localhost:8088
```

For the whole stack (auth + payment + databases) see
`microservices-infra/LOCAL-SETUP.md`.

## CI/CD

```
git push → Jenkins CI → test → build → scan → push to Docker Hub
                                              → commit new tag to config repo
                                                         ↓
                                         Argo CD deploys to the cluster
```

**Jenkins (CI only)**, defined in `Jenkinsfile`:

1. Test
2. Build the image
3. Scan with Trivy (skipped if not installed on the agent)
4. Push `nandul2424/microservices-frontend-service:<build>-<sha>` (and `latest`) to Docker Hub
5. Commit the new tag to `apps/microservices-frontend-service/` in the config repo

Jenkins has **no cluster credentials**. Argo CD deploys from the config repo.
GitHub Actions (`.github/workflows`) runs PR checks.

## Deployed shape (in the config repo)

- `Deployment` with an **nginx-prometheus-exporter sidecar** (metrics port `9113`,
  scraped by a `PodMonitor`)
- `NodePort` Service `frontend-service`: port 80 → container 8080, exposed on node
  port **30080**
- No database and no migrations

To change anything about how it runs, open a pull request against the config repo, not
this one.

