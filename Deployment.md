# Deployment

## Via Helm (Kubernetes)
For Kubernetes deployments, a Helm chart is published as an OCI artifact to GitHub Container Registry. Replace `<chart-version>` with the release you want to deploy and run:

```bash
helm install wuflow oci://ghcr.io/pwurbs/charts/wuflow --version <chart-version> \
  --namespace wuflow --create-namespace \
  -f values.yaml
```

See the [Helm chart documentation](https://github.com/pwurbs/wuflow/blob/main/chart/README.md) for configuration options, the dedicated-hostname requirement, and how the initial admin password is generated and retrieved.

The chart's [Artifact Hub page](https://artifacthub.io/packages/helm/wuflow/wuflow) lists all versions with their changes, the default values and the values schema.

## Via Container (Docker)
The recommended and easiest way to deploy wuFlow is using the pre-built container image. 
This is a minimal command to start the app initially for testing purposes in foreground mode. You should adapt it to your needs.
The version must be adapted to the latest release. There is no "latest" tag.

The image is built for linux/amd64 and linux/arm64.

```bash
docker run -it \
  -p 8080:8080 \
  -e WF_INITIAL_ADMIN_PASSWORD="secure-pssw0rd" \
  -e WF_SECURE_COOKIE=false \
  -v /tmp:/data \
  -e WF_DBPATH="/data/wuflow.db" \
  ghcr.io/pwurbs/wuflow:<image-version>
```

Then you can access the app at `http://localhost:8080` and login with email `admin@local` and the configured password.

## Via Go (Source binary)
If you prefer running the application directly from the source code, ensure you have Go and Node.js (version 24+) installed, clone the repository, and run:

```bash
(cd static/js && npm ci && npm run build)
go run . -initial-admin-password "secure-pssw0rd" -secure-cookie=false
```

The first command builds the frontend with Vite into `static/dist/app`, which the Go binary embeds. Run `npm run build` again after changing files in `static/`.

The same way, you can access the app at `http://localhost:8080` and login with email `admin@local` and the configured password.

## Reverse Proxy
As the app only offers unencrypted HTTP, **it is mandatory to run it behind a reverse proxy** (e.g. Nginx, Traefik) within the same environment that **handles TLS termination** and forwards requests to the app. Otherwise, it would not be possible to use the secure cookie flag, which is mandatory for the security of the application. The reverse proxy should also be configured to forward the actual client IP to the app using the configured **Remote IP Header**.

For the Remote IP Header to work correctly and securely:
- **Block direct access to wuFlow's port** — bind it to `localhost` or a private interface, or restrict it with a firewall rule, so it is not reachable from the internet. This is the foundational requirement: if an attacker can connect to wuFlow directly, they can set any `X-Forwarded-For` header they like, bypassing IP-based rate limiting entirely.
- **The proxy that sees the real client IP must set the header authoritatively.** wuFlow reads the first entry of a comma-separated `X-Forwarded-For` value. That entry is only trustworthy if the proxy closest to the client strips any client-supplied header and sets its own. If your reverse proxy itself sits behind a CDN or runs as a container (so its direct peer is a bridge or node IP, not the real client), then it must be configured to trust and preserve the upstream header rather than overwrite it — the CDN or outermost layer is then responsible for the authoritative first entry:
  - **Cloudflare** strips client-supplied forwarded headers and sets its own — no extra configuration needed on your reverse proxy for the first entry.
  - **Nginx**: use `proxy_set_header X-Forwarded-For $remote_addr;` (not `$proxy_add_x_forwarded_for`, which appends to the existing header).
  - **Traefik**: configure `trustedIPs` on the entry point to include the upstream peer's IP (CDN edge or container bridge). This tells Traefik to trust and preserve the existing `X-Forwarded-For` chain rather than stripping it. Without `trustedIPs`, Traefik strips forwarded headers from untrusted peers and the real client IP is lost (see [Traefik docs on forwarded headers](https://doc.traefik.io/traefik/routing/entrypoints/#forwarded-headers)).

  If the outermost proxy appends its value to any client-supplied header, wuFlow cannot distinguish the real client IP from an attacker-controlled value, and all clients through the proxy will share a single rate-limit bucket.

**Enable compression on the reverse proxy.** Like TLS, compression is left to the proxy; wuFlow itself sends its responses uncompressed. On slow connections, compression makes the first page load and the Backlog and Archive views considerably faster.
- **Traefik**: add the [`compress` middleware](https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/compress/) to the route that serves wuFlow. With the [Helm chart](https://github.com/pwurbs/wuflow/blob/main/chart/README.md), set `ingress.compress: true`.
- **Nginx**: `gzip on;` with `gzip_types text/css text/javascript application/javascript application/json;` (HTML is always compressed when `gzip` is on).

**Caching needs no proxy configuration.** wuFlow sets the cache headers itself; don't let the proxy override them (see [Frontend](Frontend#delivery)).