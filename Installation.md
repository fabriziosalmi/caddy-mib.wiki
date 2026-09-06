# Installation

The module is compiled into the Caddy binary. There is nothing to load at runtime and no plugin directory.

## Requirements

- **Go 1.20 or later**, to build
- **Caddy v2.9.0 or later**

## Build

```bash
git clone https://github.com/fabriziosalmi/caddy-mib.git
cd caddy-mib
xcaddy build --with github.com/fabriziosalmi/caddy-mib=./
```

If you do not have `xcaddy`:

```bash
go install github.com/caddyserver/xcaddy/cmd/xcaddy@latest
```

The build produces a `caddy` binary in the current directory. That binary, not your distribution's Caddy, is the one that understands `caddy_mib`.

## Verify

```bash
./caddy version
```

Then check that the directive parses, which is the real test:

```bash
./caddy validate --config /path/to/Caddyfile
```

A Caddy that was not built with the module rejects `caddy_mib` as an unknown directive. If you see that after installing, you are running the wrong binary: check what your service unit actually starts, which is the usual cause on a machine that already had Caddy from a package.

## Where the directive goes

Inside a `route` block in your site definition:

```caddyfile
:8080 {
    route {
        caddy_mib {
            error_codes 404
            max_error_count 10
            ban_duration 5s
        }

        handle {
            respond "Hello world!" 404
        }
    }
}
```

Order matters in Caddy: the middleware has to see the response status to count it, so it belongs in the request path ahead of whatever generates the errors.

For Docker, see [Running under caddy-docker-proxy](Docker-Deployment).
