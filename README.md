# Kustomize Delivery Stack

Manage one sample web API across development, staging, and production with reusable Kubernetes manifests and Kustomize overlays.

## Purpose

This portfolio project demonstrates how to keep shared Kubernetes configuration in one base and express environment-specific differences as small overlays. It uses plain YAML and native Kustomize features, so every rendered resource can be inspected before deployment.

## Environments

| Environment | Replicas | Intent |
| --- | ---: | --- |
| Development | 1 | Fast feedback and lightweight resource requests |
| Staging | 2 | Production-like deployment for validation |
| Production | 3 | Higher availability and stricter resource settings |

Each environment sets its own namespace, app image tag, replica count, and resource values. The example image is `nginx` so the manifests are self-contained; replace it with an application image when extending the project.

## Repository layout

```text
kustomize-delivery-stack/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    ├── staging/
    └── prod/
```

## Prerequisites

- `kubectl` with Kustomize support, or standalone `kustomize`
- A Kubernetes cluster only if you want to apply the rendered manifests

## Render manifests

```sh
kubectl kustomize overlays/dev
kubectl kustomize overlays/staging
kubectl kustomize overlays/prod
```

## Deploy

Check your active Kubernetes context before applying an overlay:

```sh
kubectl config current-context
kubectl apply -k overlays/dev
```

Replace `dev` with `staging` or `prod` to deploy another environment. To remove the resources, use the matching overlay with `kubectl delete -k overlays/dev`.

## Kustomize concepts shown

- **Base:** shared Deployment and Service resources
- **Overlay:** a layer that references the base and applies environment-specific settings
- **Patch:** adjusts replica count and container resource requests/limits
- **Image transformer:** sets the image tag per environment
- **Namespace transformer:** assigns resources to the environment namespace

## Planned improvements

- Add automated manifest validation in GitHub Actions
- Replace the sample NGINX container with a small API and health checks
- Add security context and probes, then document the tradeoffs

## License

MIT License. See [LICENSE](LICENSE).
