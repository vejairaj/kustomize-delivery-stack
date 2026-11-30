# Kustomize Delivery Stack

> A practical example of managing Kubernetes configuration across development, staging, and production with Kustomize.

This repository demonstrates a simple, repeatable way to deploy the same sample web API to multiple environments. Shared Kubernetes resources live in one base; small overlays customize each environment without copying the entire manifest set.

## Why this project?

Kubernetes applications often need different settings in development, staging, and production. Maintaining separate copies of every manifest makes changes harder to review and easier to drift. Kustomize lets us keep the common configuration together and express environment-specific differences as overlays.

This project is designed to make that pattern easy to understand, build, and discuss in an interview.

## What it demonstrates

- A reusable Kustomize base for common Kubernetes resources
- Development, staging, and production overlays
- Environment-specific replicas, image tags, configuration, and resource settings
- Kubernetes Deployments, Services, and ConfigMaps
- Build-time validation of every overlay

## Repository layout

```text
.
├── base/                 # Shared application resources
├── overlays/
│   ├── dev/              # Development customizations
│   ├── staging/          # Staging customizations
│   └── prod/             # Production customizations
└── .github/workflows/    # Automated manifest validation
```

> The repository layout will fill in as the project is built.

## Prerequisites

- `kubectl` with Kustomize support (`kubectl kustomize`)
- A Kubernetes cluster only if you want to apply the rendered manifests

## Build the manifests

Render an overlay locally to inspect the final Kubernetes resources:

```sh
kubectl kustomize overlays/dev
kubectl kustomize overlays/staging
kubectl kustomize overlays/prod
```

Apply an environment to your current Kubernetes context when ready:

```sh
kubectl apply -k overlays/dev
```

Change `dev` to `staging` or `prod` to target another overlay. Always check your current Kubernetes context before applying manifests.

## Design approach

The base contains resources shared by all environments. Each overlay refers to that base and changes only the values that need to differ. This keeps common configuration consistent while making environment-specific choices visible in code review.

The project uses native Kustomize features and plain YAML, so rendered output can be inspected with `kubectl kustomize` before anything is applied to a cluster.

## Project status

This repository is being built as a learning and portfolio project. The initial goal is a small, understandable deployment example with validation in continuous integration. It is not intended to be a production-ready application platform.

## License

License to be selected before the repository is published.
