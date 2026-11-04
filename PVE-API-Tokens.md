# PVE API Tokens — setup for the provider

The provider talks to the PVE API with a token, and PVE enforces privileges per token. A token without audit rights sees an empty cluster — the classic failure looks like "provider connects fine but discovers nothing".

## Minimal role

```bash
# Proxmox VE 8.x or earlier
pveum role add traefik-provider -privs "VM.Audit,VM.Monitor,Sys.Audit,Datastore.Audit"

# Proxmox VE 9.0 or later (VM.Monitor removed, replaced by granular privileges)
pveum role add traefik-provider -privs "VM.Audit,VM.GuestAgent.Audit,Sys.Audit,Datastore.Audit"
```

Then create the token and grant the role cluster-wide:

```bash
pveum user token add root@pam traefik_prod
pveum acl modify / -token 'root@pam!traefik_prod' -role traefik-provider
```

Save the token secret when it is displayed — PVE shows it exactly once.

## Why the 9.x change matters

In PVE 9.0 the `VM.Monitor` privilege was removed and replaced by granular privileges. The
provider resolves VM IPs through the QEMU guest agent, which requires `VM.GuestAgent.Audit`.
A role carried over from 8.x without the update still reads container metadata but gets
**403** on VM IP discovery — the routers appear, then fall back to hostname resolution
(which may not resolve from your edge). See [How-It-Works](How-It-Works).

Scope tighter if you like: the role can be restricted to specific pools or `/vms/*` paths
instead of `/` — audit-only rights mean an exposed token cannot start, stop or console
anything, but remember it still reveals every guest's metadata, so keep the token secret
in Traefik's secret store rather than inline in the static file when the edge is shared.

## Quick permission check

From the host running Traefik:

```bash
curl -sk -H "Authorization: PVEAPIToken=root@pam!traefik_prod=<secret>" \
  https://proxmox:8006/api2/json/nodes
```

A 200 with a node list proves the token, the endpoint and the network path in one shot.
A 401 points at the token secret, a 403 at the privileges.