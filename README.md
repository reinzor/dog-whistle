# Dog Whistle

A static web app. No build step, no backend, no dependencies. It must be served over HTTPS, or it won't work offline.

## GitHub Pages

Every push to `main` publishes the app through `.github/workflows/pages.yml`. Turn it on once under Settings, Pages, by setting Source to "GitHub Actions". The site is public, also when the repository is private. A private repository needs GitHub Pro for this.

## Or put it on a VPS

Replace `whistle.example.com` and `user@vps` with your own. First add a DNS A record (and AAAA, if you use IPv6) for the subdomain that points to the VPS.

```sh
ssh user@vps 'sudo mkdir -p /var/www/whistle && sudo chown $USER /var/www/whistle'
scp index.html sw.js manifest.webmanifest icon-*.png user@vps:/var/www/whistle/
```

### Caddy

Caddy gets the HTTPS certificate by itself. Add this to `/etc/caddy/Caddyfile`, then run `sudo systemctl reload caddy`:

```
whistle.example.com {
	root * /var/www/whistle
	encode gzip
	header Cache-Control no-cache
	file_server
}
```

### nginx

Add the site, reload nginx, then run `sudo certbot --nginx -d whistle.example.com`:

```nginx
server {
    listen 80;
    server_name whistle.example.com;
    root /var/www/whistle;
    add_header Cache-Control no-cache;
}
```

## Install on the iPhone

1. Open the address in Safari.
2. Tap Share, then Add to Home Screen.
3. Set up your whistles in the installed app, not in Safari. The two store their settings separately.
4. Tap "Lock Screen button" in the app and follow the steps.

## Update

Push to `main`, or copy the changed files to the VPS again. The app shows the new version the second time you open it. Your whistles are stored on the phone and are kept.

## Files

| File | What it does |
| --- | --- |
| `index.html` | The whole app: interface, tone generator, playback |
| `sw.js` | Keeps a copy on the phone, so it opens fast and offline |
| `manifest.webmanifest`, `icon-*.png` | Name and icon on the Home Screen |

Default whistles are in `DEFAULTS` in `index.html`.
