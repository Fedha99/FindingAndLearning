# Methodology (Generic)

Dokumen ini menjelaskan pendekatan generik yang dipakai di vault **FindingAndLearning**. Detail target-spesifik ada di laporan masing-masing assessment.

## Goals

- Memvalidasi kontrol otorisasi & input validation pada aplikasi web
- Mendokumentasikan temuan secara dapat direproduksi
- Menghindari dampak ke sistem lain (khususnya shared hosting)

## References

- OWASP Web Security Testing Guide (WSTG)
- OWASP API Security Top 10
- WordPress REST API security practices
- Client Rules of Engagement (RoE) per engagement

## Allowed patterns (typical)

| Area | Contoh uji | Batasan |
|------|------------|---------|
| Broken Access Control | Request anon / low-priv ke endpoint admin | Hanya payload non-destruktif |
| XSS | Benign marker (`alert`, `PT_SAFE_PROBE`) | Satu/few request; cleanup jika stored |
| SSRF | Probe reachability internal | **Deteksi saja**; no exfil, no port scan |
| Info disclosure | Schema `/wp-json/`, error messages | Redact secret di laporan publik |
| Cache / Host isolation | Observasi respons | No flooding |

## Forbidden patterns (typical)

- DoS / resource exhaustion / protocol bombs
- Memory corruption / exploit reliability testing di shared host
- Brute force / credential stuffing
- Destructive DB/FS payloads
- Tindakan yang berisiko mengenai tenant lain

## Severity scale

| Rating | Arti singkat |
|--------|----------------|
| Critical | Unauth RCE, multi-tenant breakout, mass destruction |
| High | Unauth BAC ke admin/settings, stored XSS admin, SSRF dengan konten internal |
| Medium | Authz bypass low-priv → fungsi sensitif, data exposure terbatas |
| Low | Hardening gap; disclosure dengan exploit path terblokir |
| Informational | Catatan surface / kontrol positif |

## Evidence hygiene (GitHub)

- Redact nonce, cookie, token, PII
- Jangan commit dump schema penuh jika berisi data sensitif operasional
- Cantumkan bahwa pengujian **berizin**
- Prefer marker unik (`PT_SAFE_PROBE`) agar mudah dibersihkan

## Phase model

1. **Phase 1 — Anonymous:** mapping surface, write/read sensitif tanpa auth  
2. **Phase 2 — Low-priv:** role Subscriber/Editor sesuai RoE  
3. **Phase 3 — Reporting:** laporan final + remediasi + retest  

Setiap phase harus punya stop-condition untuk finding Critical (hentikan eksploitasi lebih lanjut, dokumentasikan, laporkan).
