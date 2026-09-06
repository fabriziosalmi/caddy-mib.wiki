# How banning works

## The counting model

For every response whose status appears in `error_codes`, the client IP's counter goes up. When it reaches `max_error_count`, the IP is banned for `ban_duration` and receives `ban_status_code` with `ban_response_body`. The ban is lifted automatically when it expires: there is nothing to clean up.

Counters are kept per IP, and separately per path where `per_path` blocks exist. Being banned on `/login` does not ban the same client on `/api`.

## The sliding window, and why it exists

By default, errors accumulate forever. That has a consequence which surprised people ([#6](https://github.com/fabriziosalmi/caddy-mib/issues/6)): once an IP has passed the threshold and served its ban, its counter is still at the threshold, so a single accidental 404 weeks later triggers an immediate re-ban.

`error_count_timeout` fixes that by making the window slide:

```caddyfile
caddy_mib {
    error_codes 404
    max_error_count 5
    ban_duration 10m
    error_count_timeout 1h
}
```

- three errors in ten minutes, count is 3
- nothing for 61 minutes, which exceeds the timeout
- one more error, count restarts at **1**, no ban
- four more in quick succession, count reaches 5, banned

Without it, all errors accumulate indefinitely and the re-ban behaviour above applies.

**Which to choose.** A timeout of about an hour is a sensible default: it catches concentrated probing while forgiving the occasional stray request. Leave it off only when you actually want zero tolerance.

Related fix in v1.1.0: when a ban expires, error counts are now cleared across all paths for that IP, not only under the bare IP key. On earlier versions a stale per-path count could survive a ban.

## Exponential growth

`ban_duration_multiplier` multiplies the ban on each subsequent offence. With `ban_duration 10s` and a multiplier of `2`, a persistent offender sees 10s, 20s, 40s, 80s and so on.

This compounds faster than people expect. Starting from minutes rather than seconds, a multiplier of 2 reaches days within a handful of offences. Start short, and let the multiplier do the work.

## Whitelist and CIDR bans

They are two independent lists and they solve opposite problems:

- `whitelist` exempts IPs and CIDRs from ever being banned. Put your own networks and your monitoring here. Not doing so is the usual way to lock yourself out
- `cidr_bans` blocks whole ranges outright, without waiting for an error count

Using both is normal: ban a broad range and whitelist the part of it you control.

## What the client sees

`ban_status_code` accepts only `403` or `429`, and defaults to `403`. **`429` is usually the better choice**: it means "too many requests", which is what happened, and well-behaved clients and crawlers back off on it rather than treating it as a permanent refusal.

`ban_response_body` sets the body. Leave it empty and banned clients get an empty response, which is legitimate but tells an honest user nothing about why.
