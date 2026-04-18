# Installation and Deployment

[Back to Home](./Home.md) | [中文版本](./zh-CN-Installation-and-Deployment.md)

## Requirements

- Java: `21`
- Server: `Paper 1.20.6+` (Spigot-compatible)
- Database: MariaDB / MySQL
- Optional dependency: Vault (for `GAME_COIN` integration)

## Obtain the Plugin

### Option 1: Build Locally

Run in the `WebShopX` directory:

```bash
./gradlew shadowJar
```

Output jar is under `build/libs/`.

### Option 2: Release Build (Obfuscated)

```bash
./gradlew obfuscatedJar
./gradlew releaseObfuscated
```

Typical outputs:

- `WebShopX-<version>.jar`
- `WebShopX-<version>-obf.jar`
- `WebShopX-release-obf.jar`

## First-Time Deployment

1. Put the plugin jar into server `plugins/`.
2. Start the server once to generate default config.
3. Edit `plugins/WebShopX/config.yml`, especially `database.*`.
4. Restart the server.
5. Let players bind/set web password in-game:

```text
/ws password <new-password>
```

6. Open player web app:

```text
http://<host>:8819/
```

7. Open admin web app:

```text
http://<host>:8819/admin.html
```

## Important First-Boot Notes

### Default DB placeholders block startup

Defaults are:

- `database.host: 127.0.0.1`
- `database.schema: webshop`
- `database.username: webshop`
- `database.password: change_me`

Keeping these placeholders will prevent normal startup.

### Default bootstrap admin account

`webshop.admin-bootstrap` is enabled by default. Initial credentials:

- Username: `admin`
- Password: `admin123456`

For production, change credentials immediately or disable bootstrap.

## Runtime Mode Selection

### `internal` (default)

- Plugin serves API and static pages.
- Best for quick start and local testing.

### `external`

- Plugin serves API only.
- Static files are exported to `plugins/WebShopX/<static-root>/` (default `web`).
- Suitable for Nginx/CDN hosting.

Recommended with `external`:

- Set `webshop.api-base-url`
- Use HTTPS via reverse proxy
- Configure cache and access control

## Production Security Checklist

- Replace DB credentials and restrict DB source access.
- Disable or rotate bootstrap admin credentials.
- Serve through HTTPS with Nginx/CDN.
- Expose only required ports (default 8819).
- Back up DB and `plugins/WebShopX` data directory regularly.
- Monitor plugin logs (`webshop.logging.directory`).

## Reverse Proxy Notes (external mode)

- Host exported static assets from the plugin `web` directory.
- Proxy `/api/` to plugin backend.
- Preserve `X-Forwarded-For` for audit source IP.

## Upgrade Guidance

1. Back up database before upgrade.
2. Stop server and replace jar.
3. Start server and verify schema migration logs.
4. Validate key flows:
   - Login and sessions
   - Order and refund
   - Market buy/bid
   - Admin login and permissions

## Related Pages

- [Configuration Reference](./en-US-Configuration-Reference.md)
- [Commands and Permissions](./en-US-Commands-and-Permissions.md)
- [Troubleshooting](./en-US-Troubleshooting.md)
