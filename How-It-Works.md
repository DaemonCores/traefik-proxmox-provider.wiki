# How it works

One loop, a short list of API calls, and a deterministic merge into Traefik's dynamic
configuration. No agent runs inside the guests; nothing is mounted; the guest only owns
its Notes field.

## The discovery cycle

Every `pollInterval`, the provider:

1. **Lists the cluster** — one API walk over all nodes and their running guests
   (`/nodes`, then each node's qemu and lxc lists). Stopped guests are skipped; there is
   nothing to route against.
2. **Reads each guest's metadata** — the notes/description field, where the
   [labels](VM-Container-Labeling) live. Lines not starting with `traefik.` are ignored.
3. **Builds routers and services** — a guest whose labels say `traefik.enable=true`
   contributes its routers; the service endpoints are filled with the guest's resolved
   address.
4. **Resolves the address** — for a VM, through the **QEMU guest agent** (that is why the
   PVE 9.x privilege `VM.GuestAgent.Audit` is required:
   [PVE-API-Tokens](PVE-API-Tokens)); for an LXC, from its interface data. When an IP
   cannot be resolved, the guest's hostname is used as a fallback server URL — which only
   works if your DNS can actually answer that name from Traefik's position.
5. **Merges into the dynamic configuration** — routers, services, middlewares
   (upstream syntax plus the DaemonCores `parseMiddlewares` additions) and TLS entries
   are written as a plugin-provided provider payload that Traefik applies like any other
   dynamic source.

Steps 1–5 repeat forever: edit a label in PVE, wait for the poll, the route converges.

## Consequences worth knowing

- **The Notes field is the single source of truth.** Two guests announcing the same
  Host rule both emit the route — Traefik's own conflict/precedence rules apply, and the
  catch-all priority guidance from the docs matters more when several providers merge
  payloads.
- **There is no push channel**: convergence latency is bounded below by `pollInterval`,
  not by the edit. For maintenance windows, change labels before taking traffic.
- **A stopped guest disappears from routing**, by construction — nothing holds the route
  for a guest that could not resolve.
- **IP resolution is the fragile step**: a VM without a guest agent (or with the stale
  hostname noted in the fallback above) produces routes that resolve to nothing at the
  edge. Test the resolved addresses when a route 502s without an obvious cause.