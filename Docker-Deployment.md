# Running under caddy-docker-proxy

> **Status.** This walkthrough comes from the answer given in [#1](https://github.com/fabriziosalmi/caddy-mib/issues/1). It was written to be verified by the person who asked, and that confirmation never came back, so treat it as a solid starting point rather than a tested recipe. If you follow it, a note in the issue tracker saying what worked would be genuinely useful.

The problem it solves: with `caddy-docker-proxy` your Caddyfile is generated from container labels, so there is no file to add the `caddy_mib` block to.

## Step 1: build a Caddy image that includes the module

```bash
go install github.com/caddyserver/xcaddy/cmd/xcaddy@latest

git clone https://github.com/fabriziosalmi/caddy-mib.git
cd caddy-mib
xcaddy build --with github.com/fabriziosalmi/caddy-mib=./
```

Wrap the resulting binary in an image:

```dockerfile
FROM caddy:latest

WORKDIR /app
COPY caddy /usr/bin/caddy
```

```bash
docker build -t my-caddy-with-mib:latest .
```

Note that this replaces the binary in the official image, so you keep the base image while running your own Caddy build.

## Step 2: put the middleware in a snippet

`caddy_config/mib.caddyfile`, defined as a named snippet so it can be imported per site:

```caddyfile
(mib) {
    caddy_mib {
        error_codes 404 500
        max_error_count 5
        ban_duration 10s
        ban_response_body "Too many errors, you're temporarily blocked."
        ban_status_code 429
    }
}
```

## Step 3: mount it and import it from labels

```yaml
services:
  caddy:
    image: my-caddy-with-mib:latest
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./caddy_config:/config/caddy
      - caddy_data:/data
    environment:
      - CADDY_ACME_EMAIL=your@email.com
    networks:
      - proxy-net

  my_webapp:
    image: your-webapp-image
    labels:
      caddy.host: 'webapp.yourdomain.com'
      caddy.reverse_proxy: '{{upstreams}}'
      caddy.import: 'mib /config/caddy/mib.caddyfile'
    networks:
      - proxy-net

networks:
  proxy-net:
```

The line that does the work is `caddy.import`, which adds an `import mib` to the generated block for that host, pulling in the `(mib)` snippet.

## Step 4: start and check

```bash
docker compose up -d
docker compose logs -f caddy
```

Confirm the module is actually in the running binary before debugging anything else:

```bash
docker compose exec caddy caddy version
```

An unknown-directive error for `caddy_mib` means the container is running stock Caddy, not your build.

## Applying it to every site

Repeat the `caddy.import` label on each service you want protected. There is no global switch: the snippet is imported per host, which is also what lets you use different limits for different sites by defining more than one snippet.
