# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A two-service Todo app used as a learning sandbox for deploying to Kubernetes (minikube). The app itself is intentionally minimal — the real subject matter is the Docker + k8s packaging. Backend stores todos **in memory only** (no database); restarting a pod clears all data. Code comments and READMEs are written in Traditional Chinese.

## Architecture

- `backend/` — Bun + Elysia REST API. Single file `src/index.ts` holds all routes and the in-memory `todos` array. Routes: `GET /`, `GET /health` (used by k8s probes), `GET/POST /api/todos`, `DELETE /api/todos/:id`. CORS is enabled globally. Port via `PORT` env (default 3000), binds `0.0.0.0`.
- `frontend/` — Vue 3 + Vite + TypeScript SPA using shadcn-vue components (Tailwind v3, `slate` base). `src/App.vue` is the whole UI; `src/lib/api.ts` wraps all backend calls. `@/` aliases `src/`.
- The two services are **decoupled at deploy time**: the frontend talks to the backend only through `VITE_API_BASE_URL`.

## Critical gotcha: the API URL is baked in at build time

`VITE_API_BASE_URL` (default `http://localhost:3000`) is injected by Vite **during `bun run build`**, not at container runtime. Changing the backend address for a k8s deployment requires **rebuilding the frontend image** — setting an env var on the running pod does nothing.

## Commands

Both services use **bun** (not npm/node). Run from each service's directory.

Backend (`backend/`):
```bash
bun install
bun run dev          # --watch auto-reload
bun run start        # plain run
```

Frontend (`frontend/`):
```bash
bun install
bun run dev          # Vite dev server on :5173
bun run build        # vue-tsc typecheck + vite build -> dist/
bun run preview
```

There is no test suite and no linter configured. `bun run build` (which runs `vue-tsc -b`) is the type-check gate for the frontend.

## Docker & Kubernetes

Images are built locally and pulled with `imagePullPolicy: IfNotPresent` — intended for minikube's in-cluster Docker (`eval $(minikube docker-env)` before building), not a registry.

```bash
# from backend/ and frontend/ respectively
docker build -t k8s-demo-backend:latest .
docker build -t k8s-demo-frontend:latest .

kubectl apply -f backend/k8s/      # Deployment (2 replicas) + ClusterIP service :3000
kubectl apply -f frontend/k8s/     # Deployment (2 replicas) + NodePort service :30080
```

- Backend service is **ClusterIP** (cluster-internal only); frontend is **NodePort 30080** for browser access.
- Backend Dockerfile runs `bun` directly; frontend is multi-stage (bun build → nginx:alpine serving `dist/`, with SPA fallback in `nginx.conf`).
- Probe paths: backend `/health`, frontend `/`.
