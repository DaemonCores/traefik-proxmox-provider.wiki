# Troubleshooting

Symptoms first, ordered by how often they bite.

## A route does not appear

1. **Check the state gate first** — the guest must be *running*; stopped guests are not
   routed [by design](How-It-Works).
2. **The enable label is missing** — `traefik.enable=true` is mandatory, exact spelling,
   own line. Everything else is optional; this one is not.
3. **Turn on API debug**: `apiLogging: "debug"` in the static config, restart Traefik, and
   watch the log — it shows each guest walked and which labels were parsed per guest.
   A guest whose labels never appear in the log is a **permissions** problem (token sees
   an empty cluster), not a parsing one.
4. **Labels vs prose**: one line per label, flat `traefik.key=value`, no variable
   interpolation. Hand-written comment lines inside the guest config file that no API-
   exposed field carries are read by nobody — write labels into the Notes/description
   field, then verify via the API, not by reading the config file on disk.

## Routes appear but return 502

- **IP resolution failed and the fallback hostname does not resolve** at the edge.
  For VMs, check the QEMU guest agent runs inside the guest and the token carries
  `VM.GuestAgent.Audit` (PVE 9.x: [PVE-API-Tokens](PVE-API-Tokens)). For LXCs, check the
  interface address is present.
- **The guest listens on a different port than announced** — image updates change default
  ports; the port label must match who is actually bound inside.
- **Backend scheme mismatch** — an HTTPS-only backend needs
  `loadbalancer.server.scheme=https`.
- Test the resolved address itself from the Traefik host (curl the guest IP:port) before
  blaming the routing layer: a reachable-but-hung backend looks identical from here.

## 403 from the PVE API

Token privileges. The role needs `VM.Audit` for metadata, `VM.GuestAgent.Audit` (PVE 9.x)
for VM IP discovery, `Sys.Audit` and `Datastore.Audit` for the node walk. Upgrades from
8.x → 9.x must update the role — `VM.Monitor` no longer exists. Re-run the role commands
and re-grant the ACL ([full setup](PVE-API-Tokens)).

## 401 from the PVE API

Token secret mistyped or rotated — PVE displays it once at creation. Regenerate, update
the provider config, restart.

## Config location mistake

The plugin/provider options belong in Traefik's **static** configuration
(`traefik.yaml` / static file). Putting them in a dynamic provider file yields an ignored
or rejected payload. The dynamic side never receives the `providers.plugin` block.

## Still stuck: the 60-second API sanity check

```bash
curl -sk -H "Authorization: PVEAPIToken=<user>!<tokenid>=<secret>" \
  https://proxmox:8006/api2/json/nodes
```

- 200 + node list → token and endpoint fine; the problem is label-side (re-read step 2
  with debug on).
- 401 → secret; 403 → privileges; connection refused/timeout → endpoint or firewall.
- Then verify the guest metadata read that the provider itself makes:
  `/api2/json/nodes/<node>/lxc/<vmid>/config` must contain the labels in its
  description field.