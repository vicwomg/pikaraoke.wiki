Courtesy of @acamino84.

*Instructions updated August 2026 for PiKaraoke 1.23.0. The Caddy configuration is the original and is unchanged.*

## Set an admin password first

This page puts PiKaraoke on a public hostname, so read this before the rest.

PiKaraoke refuses host-only actions — player controls, song editing, file deletion, quitting the server — unless you are signed in as the admin. **With no admin password set, everyone is the admin.** That is the right default for a box on your living room TV and the wrong one for `karaoke.example.com`, where the host-only actions are in front of anyone who finds the name.

Start the container, open the web UI, go to **Settings**, and set an admin password. It persists in the data volume below, so you only do this once.

Do not put `--admin-password` in the `command:`. It re-sets the password on every container start, which logs out every phone in the room, and it leaves the password in plain text in your compose file.

## Docker Compose

```yaml
services:
  pikaraoke:
    image: vicwomg/pikaraoke:latest
    container_name: PiKaraoke
    command: --url https://karaoke.example.com
    volumes:
      - ./songs:/app/pikaraoke-songs      # your song library
      - ./data:/home/pikaraoke/.pikaraoke # config, song database, admin password
    ports:
      # Forward host port 5555 to the PiKaraoke web interface, adjust the host port as necessary
      - "5555:5555"
    environment:
      - TZ=Europe/London
    restart: unless-stopped
```

**Mount both volumes.** The second one is easy to miss and expensive to get wrong. The container runs as the `pikaraoke` user, so `/home/pikaraoke/.pikaraoke` is where the song database, `config.ini`, your admin password and the server's cookie-signing key live. Mount only the songs directory and all of that is destroyed every time you pull a new image — which is how you upgrade.

**`--url` should be the public address**, exactly as a browser sees it, including `https://`. It sets the URL shown on the splash screen and encoded in the QR code, and it is passed to Socket.IO as the allowed CORS origin. A mismatch here is the first thing to check if the interface loads but never updates.

The full example in the repository — [docker-compose.yml.example](https://github.com/vicwomg/pikaraoke/blob/master/build_scripts/docker/docker-compose.yml.example) — carries a few extras worth copying, including log size limits and `network_mode: bridge` for cross-platform compatibility.

## Caddy

I use Caddy to manage my reverse proxies personally.

```
karaoke.example.com {
	reverse_proxy 192.168.68.51:5555
}
```

That is all Caddy needs. It forwards WebSocket upgrades and preserves the `Host` header without being asked, which is what the live queue, player controls and now-playing updates depend on.

Using a subdomain as above, you reach PiKaraoke at `karaoke.example.com` and the splash screen at `karaoke.example.com/splash`.

## Nginx

Nginx does not forward WebSocket upgrades unless you tell it to, and PiKaraoke's interface stops updating without them — the page loads, and then nothing moves.

```nginx
server {
    server_name karaoke.example.com;

    location / {
        proxy_pass http://192.168.68.51:5555;

        # Required: without these the interface loads but never updates
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Apache

Enable `mod_proxy`, `mod_proxy_http` and `mod_proxy_wstunnel` first. The rewrite pair routes upgrade requests over `ws://` and everything else over `http://`, which is what Socket.IO needs — it begins with ordinary HTTP polling and upgrades afterwards.

```apache
<VirtualHost *:443>
    ServerName karaoke.example.com
    ProxyPreserveHost On

    RewriteEngine On
    RewriteCond %{HTTP:Upgrade} =websocket [NC]
    RewriteRule /(.*) ws://192.168.68.51:5555/$1 [P,L]
    RewriteCond %{HTTP:Upgrade} !=websocket [NC]
    RewriteRule /(.*) http://192.168.68.51:5555/$1 [P,L]

    ProxyPassReverse / http://192.168.68.51:5555/
</VirtualHost>
```

## A subpath instead of a subdomain

If you would rather serve PiKaraoke at `example.com/karaoke` than on its own subdomain, pass `--base-path`:

```yaml
    command: --url https://example.com --base-path /karaoke
```

**Do not strip the prefix in the proxy.** PiKaraoke expects to receive the full `/karaoke/...` path and removes the prefix itself. Stripping it first is the usual reason a subpath setup returns a page with no styling.

Caddy, which does not strip by default:

```
example.com {
	reverse_proxy /karaoke* 192.168.68.51:5555
}
```

Nginx, where the absence of a trailing path on `proxy_pass` is what preserves the prefix:

```nginx
    location /karaoke/ {
        proxy_pass http://192.168.68.51:5555;
        # ... the same headers as above
    }
```

Socket.IO moves with it, to `/karaoke/socket.io`, so a proxy rule matching the whole prefix covers it.

## If something does not work

**The page loads but the queue never updates, buttons do nothing, or the splash screen never advances.** WebSockets are not getting through. On Nginx and Apache, check the upgrade configuration above. On any proxy, check that `--url` matches the public address exactly, including the scheme.

**Everyone can control the player.** No admin password is set. See the top of this page.

**Settings reset, or the song library is empty after an upgrade.** The `/home/pikaraoke/.pikaraoke` volume is missing from your compose file.

**Songs are there but the page is slow to appear on first start.** PiKaraoke scans the library into a database before the interface is ready. This happens once, and later starts load immediately.
