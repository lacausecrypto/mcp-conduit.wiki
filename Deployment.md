# Deployment

See the main repository for deployment guides:

- [Docker](https://github.com/lacausecrypto/mcp-conduit#docker)
- [Kubernetes (Helm)](https://github.com/lacausecrypto/mcp-conduit/tree/main/deploy/helm/conduit)
- [Examples](https://github.com/lacausecrypto/mcp-conduit/tree/main/examples)

## Quick Docker

```bash
docker run -d --name conduit \
  -p 8080:8080 -p 9090:9090 \
  -v ./conduit.config.yml:/app/conduit.config.yml \
  -e CONDUIT_ADMIN_KEY=$(openssl rand -hex 32) \
  ghcr.io/lacausecrypto/mcp-conduit
```

## Kubernetes (Helm)

```bash
helm install conduit deploy/helm/conduit \
  --set config.adminKey=$(openssl rand -hex 32)
```
