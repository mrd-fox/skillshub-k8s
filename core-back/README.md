# Skillshub Core Backend

## Overview
Main monolith backend for Skillshub. Includes deployment and service manifests.

## Files
- **deployment.yaml** – Pod definition and environment linking
- **service.yaml** – Internal access for Gateway
- **configmap.yaml** – Non-sensitive variables (URLs, profiles)
- **secret.yaml** – ⚠️ Not versioned in Git (create manually or via kubectl)
- **README.md** – Documentation for maintainers

## Security
Secrets are managed locally and ignored in Git (.gitignore).
Run `kubectl create secret generic backend-secrets ...` to create them manually.