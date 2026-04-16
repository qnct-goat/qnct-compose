# QNCT Compose Services

Self-hosted Docker Compose configurations for QNCT.io infrastructure.
All services are Traefik-ready for deployment on Coolify.

## Services

| Service | Domain | Purpose |
|---------|--------|---------|
| Lago | lago.qnct.cloud | Billing Engine (AGPL) |
| Stalwart | mail.qnct.cloud | Mail Server SMTP/IMAP (MIT) |

## Deployment via Coolify

1. Add this repo as a source in Coolify
2. Create application with build_pack: dockercompose
3. Set docker_compose_location to /lago/docker-compose.yml or /stalwart/docker-compose.yml
4. Configure environment variables
5. Deploy

## Lago Setup

Generate required secrets:
```bash
openssl rand -hex 64   # SECRET_KEY_BASE
openssl genrsa 2048 | base64  # LAGO_RSA_PRIVATE_KEY
openssl rand -hex 32   # ENCRYPTION keys (3x)
```
