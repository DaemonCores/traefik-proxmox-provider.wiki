# DaemonCores takeover

## The decision (2026-11-04)

This repository is a **maintained fork** of
[NX211/traefik-proxmox-provider](https://github.com/NX211/traefik-proxmox-provider), owned
by DaemonCores inside the DaemonCores GitHub organisation. The upstream project is alive
and credited — the entire codebase below v0.8.1 is theirs — but the one capability
DaemonCores production depends on (middleware definitions parsed from instance labels) sat
in an upstream pull request parked since February 2026 (PR #41). Production routes depend
on that capability; relying on a review calendar we do not control was not tenable.

The choice was made between contributing upstream and maintaining a fork; the fork won
because a feature of this size upstream has no guaranteed landing date, while the merge
here is immediate and the divergence is one feature-line. The two paths are not mutually
exclusive: broadly useful patches from this line may still be proposed upstream.

## Provenance and license

- Base: upstream `main` at v0.8.1, full git history preserved byte-for-byte — every
  upstream commit and authorship is intact, deliberately.
- License: **Apache-2.0**, inherited unchanged; DaemonCores contributions are published
  under the same license. (The upstream README references MIT; the authoritative LICENSE
  file in the tree is Apache-2.0 and governs.)
- The GitHub fork was converted to a standalone repository (detached from the fork
  network); the pre-takeover fork remains archived in the organisation as
  `traefik-proxmox-provider-nx211-archive` for reference.

## What DaemonCores maintains on top

- **`parseMiddlewares`** — complete middleware definitions written as
  `traefik.http.middlewares.*` labels in a guest's Notes field are parsed and merged into
  the dynamic configuration. Upstream only interprets routers, services and TLS entries;
  a router referencing a middleware unknown to both sides used to invalidate the entire
  provider payload. With the definitions travelling with the guest, the payload stays
  self-consistent.
- **Case-insensitive label handling** and TLS domains array syntax.
- **Yaegi test target fix** (hidden files + tmp directory) — the plugin runs under
  Traefik's Yaegi interpreter in production; the test target now reflects that reality.
- Developer container, troubleshooting documentation (this wiki).

## Release rule

DaemonCores releases this line strictly for: fixes and features needed by DaemonCores
production, security fixes, and merges of upstream improvements. Breaking changes are
avoided; when one is unavoidable it is documented on the wiki front page and gated behind
a major version. The install pointer for the maintained line:

```yaml
experimental:
  plugins:
    traefik-proxmox-provider:
      moduleName: github.com/DaemonCores/traefik-proxmox-provider
```

Issues and pull requests go to this repository. Thanks to the upstream contributors whose
work this builds on — the takeover exists to move faster, not to take credit.