# Kubernetes Deployment Learning

This repository contains the Kubernetes manifests that Argo CD will deploy.

Current scope:

- Namespace
- Deployment
- NodePort Service

Ingress is intentionally excluded until an Ingress Controller is installed.

Before deployment, replace `develop-1-REPLACE_WITH_SHA` with the immutable
image tag produced by GitHub Actions.
