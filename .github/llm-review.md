# LLM review notes — homelab-webapps

This repo holds the ArgoCD deployment manifests for the homelab's web apps
(canopy, homesite, physics-roadmap, tic-tac-toe). `apps/<name>/manifests/*.yaml`
holds the plain Kubernetes manifests (namespace, deployment, service,
HTTPRoute). The ArgoCD Applications and the `webapps` AppProject are in
homelab-infra, so an Application manifest never belongs here.
ArgoCD syncs `main` to the cluster. Most PRs here are single-line image-tag
bumps opened by the bump-app after an app repo publishes a new image.

`apps/dev-<name>/` folders are different: an ApplicationSet in homelab-infra
deploys each into the namespace `dev-<name>`, which it makes with its quota,
network rules and labels. A Namespace manifest there is a mistake.

When reviewing:
- Bump PRs change one `image:` tag line in a deployment. The tag must be a
  short commit SHA the app repo's CI actually published; cluster policy
  (policy/workloads.rego in homelab-infra) rejects floating tags like
  `:latest` or `:main`.
- No secrets in this repo, ever — they live in OpenBao and are referenced by
  name (ExternalSecret/SecretStore). Flag anything that looks like a literal
  credential.
- Keep manifests declarative and minimal: no init containers, hostPath mounts,
  or privileged settings without a documented reason.
- HTTPRoute wiring is load-bearing: the apex and `*.` hostnames are served by
  different gateway listeners, and the HTTP→HTTPS redirect route is pinned with
  `sectionName`. Don't suggest collapsing them into one route.
- Do not suggest Helm, Kustomize overlays, or build pipelines; the manifests
  are deliberately plain YAML applied by ArgoCD.
