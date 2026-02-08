# sample-static-go

**One repo: static frontend (NGINX) + Go API.** Minimal pairing: buildpacks for both.

## What's in this repo

| Part       | Stack        | Build     |
|------------|--------------|-----------|
| **frontend** | Static HTML/JS, NGINX | buildpacks |
| **api**      | Go (Gin)     | buildpacks |

## Prerequisites

- **Docker**

## Build

**With [OctoPilot pipeline tools](https://github.com/octopilot/octopilot-pipeline-tools) (`op`)** — recommended for local/Mac (defaults to localhost:5001):

```bash
# Start a local registry once (if not already running)
docker run -d -p 5001:5000 --restart=unless-stopped --name registry registry:2

op build-push
```

Or with Skaffold: `skaffold build`. For CI, use `op build-push --repo <registry>` or `op build`.

## Run

**With op (preconfigured in op-run.yaml; local dev only):**

```bash
op run context list   # list contexts
op run api            # Terminal 1 — API (port 8081)
op run frontend       # Terminal 2 — Frontend (port 8080)
```

For production or multi-container use docker-compose, Kubernetes (e.g. kind), or your deploy path. Or with Docker directly:

```bash
# Terminal 1 — API
docker run -p 8081:8080 sample-static-go-api

# Terminal 2 — Frontend
docker run -p 8080:8080 -e PORT=8080 sample-static-go-frontend
```

Set **API base URL** in the form to `http://localhost:8081` when running both. Open **http://localhost:8080**.

## Deploy

`skaffold build --file-output build.json` or `op push` (set `--default-repo` or use a `.registry` file) → use the image refs with your GitOps tool.
