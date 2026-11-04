# Configuration

The provider reads one flat configuration block from Traefik's **static** file. Six options, no secrets beyond the token itself, no volume mounts — everything else is declared on the guests themselves.

## Options

| Option | Type | Default | Role |
|--------|------|---------|------|
| `pollInterval` | duration string | `"30s"` | Cadence of the PVE API poll. Shorter = faster route convergence after a label change; longer = calmer API. Route changes are merged per-poll, there is no push channel. |
| `apiEndpoint` | string | — | Base URL of your Proxmox VE API, typically `https://<node>:8006` or the cluster VIP. |
| `apiTokenId` | string | — | Token identity in PVE form `user@realm!tokenid` (e.g. `root@pam!traefik_prod`). |
| `apiToken` | string | — | The token secret (shown once at creation; [PVE-API-Tokens](PVE-API-Tokens)). |
| `apiLogging` | string | `"info"` | `debug` logs every API call and every parsed label set — start there when a route refuses to appear. |
| `apiValidateSSL` | string | `"true"` | Certificate validation against the PVE API. Keep `true` with a real CA; set `false` only for lab clusters with self-signed certs. |

## Where routing really lives

The static block above only tells the provider **how to talk to PVE**. What to serve is declared per instance, in the Notes field, as `traefik.*` labels — see [VM-Container-Labeling](VM-Container-Labeling). That split is the point of the design: Traefik keeps a single static config forever, while guests publish and change their own routes.

## Middlewares (DaemonCores line)

On top of upstream behavior, `parseMiddlewares` interprets complete middleware
definitions carried by the instance itself, e.g.:

```
traefik.http.middlewares.myapp-ratelimit.ratelimit.average=100
traefik.http.routers.myapp.middlewares=myapp-ratelimit@pve
```

A guest can therefore ship both its router and the middleware set it needs without
central files. Routers may still reference `…@file` middlewares declared centrally —
the two mechanisms compose. See [DaemonCores-Takeover](DaemonCores-Takeover) for
why this exists.

## Operational advice

- Poll interval vs. cluster size: each cycle walks all nodes and guests; at hundreds of running guests keep 30s or above rather than hammering the API every few seconds.
- One provider instance per Traefik deployment is enough — it already walks every node of the cluster. Do not run one per node.
- `apiValidateSSL: false` on production is tempting with self-signed PVE certs; the saner path is putting the PVE CA in Traefik's trust store and keeping validation on.