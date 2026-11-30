---
name: cngg-direct
description: Use when adding a China-direct hostname beside a tunnel.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [DNS, Caddy, Cloudflare, DirectAccess]
    related_skills: []
---

# China direct hostname

## When to Use

Use when a domestic hostname should reach the origin directly, next to an existing Cloudflare tunnel hostname.

A `cngg` name is the domestic direct entry. It is not a China CDN. The tunnel hostname stays on Cloudflare. Do not orange-cloud the direct name.

## Add the name

1. Create an A record for the new hostname. `proxied` must be false. TTL 120. Point it at the same WAN IPv4 as the current direct name.
2. Add the hostname to the ddns-go domain list so the next WAN change updates it. Keep the old direct name in that list until callers have moved.
3. Put the new hostname on the existing Caddy site, same port. TLS stays DNS-01. Keep the reverse proxy to the local app. Do not change the tunnel hostname.
4. Add `https://<new-host>:<port>` to the app origin allowlist and set the public URL to it. Add the hostname to the local preview `allowedHosts`.
5. Restart ddns and Caddy. Restart the app. If the tunnel service stops because it depends on the app, start the tunnel again.

## Check

The new URL returns 200 with a valid certificate. Response has no `cf-ray` and no CDN cache header. The old direct URL and the tunnel URL still return 200.

## Do not

- Do not proxy the A record through Cloudflare. That removes the direct path.
- Do not put the house IP, API token, or runtime secret file in a repo or a reply.
- Do not restart the app and walk away without checking the tunnel. A dependency stop leaves the tunnel hostname at Cloudflare 530.
