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
As the app only offers unencrypted HTTP, **it is mandatory to run it behind a reverse proxy** (e.g. Nginx, Traefik) within the same environment that **handles TLS termination** and forwards requests to the app. Otherwise, it would not be possible to use the secure cookie flag, which is mandatory for the security of the application. The reverse proxy should also pass the actual client IP to the app, see below.

### Client IP
wuFlow uses the client IP for the login and token-refresh rate limits and in its request logs. Behind a reverse proxy, the TCP connection comes from the proxy, so set **Remote IP Header** (`WF_REMOTE_IP_HEADER`) to the header in which your proxy passes the client IP. Otherwise all users share the proxy's IP and thus one login rate limit.

How wuFlow selects the client IP:
- It uses the header only if the request comes directly from a **trusted proxy** (`WF_TRUSTED_PROXIES`, default: loopback and the private ranges). From any other peer, it ignores the header and uses the IP of the connection.
- It reads the header from the right and skips trusted proxies. The first IP that isn't a trusted proxy is the client. Entries left of it are ignored, because the client can write them itself. If every entry is a trusted proxy, the leftmost one is used. Several lines of the header count as one list.
- If it reaches an entry that isn't an IP address, it uses the IP of the connection and logs a warning.

So the proxy may append to an `X-Forwarded-For` header the client sent; that's the usual behaviour of Nginx and Cloudflare. Hosts in a private network count as trusted proxies under the default, so a client in your LAN can set its own client IP: directly at wuFlow's port, and through a proxy that appends to the header. Keeping wuFlow's port reachable only for the proxy (bind it to `localhost` or a private interface, or use a firewall rule) closes only the direct path. To rule out both, narrow `WF_TRUSTED_PROXIES` to the proxy's address.

Settings per setup:

| Setup | `WF_REMOTE_IP_HEADER` | `WF_TRUSTED_PROXIES` | Proxy requirement |
|---|---|---|---|
| Proxy on the same host or in a Docker/private network | `X-Forwarded-For` | default | Nginx: `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;` — Traefik: nothing |
| Proxy with a public IP | `X-Forwarded-For` | the proxy's IP | as above |
| Kubernetes ([Helm chart](https://github.com/pwurbs/wuflow/blob/main/chart/README.md)) | set by the chart | default | A load balancer or CDN in front of the ingress controller must be trusted by it (Traefik: `forwardedHeaders.trustedIPs`) |
| Cloudflare proxy | `CF-Connecting-IP` | default | Only Cloudflare may reach the origin (firewall on [Cloudflare's IP ranges](https://www.cloudflare.com/ips/) or Authenticated Origin Pulls); otherwise anyone can set this header |

A proxy that doesn't trust the hop in front of it replaces the header, and all users share that hop's IP. Add only proxies or CDNs you know to a proxy's trusted IPs, never a whole network that internet clients may appear from.

**Enable compression on the reverse proxy.** Like TLS, compression is left to the proxy; wuFlow itself sends its responses uncompressed. On slow connections, compression makes the first page load and the Backlog and Archive views considerably faster.
- **Traefik**: add the [`compress` middleware](https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/compress/) to the route that serves wuFlow. With the [Helm chart](https://github.com/pwurbs/wuflow/blob/main/chart/README.md), set `ingress.compress: true`.
- **Nginx**: `gzip on;` with `gzip_types text/css text/javascript application/javascript application/json;` (HTML is always compressed when `gzip` is on).

**Caching needs no proxy configuration.** wuFlow sets the cache headers itself; don't let the proxy override them (see [Frontend](Frontend#delivery)).