# Kubernetes Deployment Learning

This repository contains the Kubernetes manifests that Argo CD will deploy.

Current scope:

- Namespace
- Deployment
- NodePort Service
- AWS ALB Ingress

The Ingress uses the AWS Load Balancer Controller and creates an internet-facing
ALB when Argo CD applies it.

Before deployment, replace `develop-1-REPLACE_WITH_SHA` with the immutable
image tag produced by GitHub Actions.
