# Deployment

## Via Container (Docker)
The recommended and easiest way to deploy wuFlow is using the pre-built container image. 
This is a minimal command to start the app initially for testing purposes in foreground mode. You should adapt it to your needs.
The version must be adapted to the latest release. There is no "latest" tag.

**Currently, the public image is only built for linux/arm64**

```bash
docker run -it \
  -p 8080:8080 \
  -e WF_INITIAL_ADMIN_PASSWORD="secure-pssw0rd" \
  -e WF_SECURE_COOKIE=false \
  -v /tmp:/data \
  -e WF_DBPATH="/data/wuflow.db" \
  ghcr.io/pwurbs/wuflow:1.0.0
```

Then you can access the app at `http://localhost:8080` and login with email `admin@local` and the configured password.

## Via Go (Source binary)
If you prefer running the application directly from the source code, ensure you have Go installed (version 1.25+), clone the repository, and run:

```bash
go run . -initial-admin-password "secure-pssw0rd" -secure-cookie=false
```

The same way, you can access the app at `http://localhost:8080` and login with email `admin@local` and the configured password.

### Reverse Proxy
As the app only offers unencrypted HTTP, **it is mandatory to run it behind a reverse proxy** (e.g. Nginx, Caddy, Traefik) that **handles TLS termination** and forwards requests to the app. Otherwise, it would not be possible to use the secure cookie flag, which is mandatory for the security of the application. The reverse proxy should also be configured to forward the actual client IP to the app using the configured **Remote IP Header**.

For the Remote IP Header to work correctly and securely:
- **Firewall wuFlow's port** so it is only reachable from the reverse proxy, not directly from the internet or untrusted networks.
- **Configure the proxy to overwrite the header**, not append to it. For example, in Nginx use `proxy_set_header X-Forwarded-For $remote_addr;` rather than `proxy_add_header`. If the proxy appends its value to any client-supplied header, wuFlow cannot distinguish the real client IP from an attacker-controlled value, and all clients through the proxy will share a single rate-limit bucket.