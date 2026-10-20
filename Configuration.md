# Configuration
Configuration is done by either Envvar or command line argument using the following priority (highest to lowest):
1. Command-line flags (e.g., `-port 8080`)
2. Environment variables (e.g., `WF_PORT=8080`)
3. Internal default values

**Configuration options:**

| Title | Envvar name | argument name | Default | short description |
|---|---|---|---|---|
| HTTP Port | `WF_PORT` | `-port` | `8080` | The port to run the web server on. |
| Database Path | `WF_DBPATH` | `-dbpath` | `wuflow.db` | The path and name of the SQLite file. |
| Secret Key | `WF_SECRET_KEY` | `-secret-key` | *Random* | Used for JWT signing and session token hash. |
| Admin Email | `WF_INITIAL_ADMIN_EMAIL` | `-initial-admin-email` | `admin@local` | Email for the first sysadmin user created on initial startup. |
| Admin Password | `WF_INITIAL_ADMIN_PASSWORD` | `-initial-admin-password` | *None* | Password for the first sysadmin user. **Must be provided on first run.** |
| Log Level | `WF_LOG_LEVEL` | `-log-level` | `info` | Logging verbosity (`debug`, `info`, `warn`, `error`). |
| Secure Cookie | `WF_SECURE_COOKIE` | `-secure-cookie` | `true` | Restricts auth cookies to HTTPS. Disable (`false`) only for internal HTTP networks. |
| API Rate Limit | `WF_API_RATE_LIMIT` | `-api-rate-limit` | `true` | Enables per-user API rate limiting to prevent abuse. |
| Remote IP Header | `WF_REMOTE_IP_HEADER` | `-remote-ip-header` | *None* | HTTP header with the client IP behind a reverse proxy (e.g. `X-Forwarded-For`, `CF-Connecting-IP`). Used only if the direct peer is a trusted proxy; the client is the rightmost entry that isn't a trusted proxy, see [Reverse Proxy](Deployment#reverse-proxy). |
| Trusted Proxies | `WF_TRUSTED_PROXIES` | `-trusted-proxies` | Loopback and private ranges | Comma-separated CIDRs or IPs of the reverse proxies whose Remote IP Header is used. Only takes effect if Remote IP Header is set. A set value replaces the default list. An invalid entry stops the app at startup, including an IPv4-mapped IPv6 range like `::ffff:10.0.0.0/104` (write it in IPv4 notation). |

**Configuration Remarks:**
- **Initial admin email/password** is **only** used to create the first sysadmin user on initial startup and store it in the database. For email, the default can be used, but the password **must** be defined for the initial startup and comply to the password policy (at least 12 characters, at most 72 bytes, no common passwords). The app won't start initially without a valid password. You can change email or password later in the user settings.
- If the **Secret Key** is not configured, a random key is generated on startup. This invalidates all sessions and forces users to login again. If you want to provide persistent sessions which survive restarts, you **must** provide a stable secret key. This key should have at least 32 characters, be a high-entropy random string and **must** be stored securely. Because it's used for JWT signing and session token hash, a **revealed or compromised key will compromise the security** of the entire application.
- **Secure Cookie** must be kept **enabled** for production environments. Otherwise, there is the risk that the critical security related cookies are sent over unencrypted connections. The Secure cookie flag requires TLS, so this only works correctly when the app runs behind a TLS-terminating reverse proxy. Setting this to false and going without a TLS terminating reverse proxy **is only recommended for internal and trustworthy HTTP networks**.
- The **Remote IP Header** setting lets wuFlow see the actual client IP behind a reverse proxy. If it is empty, the client IP is taken from the TCP connection, which behind a proxy is the proxy's IP: all users then share one login rate limit, and the request logs show the proxy's IP. **Trusted Proxies** defines which peers may set this header. The default (`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `::1`, `fc00::/7`) fits a proxy on the same host, in a Docker network or in a Kubernetes cluster. Narrow it to your proxy's address if other hosts in your private networks shouldn't be able to set their own client IP. See [Reverse Proxy](Deployment#reverse-proxy).
- **Timing parameters** are not configurable but are fixed at well-reasoned defaults. None of these require tuning for typical deployments.
  - *Server (transport layer):*
    - `ReadTimeout` — **15 s**: maximum time to read the full HTTP request (headers + body).
    - `WriteTimeout` — **15 s**: maximum time to write the full HTTP response.
    - `IdleTimeout` — **60 s**: closes keep-alive connections that have been idle.
  - *Server (application layer):*
    - Request timeout — **5 s**: per-request deadline propagated through all database calls; a slow or blocked query is cancelled rather than held open indefinitely.
    - Graceful shutdown drain — **15 s**: maximum time the server waits for in-flight requests to finish after receiving `SIGTERM`.
  - *Session / authentication:*
    - JWT access token — **15 min**: short-lived token embedded in the auth cookie.
    - Refresh token — **24 h**: backs the persistent session; renewed automatically on each access-token refresh.