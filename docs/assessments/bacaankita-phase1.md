# Security Assessment Report — bacaankita.com (Phase 1 Draft)

**Assessment type:** Authorized web application penetration test  
**Focus:** WordPress REST API & plugin endpoints (anonymous)  
**Environment:** Shared hosting (Jagoan Hosting), OpenResty, LiteSpeed Cache, Imunify360  
**Report status:** Draft — Phase 1  
**Related notes:** [Phase 1 summary](../../assessments/bacaankita-phase-1/README.md) · [BK-01](../../assessments/bacaankita-phase-1/findings/BK-01-superb-form-nonce.md) · [Canvas mindmap](../../assessments/bacaankita-phase-1/mindmap.canvas)

> Testing was performed under a client Rules of Engagement (RoE). Destructive, DoS, and multi-tenant-impact actions were out of scope.

---

## 1. Executive Summary

Phase 1 evaluated unauthenticated access to WordPress REST and plugin APIs discovered via the public `/wp-json/` index.

**Outcome:** Strong anonymous posture. Sensitive write/config endpoints returned `401 Unauthorized`. Form submission required secondary verification beyond a CSRF nonce.

| Severity | Count |
|----------|------:|
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 1 (`BK-01`) |

**Residual risk:** Authenticated low-privilege Broken Access Control not yet tested (Phase 2).

---

## 2. Scope

### In scope

- BAC on REST routes (anonymous)
- Benign input validation / XSS probes
- SSRF **detection** only (no exfiltration)
- Information disclosure
- Plugins: Rank Math, Superb Addons, LiteSpeed, AMP, Post Views Counter, wp-abilities, MCP

### Out of scope

- Memory corruption exploits
- DoS / protocol bombs / resource exhaustion
- Brute force / credential stuffing
- Destructive payloads
- Actions risking other tenants on shared hosting
- Direct origin-IP attacks beyond noting firewall blocks

---

## 3. Attack Surface (summary)

| Item | Value |
|------|--------|
| Site | Bacaankita (`https://bacaankita.com`) |
| REST namespaces | 18 |
| REST routes | 264 |
| Auth advertised | Application Passwords |

Edge controls observed: OpenResty WAF, Imunify360 bot-protection, origin IP firewalled.

---

## 4. Finding

### BK-01 — Anonymous Form Nonce Disclosure (Superb Addons) — Low

| Field | Detail |
|-------|--------|
| OWASP | A01 Broken Access Control / Information Disclosure |
| Endpoint | `GET /wp-json/superbaddons/form/nonce` |
| Status | Confirmed |

**Description:** Unauthenticated clients receive a form nonce JSON value. Public forms sometimes do this by design; it still weakens CSRF and aids automation.

**Follow-up:** `POST /wp-json/superbaddons/form/submit` with fresh nonce + benign XSS probe returned:

```json
{"success":false,"message":"Security verification failed. Please refresh and try again."}
```

**Impact:** Low. XSS/submit abuse not confirmed due to secondary verification (CAPTCHA/Turnstile/bot check).

**Remediation:**

1. Rate-limit `/form/nonce` and `/form/submit`
2. Issue nonce only after JS challenge / Turnstile
3. Server-side sanitize (`wp_kses`) regardless of client checks
4. OpenResty throttle for unauthenticated `/wp-json/superbaddons/`

---

## 5. Secure test results (anonymous)

| Endpoint | Result | Conclusion |
|----------|--------|------------|
| `POST /wp-json/rankmath/v1/updateSettings` | `401 rest_forbidden` | Secure |
| `POST /wp-json/superbaddons/form/submit` | Security verification failed | Blocked |
| `POST /wp-json/litespeed/v3/wp_rest_echo` | `401` | No anon SSRF |
| `GET/POST /wp-json/amp/v1/options` | `401` (+ AMP manage error on write) | Secure |
| `GET /wp-json/superbaddons/form/submissions` | `401` | Secure |
| `GET /wp-json/litespeed/v1/tool/check_ip` | `401` | Secure |
| `GET /wp-json/wp-abilities/v1/abilities` | `401` | Secure |
| `GET /wp-json/mcp/mcp-adapter-default-server` | `401` | Secure |

### Positive controls

- Rank Math / AMP / LiteSpeed sensitive routes reject anonymous callers
- Superb submission listing not public
- Defense-in-depth on form submit beyond nonce
- Imunify360 reduces unauthenticated automation from non-allowlisted IPs

---

## 6. Informational observations

- Large empty-`args` writable surface in schema (prioritization signal, not proof of BAC)
- Application Passwords endpoint advertised in index
- Requests missing `/wp-json/` prefix are not valid WordPress REST tests
- Automated lab IPs may be blocked by Imunify360 before reaching the app

---

## 7. Recommendations

1. Remediate `BK-01` (nonce issuance + rate limits)
2. Keep WordPress core & plugins patched
3. Restrict unauthenticated write methods to sensitive namespaces at OpenResty where public write is not required
4. Proceed to **Phase 2**: Subscriber (low-priv) retests of Rank Math / AMP / Superb / status export-import-backup / `batch/v1` / abilities `/run`

---

## 8. Conclusion

Phase 1 did not identify Critical or High issues on anonymous REST write paths. One Low finding (`BK-01`) was confirmed with blocked exploit follow-through. Residual risk is primarily **untested authenticated authorization** across a large plugin REST surface.

---

## Document control

| Version | Date | Notes |
|---------|------|--------|
| 0.1 Draft | 2026-07-25 | Phase 1 anonymous REST only; GitHub documentation copy |
