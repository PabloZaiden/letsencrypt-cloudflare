# Let's Encrypt with Cloudflare DNS

A container that uses [Certbot](https://hub.docker.com/r/certbot/dns-cloudflare)
to issue and renew Let's Encrypt certificates via Cloudflare DNS-01. It can also
publish them to a Kubernetes TLS Secret. No inbound ports are needed.

**Image:** `ghcr.io/pablozaiden/letsencrypt-cloudflare:main`

## Get started

1. Create a Cloudflare API token with **Zone / DNS / Edit** and
   **Zone / Zone / Read**, scoped to the zone that hosts your domain.
2. Set `CLOUDFLARE_API_TOKEN`, `LETSENCRYPT_DOMAIN` (e.g. `home.example.com`),
   and `LETSENCRYPT_EMAIL` in your environment.
3. Run `docker compose up`.

The included Compose file requests a staging certificate for the base domain
and its wildcard. Files are saved in `./certs/staging/live/<domain>/`. For
trusted certificates, set `TESTING: 'false'` in `docker-compose.yml`; files will
be saved in `./certs/live/<domain>/`.

## Kubernetes

Mount persistent storage at `/etc/letsencrypt`, inject `CLOUDFLARE_API_TOKEN` from
a Secret, and set `KUBERNETES_SECRET` to the name your ingress or Gateway uses.
The pod's ServiceAccount needs permission to get, create, and patch Secrets in
its own namespace. With `TESTING=true`, the target name must end in `-staging`.

Protect the persistent storage and its backups: they contain private keys and
the Cloudflare token.

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `CLOUDFLARE_API_TOKEN` | Required | Cloudflare token scoped to the DNS zone |
| `LETSENCRYPT_DOMAIN` | Required | Lowercase base domain, without `*.` |
| `LETSENCRYPT_EMAIL` | Unset | ACME contact email; required by the Compose example |
| `LETSENCRYPT_WILDCARD` | `false` | Also include `*.<domain>` |
| `KEY_TYPE` | `ecdsa` | Certbot `--key-type` |
| `ELLIPTIC_CURVE` | `secp384r1` | Certbot `--elliptic-curve` for ECDSA; use `secp256r1` for P-256 |
| `TESTING` | `false` | Use Let's Encrypt staging |
| `KUBERNETES_SECRET` | Unset | TLS Secret to create or update |
| `CLOUDFLARE_PROPAGATION_SECONDS` | `60` | Wait time for DNS-01 propagation |
| `LETSENCRYPT_CONFIG_DIR` | `/etc/letsencrypt` | Persistent storage directory |
| `UID`, `GID` | `0`, `0` | Ownership of stored files |
