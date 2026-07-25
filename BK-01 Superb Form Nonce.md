---
tags:
  - finding
  - low
  - superbaddons
  - wordpress
id: BK-01
severity: Low
status: confirmed
target: bacaankita.com
---

# BK-01 — Superb Form Nonce Disclosure

**Parent:** [[Bacaankita Pentest Phase 1]]  
**Canvas:** [[Bacaankita Pentest Phase 1.canvas]]

## Summary

`GET /wp-json/superbaddons/form/nonce` mengembalikan nonce form ke user **anonymous**.

## Evidence

```http
GET /wp-json/superbaddons/form/nonce
→ 200 {"nonce":"<redacted>"}
```

```http
POST /wp-json/superbaddons/form/submit
+ nonce + benign XSS probe
→ {"success":false,"message":"Security verification failed. Please refresh and try again."}
```

## Impact

- Melemahkan CSRF untuk form publik / memudahkan automasi probe
- **XSS tidak confirmed** — secondary verification menahan submit

## Remediation

1. Rate-limit `/form/nonce` & `/form/submit`
2. Terbitkan nonce setelah Turnstile / JS challenge
3. Sanitize server-side (`wp_kses`)
4. OpenResty throttle `/wp-json/superbaddons/`

## Related secure tests

- Submissions list → 401
- Rank Math / AMP / LiteSpeed / abilities / MCP → 401
