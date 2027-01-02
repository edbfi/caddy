<p align="center">
  <img src="assets/caddy.svg" alt="caddy logo" width="160">
</p>
<h1 align="center">caddy</h1>
<p align="center"><strong>Caddy in a container with Cloudflare DNS, Njalla DNS and rate limiting.</strong></p>
<p align="center">
  <a href="https://github.com/edbfi/caddy/actions/workflows/call-build.yml?query=branch%3Arelease"><img src="https://img.shields.io/github/actions/workflow/status/edbfi/caddy/call-build.yml?branch=release&amp;event=push&amp;label=CI&amp;style=flat" alt="CI"></a>
  <a href="https://github.com/moby/moby" title="Moby source, the open-source foundation of Docker Engine"><img src="https://img.shields.io/badge/Docker-2496ED?style=flat&amp;logo=docker&amp;logoColor=white" alt="Docker"></a>
  <a href="https://github.com/caddyserver/caddy" title="Caddy source"><img src="https://img.shields.io/badge/Caddy-1F88C0?style=flat&amp;logo=caddy&amp;logoColor=white" alt="Caddy"></a>
  <br>
  <a href="https://github.com/edbfi/caddy/blob/release/LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-blue?style=flat" alt="Image license: GPL-3.0"></a>
</p>

[hotio's Caddy image](https://github.com/hotio/caddy) with the [Njalla](https://github.com/caddy-dns/njalla) DNS module added. Like hotio's, it also includes [Cloudflare](https://github.com/caddy-dns/cloudflare) DNS and [rate limiting](https://github.com/mholt/caddy-ratelimit).

<p align="center"><img src="assets/preview.gif" alt="Terminal listing the Cloudflare, Njalla and rate-limit modules, then fetching a page served by Caddy" width="720"></p>

## Quick start

```bash
mkdir -p config/site
echo '<h1>Hello from Caddy</h1>' > config/site/index.html
docker run -d --name caddy --restart unless-stopped \
  -p 127.0.0.1:8080:8080 \
  -e PUID="$(id -u)" -e PGID="$(id -g)" -e TZ=Etc/UTC \
  -v "$PWD/config:/config" \
  ghcr.io/edbfi/caddy:release
```

Open <http://localhost:8080> to see the welcome page. To serve your own instead:

1. In `config/Caddyfile`, change `root * /app/www` to `root * /config/site`.
2. Run `docker restart caddy` and reload the page.

**For a real domain,** adapt the example at the end of the Caddyfile. Then run `docker rm -f caddy` and repeat only the `docker run` command, with `-p 80:8080 -p 443:8443` as its ports. Your `config` is kept.

**Sites you add are open to everyone.** `import block_world`, used by the welcome site, rejects public addresses, but don't rely on it alone: Docker can make outside visitors look private, especially over IPv6.

**Keep DNS tokens out of the Caddyfile.** Pass them with `--env-file` and refer to them as `{env.CF_API_TOKEN}`, for example. Never share `config`: it also holds your certificates' private keys.

Compose, custom Caddy builds, WireGuard VPN and image tags: **[full documentation](https://web.edb.fi/containers/caddy/)**.

## License

[GPL-3.0](LICENSE) for this image. Caddy and its modules keep their own licenses.
