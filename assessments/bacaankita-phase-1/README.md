---
tags:
  - pentest
  - wordpress
  - bacaankita
  - phase-1
date: 2026-07-25
status: draft
---

# Bacaankita — Phase 1 (Anonymous REST)

| | |
|--|--|
| **Target** | `bacaankita.com` |
| **Stack** | WordPress · OpenResty · LiteSpeed · Imunify360 · shared hosting |
| **Hasil** | **1 Low** · 0 Critical/High/Medium |
| **Laporan** | [docs/assessments/bacaankita-phase1.md](../../docs/assessments/bacaankita-phase1.md) |
| **Mindmap** | [mindmap.canvas](mindmap.canvas) |
| **Finding** | [BK-01](findings/BK-01-superb-form-nonce.md) |

## Mermaid mindmap

```mermaid
mindmap
  root((Bacaankita.com<br/>Phase 1 Anon REST))
    Infrastructure
      OpenResty WAF
      LiteSpeed Cache
      Imunify360
      Jagoan multi-tenant
      Origin firewalled
    Attack Surface
      264 routes
      18 namespaces
      App Passwords
      Plugins
        Rank Math
        Superb Addons
        LiteSpeed
        AMP
        wp-abilities
        MCP
    Findings
      BK-01 Low
        GET form/nonce
        Nonce tanpa auth
        Submit tetap blocked
        XSS not confirmed
    Secure Controls
      Rank Math 401
      AMP 401
      LiteSpeed 401
      Abilities 401
      MCP 401
      Submissions 401
    Phase 2
      Subscriber BAC
      Rank Math export/import
      batch/v1
      abilities /run
```

## Verdict

Postur anonymous **kuat**. Tidak ada BAC/XSS/SSRF confirmed. Residual: uji low-priv (Phase 2).
