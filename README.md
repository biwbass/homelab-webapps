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
bootstrap/
  root-application.yaml # the app-of-apps Application — applied once by hand
apps/
  <app>/
    application.yaml    # the ArgoCD Application, project: webapps
    manifests/          # namespace, deployment, service, httproute
```

## Bootstrap (once, by hand)

The root Application has no Application to be created by, so it is applied
manually. After that it is all GitOps:

```sh
kubectl apply -f bootstrap/root-application.yaml
```

The `webapps` AppProject it needs already exists: it is managed in
`homelab-infra` (see below), not here.

`root-application` then watches `apps/*/application.yaml` and syncs each app
with `automated` + `prune` + `selfHeal`, exactly like `root-app` in
`homelab-infra`. Adding an app is a new `apps/<name>/` directory with an
`application.yaml` — nothing else to register. Deleting one is `git rm` of the
directory: the finalizer on each Application cascades the cleanup.

## The webapps project

The `webapps` AppProject lives in `homelab-infra`
(`apps/argocd-config/manifests/appproject-webapps.yaml`), synced by its
`argocd-config` Application, because an Application cannot create the project
it belongs to. It scopes the cluster side of the split: the only source is
this repo, and the only destinations are the per-app namespaces on the
in-cluster destination. A workload here cannot write to the `homelab-infra`
namespaces, and the only cluster-scoped resource it may create is a Namespace
(each app carries one, for the gateway-access label).

**A new app needs its namespace added to that project's destinations, in a PR
to `homelab-infra`, before its Application can sync.** Merge that PR first.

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