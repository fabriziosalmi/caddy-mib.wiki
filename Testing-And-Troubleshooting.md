# Testing and troubleshooting

## The bundled test script

The repository ships [`test.py`](https://github.com/fabriziosalmi/caddy-mib/blob/main/test.py), which exercises the middleware against a running Caddy: it triggers the global ban, waits for it to expire, then does the same for the `/login` and `/api` per-path configurations.

```bash
python3 test.py
```

It reports each request's status code, so you watch a run of 404s turn into a 429 at the threshold, then go back to 404 once the ban expires. That transition is the whole behaviour of the module in one screen, and it is the fastest way to confirm a configuration does what you meant.

It expects a Caddy running the example Caddyfile from the README. Point it at your own configuration only after adjusting the thresholds it assumes.

## Reading the logs

```
INFO http.handlers.caddy_mib IP banned {"client_ip": "::1", "error_code": 404, "ban_expires": "2025/01/11 11:42:49.630"}
INFO http.handlers.caddy_mib cleaned up expired ban {"client_ip": "::1"}
```

Both lines carry the client IP; the ban line also carries the error code that crossed the threshold and the expiry time. Set `log_level debug` on the middleware while tuning, and add `log_request_headers User-Agent X-Forwarded-For` when you need to know *who* was banned rather than just which address.

## Nothing gets banned

In order:

1. **Is the module in the running binary?** `caddy version`, and check what your service unit or container actually starts. A Caddy without the module rejects the directive outright, so if it started at all, the config parsed
2. **Is the status code in `error_codes`?** Only listed codes are counted. A 403 from another middleware is invisible unless you list it
3. **Is the client whitelisted?** `whitelist 127.0.0.1 ::1` means local testing never bans, which is a very common way to conclude the module is broken while it works correctly
4. **Is the middleware in the request path?** It has to see the response to count it. Inside the `route` block, ahead of what generates the errors
5. **Is `error_count_timeout` too short** for the rate you are testing at? With a short window and slow manual requests, the count restarts before it reaches the threshold

## An IP gets re-banned instantly after the ban expires

Expected behaviour without `error_count_timeout`: the counter stays at the threshold, so the next single error crosses it again. Set a timeout, an hour is a good default, or upgrade if you are on a version before v1.1.0, where per-path counters could survive a ban even so. Background in [#6](https://github.com/fabriziosalmi/caddy-mib/issues/6).

## Bans last far longer than expected

Check `ban_duration_multiplier`. It compounds per offence, so a value of 2 starting from minutes reaches days in a handful of rounds. See [How banning works](How-Banning-Works).

## "Rule at index N: rule 'x' has no targets"

This is not from this project. That validation error comes from [caddy-waf](https://github.com/fabriziosalmi/caddy-waf), which has rules and targets. Caddy MIB has neither: it counts status codes. The two are separate modules and are easy to mix up, since both are Caddy middleware for blocking clients. See [#5](https://github.com/fabriziosalmi/caddy-mib/issues/5).

## Reporting a problem

Include the `caddy_mib` block from your Caddyfile, the Caddy version, and the log lines with `log_level debug` set. Since the module only reacts to status codes, the response codes your server is actually returning are usually the missing piece.
