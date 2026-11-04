# Installation

## 1. Add the plugin to your Traefik configuration

```yaml
experimental:
  plugins:
    traefik-proxmox-provider:
      moduleName: github.com/DaemonCores/traefik-proxmox-provider
      version: v0.8.1
```

> Existing installs pointed at `github.com/NX211/traefik-proxmox-provider` — switch
> the `moduleName` to `github.com/DaemonCores/traefik-proxmox-provider` for the
> maintained line.

## 2. Configure the provider

The plugin config belongs in Traefik's **static** configuration (`traefik.yaml`), NOT the dynamic config:

```yaml
providers:
  plugin:
    traefik-proxmox-provider:
      pollInterval: "30s"
      apiEndpoint: "https://proxmox.example.com"
      apiTokenId: "root@pam!traefik_prod"
      apiToken: "your-api-token"
      apiLogging: "info"
      apiValidateSSL: "true"
```

## 3. Option reference

See [Configuration](Configuration) for the full table, and [PVE-API-Tokens](PVE-API-Tokens)
before the first run: the provider needs a token with the right privileges or discovery
fails with 403.