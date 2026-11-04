# VM / Container labeling

The whole contract: the provider reads the **Notes** field of every running VM/container.
Each line that starts with `traefik.` is a Traefik label; anything else in the field is
ignored prose, so you can keep real notes next to your routes. The one mandatory label is
`traefik.enable=true` — without it the instance is invisible (by design: a guest that has
not opted in must never be routed).

Writing labels: edit the guest in the PVE UI → Summary → the Notes box (pencil icon), one
label per line. Scripted setups write the same field as the `description` key of the guest
config (`pct set <id> --description`, or the QEMU equivalent) — keep each label on its own
line and the syntax flat `traefik.key=value` (no shell interpolation, no variable
expansion: write the resolved values).

## The essentials

```
traefik.enable=true
traefik.http.routers.myapp.rule=Host(`myapp.example.com`)
traefik.http.services.myapp.loadbalancer.server.port=8080
```

The service name is what glues router to service; the port is the only thing the provider
cannot guess on its own.

## Routers, entry points, TLS

```
traefik.http.routers.myapp.entrypoints=websecure
traefik.http.routers.myapp.tls=true
traefik.http.routers.myapp.tls.certresolver=myresolver
traefik.http.routers.myapp.tls.domains=example.com
traefik.http.routers.myapp.tls.options=tlsoptions@file
```

## Middlewares

Referencing a centrally defined middleware (defined in Traefik's file provider):

```
traefik.http.routers.myapp.middlewares=compression,auth@file
```

Carrying the middleware definition on the instance itself (DaemonCores `parseMiddlewares`):

```
traefik.http.middlewares.myapp-ratelimit.ratelimit.average=100
traefik.http.middlewares.myapp-ratelimit.ratelimit.burst=50
traefik.http.routers.myapp.middlewares=myapp-ratelimit
```

The provider merges the definitions into the dynamic configuration it emits, so the guest
ships its whole HTTP behavior in its notes. Full Traefik middleware syntax applies
(rate limit, headers, redirects, IP allowlists…); define-and-reference in the same
label set, and reuse one definition across several routers of the same guest.

## Services: health checks, sticky, HTTPS backends

```
traefik.http.services.myapp.loadbalancer.healthcheck.path=/health
traefik.http.services.myapp.loadbalancer.healthcheck.interval=10s
traefik.http.services.myapp.loadbalancer.healthcheck.timeout=5s

traefik.http.services.myapp.loadbalancer.sticky.cookie.name=session
traefik.http.services.myapp.loadbalancer.sticky.cookie.secure=true
traefik.http.services.myapp.loadbalancer.sticky.cookie.httponly=true

traefik.http.services.myapp.loadbalancer.server.scheme=https
```

## A complete Notes field

```
Backup notes for myapp: see runbook section 4.
Restarted 2026-10-30 after migration.

traefik.enable=true
traefik.http.routers.myapp.rule=Host(`myapp.example.com`)
traefik.http.routers.myapp.entrypoints=websecure
traefik.http.routers.myapp.middlewares=myapp-ratelimit
traefik.http.routers.myapp.tls=true
traefik.http.routers.myapp.tls.certresolver=myresolver
traefik.http.services.myapp.loadbalancer.server.port=8080
traefik.http.services.myapp.loadbalancer.healthcheck.path=/health

traefik.http.middlewares.myapp-ratelimit.ratelimit.average=100
```

Free prose above and below travels in the Notes field without disturbing anything —
only lines starting with `traefik.` count.

## Rules of thumb learned in production

- Verify a new route from outside the cluster (curl the public URL). An `up` from the
  guest's localhost proves nothing about the edge.
- Changing labels only re-converges at the next [poll interval](Configuration) —
  do not chase a route before the interval has elapsed.
- A typo in a label line (e.g. `traefik.http.routers.myapp.middlewares` pointing at a
  definition that is defined nowhere) used to invalidate the whole provider payload
  upstream; on this line the definition can be carried in the same notes field.