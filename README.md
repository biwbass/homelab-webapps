# homelab-webapps

GitOps repo for the personal web apps running on the homelab cluster:
**homesite**, **tic-tac-toe**, **canopy** and **physics-roadmap**. Split out of `homelab-infra`,
which stays the home of the cluster's own components (gateway, DNS, secrets,
runners, ...). Everything here is a workload that serves a website; nothing
here changes the cluster itself.

The app code and its images live in the separate app repos
(`biwbass/homesite`, `biwbass/tic-tac-toe`, `biwbass/canopy`,
`biwbass/physics-roadmap`). Their CI builds
a multi-arch image into `registry.jordanthomas.site` on every merge to main
and — once the bump App is configured — opens a PR here rewriting the
`image:` line. This repo holds where the apps run: namespace, Deployment,
Service, and HTTPRoute, following the same pattern as the workloads in
`homelab-infra` (`apps/hailo-detect` is the closest reference).

## Layout

```
apps/
  <app>/
    manifests/          # namespace, deployment, service, httproute
```

## How it deploys

The Argo CD side lives in `homelab-infra`, in `apps/argocd-config/manifests/`,
so that nothing here can change what this repo is allowed to deploy:

- `applicationset-webapps.yaml` makes one Application for each app on its
  list. Each syncs `apps/<app>/manifests` from `main` with `automated` +
  `prune` + `selfHeal`.
- `appproject-webapps.yaml` is the `webapps` project they belong to. It allows
  this repo as the only source, the apps' own namespaces as the only
  destinations, and those Namespace objects as the only cluster-scoped
  resources.
- `webapps-pod-security.yaml` keeps those namespaces on Pod Security
  `restricted`, so pods can't run as root, privileged or with host access.

**To add an app,** first add its name to all three, in one PR to
`homelab-infra`. Until `apps/<name>/manifests/` is merged here, that
Application shows an error, which is harmless.

**To remove an app,** take its name out of the same three files. That deletes
the app and its volumes. Then `git rm` its directory here.

### dev-* apps

A folder named `apps/dev-<name>/` needs none of that: merging it makes the
namespace `dev-<name>`, with its limits, and deploys `manifests/` into it. So
leave the Namespace out. **Removing the folder deletes the app and its data.**

Start from [`apps/dev-hello`](apps/dev-hello/manifests), without its
`network-check.yaml`. What these apps can and can't do is in
`apps/dev-namespaces/README.md` in `homelab-infra`.

## Naming and DNS

Each app gets its own namespace, labeled `gateway-access: "true"` — without
that label the Gateway rejects its HTTPRoute (see the `allowedRoutes` selector
in `homelab-infra/apps/gateway-config`). Hostnames:

| App | Hostname | Notes |
|---|---|---|
| homesite | `www.jordanthomas.site` | LAN via external-dns-internal; public access needs a Cloudflare record, per the app README |
| tic-tac-toe | `tictactoe.jordanthomas.site` | LAN only |
| canopy | `canopy.jordanthomas.site` | LAN only |
| physics-roadmap | `physics.jordanthomas.site` | LAN only; no login, so never label the route public |

TLS is the wildcard already terminating at the gateway listener; there is
nothing to issue per app.

## Images

Never a floating tag: the cluster policy rejects `:latest`, and Argo would
have nothing to roll back to. The initial `REPLACE_ME`-era tags were replaced
by the first CI runs; from then on the bump jobs keep the `image:` line
current. The bump job is skipped until `BUMP_APP_CLIENT_ID` (variable) and
`BUMP_APP_PRIVATE_KEY` (secret) are set on each app repo and the
`bump-app-biwbass` installation includes this repo.

## Secrets

There are none, and there should not be. physics-roadmap is the one app with
state, and it keeps it in a SQLite file on a Longhorn volume
(`physics-roadmap-data`), so no database password exists. If an app ever needs a credential, it goes through OpenBao + an `ExternalSecret` like
the rest of the estate — never committed, not even sealed.