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

## Requires

- **Envoy Gateway 1.9.0 and cert-manager v1.21.1**, installed with Helm, cert-manager with
  `config.enableGatewayAPI=true`. Commands are in the [root README](../README.md#2-cluster-add-ons).
  This directory only holds the resources those controllers consume, so Flux cannot bring them up
  by itself.
- **DNS for every listener hostname.** cert-manager's HTTP-01 challenge fails until the name
  resolves to the cluster.

## How a request gets in

    client ─> :443 listener for its hostname      (TLS terminated here, cert from cert-manager)
           ─> HTTPRoute in envoy                    (path match, optional rewrite / basic auth)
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
| `kube-prometheus-stack.yaml` | Prometheus (30d / 10GB), Alertmanager, operator, kube-state-metrics, node-exporter, default dashboards and rules; PodMonitors for Flux, Envoy and bandung-coffeeshop-fe; k3s duplicate metrics dropped | `node_type=spot`; node-exporter on every node |
| `loki.yaml` | Loki, monolithic, filesystem storage, 30d retention | `node_type=spot` |
| `tempo.yaml` | Tempo 3, monolithic, local storage, 14d retention | `node_type=spot` |
| `alloy.yaml` | Alloy DaemonSet: pod logs → Loki, OTLP (4317/4318) → Tempo | every node |
| `grafana.yaml` | Grafana with provisioned, cross-linked datasources | `node_type=spot` |

- **Placement:** everything that keeps state, plus the Prometheus operator and
  kube-state-metrics, is pinned to `node_type=spot`, so monitoring never takes disk on the
  high-availability node or competes with prod there. node-exporter and Alloy run on every node.
- **Disk:** `local-path` does not enforce PVC sizes. The caps are Prometheus `retentionSize`
  and the Loki/Tempo retention periods; budget ~40 GB on the spot node.
- **Memory:** limits on the spot node add up to ~2.3 GiB (actual use is lower).
- **Before enabling:** the `monitoring` namespace and the `grafana-admin` secret, and nothing
  already listening on host port 9100 on any node (node-exporter uses the host network):

      kubectl create namespace monitoring
      kubectl create secret generic grafana-admin -n monitoring \
        --from-literal=admin-user=admin --from-literal=admin-password='<password>'

  Then set `suspend: false` in `clusters/dta32-kube/monitoring.yaml` and commit.
- **Sending traces:** point an app's OTLP exporter at
  `http://alloy.monitoring.svc.cluster.local:4318` (HTTP) or `:4317` (gRPC).
- **Access** (until it gets a hostname): `kubectl -n monitoring port-forward svc/grafana 3000:80`.
- **Verify:** `flux get helmreleases -n monitoring` (all Ready) and, in Grafana, Explore →
  Prometheus `up`, Loki `{namespace="prod"}`.
