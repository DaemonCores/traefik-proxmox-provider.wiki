# Examples

Copy-paste starting points for common shapes. Every block is the full content of a guest's
Notes field — the non-label lines are optional prose.

## Minimal HTTP service

```
Simple web backend, see also /var/log/myapp.

traefik.enable=true
traefik.http.routers.app.rule=Host(`myapp.example.com`)
traefik.http.services.app.loadbalancer.server.port=80
```

## HTTPS behind the local entry point

```
traefik.enable=true
traefik.http.routers.secure.rule=Host(`secure.example.com`)
traefik.http.routers.secure.entrypoints=websecure
traefik.http.routers.secure.tls=true
traefik.http.routers.secure.tls.certresolver=dnschallenge
```

## API with rate limiting and auth — middleware carried by the guest

```
traefik.enable=true
traefik.http.routers.api.rule=Host(`api.example.com`)
traefik.http.routers.api.middlewares=api-ratelimit,api-auth
traefik.http.services.api.loadbalancer.server.port=3000

traefik.http.middlewares.api-ratelimit.ratelimit.average=100
traefik.http.middlewares.api-ratelimit.ratelimit.burst=50
traefik.http.middlewares.api-auth.basicauth.users=admin:$2y$05$<hash>
```

The two middleware definitions live in the same notes field as the router that uses them —
nothing to register centrally (this is the DaemonCores `parseMiddlewares` line; on upstream
the definitions would come from a `@file` provider instead, which still works).

## Multiple hosts with path-based routing

```
traefik.enable=true
traefik.http.routers.multi.rule=Host(`example.com`,`www.example.com`) && PathPrefix(`/api`)
traefik.http.routers.multi.priority=100
```

## Health-checked service

```
traefik.enable=true
traefik.http.routers.app.rule=Host(`myapp.example.com`)
traefik.http.services.app.loadbalancer.server.port=8080
traefik.http.services.app.loadbalancer.healthcheck.path=/health
traefik.http.services.app.loadbalancer.healthcheck.interval=10s
```

## TLS with an explicit certificate domain

```
traefik.enable=true
traefik.http.routers.secure.rule=Host(`secure.example.com`)
traefik.http.routers.secure.tls=true
traefik.http.routers.secure.tls.certresolver=dnschallenge
traefik.http.routers.secure.tls.domains=secure.example.com
```

## Provider side (static traefik.yaml), for reference

```yaml
providers:
  plugin:
    traefik-proxmox-provider:
      pollInterval: "30s"
      apiEndpoint: "https://proxmox.example.com"
      apiTokenId: "root@pam!traefik_prod"
      apiToken: "your-api-token"
      apiLogging: "debug"   # while debugging, then back to info
      apiValidateSSL: "true"
```

## After editing labels

Wait one [poll interval](Configuration), then validate from the outside world —
`curl -sI https://myapp.example.com` from your workstation, not from the guest.
Traefik's log with `apiLogging: debug` shows exactly which labels were parsed per guest.