# Cloudflare Tunnel for worldofcode.org (da2)

**Why:** worldofcode.org sits behind Cloudflare (orange-cloud proxy). The origin is
da2 `160.36.59.121:443` (HOST nginx). Cloudflare edges reaching the origin *inbound*
on :443 were being dropped by the UTK network border / DDoS mitigation for some PoPs
(Dallas, Atlanta, …) → intermittent, PoP-specific **Cloudflare 522** ("connection
timed out") even though da2 and nginx were 100% healthy. This is upstream of da2 and
not fixable on the host.

**Fix:** a Cloudflare Tunnel. `cloudflared` on da2 dials **outbound** to Cloudflare,
so Cloudflare never needs an inbound TCP connection to origin:443. The UTK border is
completely out of the path and the whole 522 class is gone — and stays gone across
border policy changes.

## What is deployed on da2 (set up 2026-12-26)

- `cloudflared` RPM from Cloudflare's dnf repo (`pkg.cloudflare.com`), `/usr/local/bin/cloudflared`.
- Tunnel **`da2-worldofcode`**, UUID `a6c81537-ba27-41c3-97b3-9be1dc2f4797`.
- systemd service `cloudflared.service` (enabled), token-managed:
  `cloudflared --no-autoupdate tunnel run --token-file /etc/cloudflared/token`.
  The tunnel is **remotely managed** — its ingress/public-hostname route lives in the
  Cloudflare dashboard, NOT in a local config.yml.
- Public hostname / published-application route: `worldofcode.org` → **`https://localhost:443`**
  with Origin Server Name = `worldofcode.org` (so nginx's TLS cert validates).
- DNS: `worldofcode.org` is a **proxied CNAME → a6c81537-….cfargotunnel.com**
  (set via `cloudflared tunnel route dns --overwrite-dns da2-worldofcode worldofcode.org`;
  this REPLACED the old proxied A-record → 160.36.59.121 that was the broken border path).

## nginx consequence (see cloudflare-realip.conf)

Through the tunnel cloudflared connects from **127.0.0.1**, so nginx must also trust
loopback in `set_real_ip_from` (added) or every visitor logs/limits as 127.0.0.1.
`CF-Connecting-IP` is still forwarded through the tunnel → real client resolved.

## Recreate / operate

- Dashboard: **Networking → Tunnels → da2-worldofcode** (post-Feb-2026 core dashboard;
  older layout was Zero Trust → Networks). Routes are under the **Routes** tab →
  **Add → Published application** (this is the renamed "Public Hostname").
- Health: `cloudflared tunnel info da2-worldofcode` (want ≥1 healthy edge connection);
  `systemctl status cloudflared`.
- `tunnel create` / `route dns` use the origin cert `~/.cloudflared/cert.pem` (from
  `cloudflared tunnel login`) and do NOT need sudo; `service install` does.
- Cloudflare IP ranges for realip/fail2ban: https://www.cloudflare.com/ips/

All sudo steps were run BY THE USER (da2 agent cannot sudo).
