# infrastructure

What every environment sits on: the application namespaces, the Gateway and TLS, and the
woodpecker route. Reconciled by the `infrastructure` Kustomization, which everything else
`dependsOn`, so these exist before any app tries to use them.

| Path | What |
|---|---|
| `namespaces.yaml` | the `prod` and `dev` namespaces |
| `envoy-gateway/namespace.yaml` | `envoy` — the Gateway, every HTTPRoute, and the TLS secrets |
| `envoy-gateway/gatewayclass.yaml` | GatewayClass for the Envoy Gateway controller |
| `envoy-gateway/gateway.yaml` | `main-gateway`: `:80` plus one `:443` listener per hostname |
| `envoy-gateway/cluster-issuer.yaml` | `letsencrypt-prod`, solving HTTP-01 through the Gateway |
| `envoy-gateway/http-redirect.yaml` | HTTP → HTTPS 301 on `:80` |
| `envoy-gateway/reference-grant.yaml` | lets HTTPRoutes in `envoy` reach Services in `prod` and `dev` |
| `woodpecker/namespace.yaml` | `woodpecker`, with Pod Security `privileged` for dind build pods |
| `woodpecker/envoy-httproute.yaml` | `ci.dta32.my.id` and the ReferenceGrant it needs |
| `monitoring/` | the monitoring stack — its own `monitoring` Kustomization, see [Monitoring](#monitoring) |
| `keda/` | KEDA — its own `keda` Kustomization, see [Autoscaling (KEDA)](#autoscaling-keda) |
| `auth/` | Dex and oauth2-proxy — its own `auth` Kustomization, see [Login](#login-dex-and-oauth2-proxy) |

## Requires

- **Envoy Gateway 1.9.0 and cert-manager v1.21.1**, installed with Helm, cert-manager with
  `config.enableGatewayAPI=true`. Commands are in the [root README](../README.md#2-cluster-add-ons).
  This directory only holds the resources those controllers consume, so Flux cannot bring them up
  by itself.
- **DNS for every listener hostname.** cert-manager's HTTP-01 challenge fails until the name
  resolves to the cluster.

## How a request gets in

    client ─> :443 listener for its hostname      (TLS terminated here, cert from cert-manager)
           ─> HTTPRoute in envoy                    (path match, optional rewrite / login check)
           ─> Service in prod or dev                (allowed by that namespace's ReferenceGrant)

`:80` only redirects to HTTPS and answers ACME challenges.

## Adding a hostname

1. A listener in `envoy-gateway/gateway.yaml`: a unique `name`, the `hostname`, and a
   `certificateRefs` Secret name such as `<name>-tls`. cert-manager creates that Secret.
2. The app's `envoy-httproute.yaml`, with `parentRefs[].sectionName` set to the listener name.
3. The DNS record.

## Notes

- `wait: true` on this Kustomization makes `data-*` and `apps-*` wait until the Gateway is
  actually programmed.
- Woodpecker itself is a Helm release outside Flux; only its namespace and route live here.

## Monitoring

`monitoring/` is **not** listed in this directory's `kustomization.yaml`. It is reconciled by its
own Flux Kustomization, `clusters/dta32-kube/monitoring.yaml`, which `dependsOn: infrastructure`,
so a slow chart install never holds up `data-*` and `apps-*`. Everything is a Flux
`HelmRelease`, chart versions pinned.

| File | What | Where |
|---|---|---|
| `kube-prometheus-stack.yaml` | Prometheus (30d / 10GB), Alertmanager, operator, kube-state-metrics, node-exporter, default dashboards and rules; PodMonitors for Flux, Envoy and bandung-coffeeshop-fe; k3s duplicate metrics dropped; Alertmanager → Discord; a root-disk >85% rule | `node_type=spot`; node-exporter on every node |
| `loki.yaml` | Loki, monolithic, filesystem storage, 30d retention | `node_type=spot` |
| `tempo.yaml` | Tempo 3, monolithic, local storage, 14d retention | `node_type=spot` |
| `alloy.yaml` | Alloy DaemonSet: pod logs → Loki, OTLP (4317/4318) → Tempo | every node |
| `grafana.yaml` | Grafana with provisioned, cross-linked datasources and GitHub login | `node_type=spot` |
| `envoy-httproute.yaml` | `grafana.dta32.my.id` (listener `grafana` in `envoy-gateway/gateway.yaml`) and the ReferenceGrant it needs | |

- **Placement:** everything that keeps state, plus the Prometheus operator and
  kube-state-metrics, is pinned to `node_type=spot`, so monitoring never takes disk on the
  high-availability node or competes with prod there. node-exporter and Alloy run on every node.
- **Disk:** `local-path` does not enforce PVC sizes. The caps are Prometheus `retentionSize`
  and the Loki/Tempo retention periods; budget ~40 GB on the spot node.
- **Memory:** limits on the spot node add up to ~2.3 GiB (actual use is lower).
- **Before enabling:** the `monitoring` namespace and its three secrets, and nothing already
  listening on host port 9100 on any node (node-exporter uses the host network):

      kubectl create namespace monitoring
      kubectl create secret generic grafana-admin -n monitoring \
        --from-literal=admin-user=admin --from-literal=admin-password='<password>'
      kubectl create secret generic grafana-github-oauth -n monitoring \
        --from-literal=GF_AUTH_GITHUB_CLIENT_ID='<client id>' \
        --from-literal=GF_AUTH_GITHUB_CLIENT_SECRET='<client secret>'
      kubectl create secret generic alertmanager-receivers -n monitoring \
        --from-literal=discord-webhook-url='https://discord.com/api/webhooks/<id>/<token>'

  The GitHub OAuth app's callback is `https://<grafana host>/login/github`. Only members of the
  GitHub org in `grafana.yaml` (`allowed_organizations`) can sign in: the login named in
  `role_attribute_path` as server admin, everyone else as Viewer. If the org restricts
  third-party OAuth apps, an org owner has to approve this app first.

  Then set `suspend: false` in `clusters/dta32-kube/monitoring.yaml` and commit.
- **Sending traces:** point an app's OTLP exporter at
  `http://alloy.monitoring.svc.cluster.local:4318` (HTTP) or `:4317` (gRPC).
- **Access:** `https://grafana.dta32.my.id` with GitHub; the `grafana-admin` password still
  works as a fallback, and `kubectl -n monitoring port-forward svc/grafana 3000:80` without DNS.
- **Alerts:** the chart's default rules plus `NodeRootDiskUsageHigh` go to the Discord webhook;
  info-level alerts and `InfoInhibitor` are dropped. `KubeCPUOvercommit` and
  `KubeMemoryOvercommit` are disabled (always firing on two nodes). Flux failures keep coming
  from Flux's own Discord alerts (`clusters/dta32-kube/notifications.yaml`). Alerting runs on
  the spot node, so it can't report that node going down: an external uptime probe of
  `https://<grafana host>/api/health` covers that.
- **Verify:** `flux get helmreleases -n monitoring` (all Ready) and, in Grafana, Explore →
  Prometheus `up`, Loki `{namespace="prod"}`.

## Autoscaling (KEDA)

`keda/` is reconciled by its own Flux Kustomization, `clusters/dta32-kube/keda.yaml`
(`dependsOn: infrastructure`). `apps-production` `dependsOn: keda`, because the `ScaledObject`
CRD has to exist before prod is applied. The chart (pinned) installs the CRDs, the operator, the
external-metrics apiserver and the admission webhook, all on `node_type=high-availability`.

Scaled in prod (dev is fixed at its manifest's replicas):

| Deployment | Replicas | CPU (85% of limit) | Memory (85% of limit) | Envoy P90 latency |
|---|---|---|---|---|
| `bandung-coffeeshop-fe` | 2–5 | 850m | 870Mi | 1.5s |
| `bandung-coffeeshop-be` | 2–5 | 425m | 435Mi | 1s |

- **Rules:** any trigger above its target scales out (CPU and memory are averaged across pods).
  Scale-up is immediate; scale-down waits for 5 minutes of lower demand.
- **CPU/memory targets are absolute** (`metricType: AverageValue`). A percentage would be read
  against the request, not the limit. Change the limit, change the target.
- **Latency** is Envoy's `envoy_cluster_upstream_rq_time` for the app's HTTPRoute, so it covers
  traffic through the Gateway only (not FE → BE SSR calls on the internal Service). It only
  counts above 1 req/s; below that the query is empty and reads as 0.
- **Prometheus down** (it lives on the spot node): after 3 failed polls the latency trigger
  falls back to keeping the current replica count, never fewer than 2. CPU and memory keep
  working, as they come from metrics-server.
- **Replicas belong to the ScaledObject.** Its deployments have no `replicas:` field; putting
  one back makes Flux and the autoscaler fight. Inspect with `kubectl get scaledobject,hpa -n prod`.
- **Alert:** the chart's `KubeHpaMaxedOut` posts to Discord when a deployment has been at its
  maximum for 15 minutes.

## Login (Dex and oauth2-proxy)

`auth/` puts a GitHub or Google login in front of hosts that have none of their own. It is
reconciled by its own Flux Kustomization, `clusters/dta32-kube/auth.yaml`
(`dependsOn: infrastructure`), and everything runs in `envoy` on `node_type=high-availability`.

    browser ─> Envoy ─ SecurityPolicy extAuth ─> that host's oauth2-proxy
                 │                                ├ 200: Envoy forwards the request to the app
                 │                                └ 302: Dex (auth.dta32.my.id) ─> GitHub or Google
                 └─ /oauth2/* goes straight to oauth2-proxy (callback, sign-out), never gated

One oauth2-proxy has one allowlist, so there is one per audience:

| Instance | Hosts | Who gets in | Where the list is |
|---|---|---|---|
| `oauth2-proxy-admin` | `mission-control.bdgcafe.com` | listed emails only | `emails` in the `oauth2-proxy-admin` Secret, one per line |
| `oauth2-proxy-shared` | `dev.bdgcafe.com`, `api.splitbill.dta32.my.id/swagger` | members of the `pt-sinan-akbar` GitHub org, or listed Gmails | `OAUTH2_PROXY_ALLOWED_GROUPS` in the `oauth2-proxy-shared` Secret |

- **Emails** are the Google address, or a GitHub account's primary verified email.
- **Groups:** Dex reports a GitHub user's orgs (`<org>`) and teams (`<org>:<team>`), and turns a
  Google address into `_google_:<email>`. Use the lowercase address; the match is exact.
- **Sessions** last 24 hours. Removing an email or a group takes effect once the proxy has the
  new list, but someone who leaves the GitHub org keeps access until their session expires.
- **Sign out:** `https://<host>/oauth2/sign_out`.

### Before enabling

1. DNS for `auth.dta32.my.id`.
2. A GitHub OAuth app and a Google OAuth client (type: web application), both with the callback
   `https://auth.dta32.my.id/callback`. If the GitHub org restricts third-party apps, an owner has
   to approve this one, or its members are refused. Publish the Google app, or list every Gmail
   as a test user.
3. The three Secrets. Client secrets are shared between Dex and each proxy, so create them together:

       ADMIN=$(openssl rand -hex 32) SHARED=$(openssl rand -hex 32)

       kubectl create secret generic dex -n envoy \
         --from-literal=GITHUB_CLIENT_ID='<id>' --from-literal=GITHUB_CLIENT_SECRET='<secret>' \
         --from-literal=GOOGLE_CLIENT_ID='<id>' --from-literal=GOOGLE_CLIENT_SECRET='<secret>' \
         --from-literal=OAUTH2_PROXY_ADMIN_CLIENT_SECRET="$ADMIN" \
         --from-literal=OAUTH2_PROXY_SHARED_CLIENT_SECRET="$SHARED"

       printf '%s\n' '<github primary email>' '<gmail>' > /tmp/emails
       kubectl create secret generic oauth2-proxy-admin -n envoy \
         --from-literal=OAUTH2_PROXY_CLIENT_SECRET="$ADMIN" \
         --from-literal=OAUTH2_PROXY_COOKIE_SECRET="$(openssl rand -hex 16)" \
         --from-file=emails=/tmp/emails
       rm /tmp/emails

       kubectl create secret generic oauth2-proxy-shared -n envoy \
         --from-literal=OAUTH2_PROXY_CLIENT_SECRET="$SHARED" \
         --from-literal=OAUTH2_PROXY_COOKIE_SECRET="$(openssl rand -hex 16)" \
         --from-literal=OAUTH2_PROXY_ALLOWED_GROUPS='pt-sinan-akbar,_google_:<gmail>'

### Changing who gets in

`kubectl edit secret` shows base64; patching with `stringData` takes plain text and replaces the
whole list:

    kubectl patch secret oauth2-proxy-shared -n envoy \
      -p '{"stringData":{"OAUTH2_PROXY_ALLOWED_GROUPS":"pt-sinan-akbar,_google_:<gmail>"}}'
    kubectl rollout restart deploy/oauth2-proxy-shared -n envoy

    kubectl patch secret oauth2-proxy-admin -n envoy -p '{"stringData":{"emails":"<one>\n<two>\n"}}'
    kubectl rollout restart deploy/oauth2-proxy-admin -n envoy

### Gating another host

1. Its callback, `https://<host>/oauth2/callback`, under the right client in `auth/dex-config.yaml`.
2. An `/oauth2` HTTPRoute for the host in `auth/envoy-httproute.yaml`.
3. A `SecurityPolicy` on the app's HTTPRoute, copied from
   `apps/development/bandung-coffeeshop-fe/envoy-oauth.yaml`. Leave `path` unset: oauth2-proxy
   needs the original path to redirect back to it.

### Notes

- **Fails closed.** If a proxy is down, its hosts return an error, not the app. If only Dex is
  down, existing sessions keep working and new logins fail.
- **API calls** (`/api/…`, or `Accept: application/json`) get a 401 instead of a redirect.
- **`/robots.txt` stays public:** oauth2-proxy answers 200 for it without a login.
- **Cloudflare can cache static files of a gated host** and serve them without asking Envoy. Add
  a cache rule that bypasses cache for each proxied gated hostname.
