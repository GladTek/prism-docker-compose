# Jahia Prism - Docker Compose

![Docker Pulls](https://img.shields.io/docker/pulls/achaabni/jahia-prism?style=for-the-badge&logo=docker&logoColor=white&label=Docker%20Pulls)
![Jahia](https://img.shields.io/badge/Jahia-8.2+-00A0E3?style=for-the-badge&logo=jahia&logoColor=white)
![Formidable](https://img.shields.io/badge/Formidable-0.6.0-6366F1?style=for-the-badge)

Local stack that runs the `achaabni/jahia-prism` image with Postgres, Mailpit and Traefik (TLS).

This repo does not build the image (see `prism-docker`) and does not hold the template source (see `gladtek-prism`).
## Quick start

Requires Docker Compose v2 and free ports `80`, `443`, `8080`, `8025`, `1025`, `9229`.

```bash
cp env.example .env
docker compose up
```

Open https://prism.localhost (accept the self-signed certificate). First boot takes a few minutes while the image downloads Formidable and jContent; wait for `Installation completed` in `docker compose logs jahia`.

Login: `root` / `root1234`.

## Services

| Service | URL |
|---|---|
| Jahia | https://prism.localhost |
| Mailpit (SMTP on `:1025`) | https://mailpit.localhost |
| Traefik dashboard | https://traefik.localhost/dashboard/ |
| Postgres | internal only |

## Configuration

Every variable has a default in `docker-compose.yml`; `env.example` lists them all. The ones you are most likely to change:

| Variable | Default | Purpose |
|---|---|---|
| `SUPER_USER_PASSWORD` | `root1234` | Jahia root password |
| `MCP_ENABLED` | `false` | Install the MCP module and create an API token |
| `MCP_API_TOKEN` | — | Token value used when MCP is enabled |
| `JAHIA_IMAGE` | `achaabni/jahia-prism:latest` | Jahia image |
| `JAHIA_HOST` | `prism.localhost` | Jahia hostname |
| `DB_PASS` | `dbpassword` | Postgres password |

`.env` is gitignored.

## Provisioning

The image installs the modules and the `prism` site. This repo only adds the mail server config and, optionally, MCP:

- `jahia/provisioning/base.yaml`: always runs.
- `jahia/provisioning/mcp.yaml`: appended when `MCP_ENABLED=true`.

The one-shot `provisioning-render` container merges them into a shared volume before Jahia starts.

## Common tasks

```bash
docker compose up -d                 # start in background
docker compose logs -f jahia         # tail Jahia logs
docker compose down                  # stop
docker compose down -v               # stop and wipe data
docker compose up -d --force-recreate jahia provisioning-render   # apply MCP_ENABLED change
```
