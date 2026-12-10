<!--
  README for the Kubernetes CI/CD learning project. It describes only what this repository contains;
  the Security section records the 2026-12 fixes.
-->
# Pipeline: Kubernetes CI/CD, monitoring and autoscaling on Minikube

A hands-on DevOps project that takes a React single-page app (a drag-and-drop pipeline builder made with
React Flow) and runs it on a local Kubernetes cluster with the pieces a real deployment needs:

- a multi-stage Docker image (Node build → nginx),
- a GitHub Actions pipeline: build, then (opt-in) push the image to Docker Hub and deploy to Minikube,
- a Deployment with probes, resource limits and zero-downtime rolling updates,
- a HorizontalPodAutoscaler (CPU 50% / memory 70%, 2–10 pods) and a load-test script to watch it scale,
- Prometheus and Grafana (kube-prometheus-stack), an nginx exporter sidecar, a dashboard and alert rules.

> **Status:** learning project for a single-node Minikube cluster, not a production setup.
> See [Known limitations](#known-limitations).

## The problem

Getting an app running in a container is only the first step. This project practises the rest: automated
builds, image publishing, declarative deployment, health checking, autoscaling under load, and enough
monitoring to see what the cluster is doing.

## Architecture

```mermaid
flowchart LR
  Dev[git push main] --> GA[GitHub Actions<br/>build]
  GA -->|opt-in| Hub[(Docker Hub<br/>sha-tagged image)]
  GA -->|opt-in| Runner[Self-hosted runner<br/>on the Minikube host]
  Runner -->|kubectl apply| K8s
  subgraph K8s[Minikube]
    Svc[NodePort :30080] --> Pod1[Pod: nginx + exporter]
    Svc --> Pod2[Pod: nginx + exporter]
    HPA[HPA 2-10 pods] -.-> Pod1
    Prom[Prometheus] -->|ServiceMonitor :9113| Pod1
    Graf[Grafana :30300] --> Prom
  end
```

## Stack

| Concern | Technology |
| --- | --- |
| App | React 18 (Create React App), React Flow 11, Zustand |
| Image | Node 22 Alpine (build stage), nginx 1.30 Alpine (runtime) |
| Orchestration | Kubernetes on Minikube: Deployment, Service, HPA (autoscaling/v2) |
| CI/CD | GitHub Actions, Docker Hub, self-hosted runner for the deploy step |
| Monitoring | kube-prometheus-stack (Helm): Prometheus, Grafana, Alertmanager; nginx-prometheus-exporter |

## Directory structure

```text
app/Dockerfile                 Multi-stage build (context: repository root)
nginx.conf                     SPA routing, /health, /nginx_status (cluster-internal), static caching, gzip
frontend/                      The React Flow pipeline builder
k8s/base/                      Namespace, Deployment (+ exporter sidecar), Services, ServiceMonitor
k8s/hpa/hpa.yaml               Autoscaling rules
k8s/monitoring/                Helm values, Grafana dashboard ConfigMap, PrometheusRule alerts
scripts/                       setup.sh (bootstrap), load-test.sh, teardown.sh
.github/workflows/ci-cd.yaml   Build → push → deploy
```

## Prerequisites

Minikube 1.32+, kubectl 1.28+, Helm 3.13+, Docker 24+, about 4 CPUs and 6 GB RAM free for Minikube,
and `openssl` (used by setup.sh to generate the Grafana password).

## Run it locally

```bash
git clone https://github.com/swethshaw/pipeline.git
cd pipeline
chmod +x scripts/*.sh
./scripts/setup.sh
```

`setup.sh` starts Minikube with metrics-server, builds the image inside Minikube's Docker daemon (no
registry needed), installs kube-prometheus-stack, applies the manifests, waits for the rollout, then prints:

| Service | Address |
| --- | --- |
| App | `http://$(minikube ip):30080` |
| Grafana | `http://$(minikube ip):30300`, user `admin`; password from `kubectl get secret prometheus-grafana -n monitoring -o jsonpath='{.data.admin-password}' \| base64 -d` |
| Prometheus | `kubectl port-forward svc/prometheus-kube-prometheus-prometheus 9090:9090 -n monitoring` |

Set `GRAFANA_ADMIN_PASSWORD` before running setup.sh to choose the password; otherwise a random one is generated.

Run the frontend on its own with `cd frontend && npm ci --legacy-peer-deps && npm start`. Its "Execute
Pipeline" button posts the graph to a parsing API at `http://127.0.0.1:8000/pipelines/parse`, which is
**not part of this repository**; without it the app shows a "could not reach the backend" message.

## Autoscaling demo

```bash
kubectl get hpa -n pipeline-app -w       # terminal 1
kubectl get pods -n pipeline-app -w      # terminal 2
./scripts/load-test.sh 120 50            # terminal 3: 120 s, 50 concurrent workers (uses hey, ab or curl)
```

The HPA adds up to 2 pods or 100% per minute when average CPU passes 50% or memory passes 70%, and
removes one pod every 2 minutes after 5 quiet minutes (minimum 2).

## Monitoring

- **Dashboard** "Pipeline Frontend - Overview": pod count, CPU, memory, HPA desired vs current replicas,
  nginx active connections and requests per second, pod restarts, CPU utilisation gauge.
- **Alerts** (PrometheusRule): all pods down (1 min), fewer than 2 replicas (2 min), CPU above 80% of
  requests (5 min), memory above 85% of requests (5 min), crash looping, HPA at its maximum (5 min).

## CI/CD

| Job | Runs on | When | What |
| --- | --- | --- | --- |
| build-test | GitHub-hosted | push to `main` or `develop`, pull request to `main` | `npm ci`, test runner (no tests yet), production build |
| docker | GitHub-hosted | push to `main`, if `DEPLOY_ENABLED` is `true` | build and push `DOCKERHUB_USERNAME/pipeline-frontend:sha-<commit>` and `latest` |
| deploy | self-hosted (Minikube host) | push to `main`, if `DEPLOY_ENABLED` is `true` | set the image tag, `kubectl apply`, wait for the rollout |

Publishing and deploying are **off by default**, because both need the setup below. To turn them on, set the
repository variable `DEPLOY_ENABLED` to `true` (Settings → Secrets and variables → Actions → Variables).

Setup: add the `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` repository secrets (a Docker Hub access token with
push scope, not your password) and register a self-hosted runner on the machine running Minikube
(Settings → Actions → Runners).

## Testing and validation

- The frontend has no test files yet; CI runs `npm test -- --passWithNoTests`, so this step only proves the
  test runner starts.
- Checked by hand, not in CI: manifests with kubeconform (Kubernetes 1.30 schemas; the two Prometheus
  Operator CRDs are skipped), workflows with actionlint, and the image by building it and requesting `/health`.

## Security

Fixed in 2026-12:

- The Grafana admin password was a fixed value in the repository. It is now generated or read from
  `GRAFANA_ADMIN_PASSWORD` and stored only in the cluster Secret. Set a new one on any cluster built before this.
- Workflow actions are pinned to full commit SHAs, the token is read-only, and the self-hosted deploy job
  is off by default and limited to pushes to `main`.
- The exporter's metrics are on a ClusterIP Service only; `/nginx_status` is limited to localhost and the pod network.
- Containers can't escalate privileges, use the runtime's default seccomp profile and don't mount a
  service-account token; the exporter has a read-only root filesystem.
- `.dockerignore` held shell commands instead of patterns, so `node_modules` went into the build context. Fixed.

## Known limitations

- The nginx container runs as root (stock `nginx:alpine` binding port 80). Switching to
  `nginxinc/nginx-unprivileged` on port 8080 would allow `runAsNonRoot`.
- The deploy step relies on a self-hosted runner, which GitHub advises against on public repositories: a pull
  request from a fork can edit the workflow, so the `main`-only condition isn't full protection. Use a private
  repository for it, or require approval before any outside contributor's workflow runs.
- The frontend is built with Create React App (`react-scripts` 5, no longer maintained). `npm audit`
  reports 83 advisories (none critical) in its toolchain. They affect the build machine, not the served
  image, which contains only static files and nginx. The fix is migrating the build to Vite.
- `latest` is also pushed; the deploy job uses the commit's `sha-` tag.
- Single-node Minikube: the topology spread constraint and HPA show the mechanics, not real high availability.
- Before 2026-12 the ServiceMonitor scraped nginx's plain-text status page, so the nginx dashboard panels
  had no data. It now scrapes the exporter; this has not been re-run on a cluster since the change.

## License

No license file: all rights reserved by the author. Open an issue to ask about reuse.
