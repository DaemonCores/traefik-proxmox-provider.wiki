# Home — Traefik Proxmox Provider (DaemonCores)

A Traefik provider that automatically configures routing based on Proxmox VE virtual machines and containers — every instance's Notes field carries its `traefik.*` labels, the provider polls the PVE API and merges the routes into Traefik's dynamic configuration.

Maintained by DaemonCores (takeover 2026-11-04, base upstream NX211 v0.8.1, Apache-2.0, history preserved). See [DaemonCores-Takeover](DaemonCores-Takeover).

## Pages

| Page | Content |
|---|---|
| [Installation](Installation) | Plugin + provider wiring |
| [Configuration](Configuration) | Provider options table |
| [PVE-API-Tokens](PVE-API-Tokens) | Role, token, PVE 8.x vs 9.x privileges |
| [VM-Container-Labeling](VM-Container-Labeling) | Labels, routers, services, **middlewares**, TLS, health checks, sticky |
| [Examples](Examples) | Ready-to-copy label sets |
| [How-It-Works](How-It-Works) | Discovery loop, IP resolution |
| [Troubleshooting](Troubleshooting) | Debug logging, API checks, config location |
| [DaemonCores-Takeover](DaemonCores-Takeover) | Why the fork, the deltas, release rule |

## DaemonCores production notes

- Labels are written in the guest `description` field of `/etc/pve/lxc/<id>.conf` (Notes box in the UI), one flat `traefik.key=value` line per entry, first line `traefik.enable=true`; free prose may surround the labels.
- A router referencing a middleware definition that no side understands used to invalidate the whole provider payload — with `parseMiddlewares` the definitions travel in the instance's own labels (below).
- Verify a route from OUTSIDE the cluster (curl the public URL), never from the guest's localhost.