# FindingAndLearning

Vault dokumentasi untuk **authorized security assessment**, temuan, dan pembelajaran keamanan web.

> **Ethical use only.** Jangan uji sistem tanpa izin tertulis (RoE).

## Struktur repo

```text
FindingAndLearning/
├── README.md                          ← halaman utama GitHub
├── docs/
│   ├── methodology.md                 ← metodologi generik
│   └── assessments/
│       └── bacaankita-phase1.md       ← laporan Phase 1
└── assessments/
    └── bacaankita-phase-1/
        ├── README.md                  ← ringkasan + mindmap Mermaid
        ├── mindmap.canvas             ← mindmap Obsidian Canvas
        └── findings/
            └── BK-01-superb-form-nonce.md
```

## Assessment aktif

| Assessment | Phase | Temuan | Link |
|------------|-------|--------|------|
| bacaankita.com | 1 — anonymous REST | 1 Low | [overview](assessments/bacaankita-phase-1/README.md) · [laporan](docs/assessments/bacaankita-phase1.md) |

### Finding

| ID | Severity | Judul |
|----|----------|-------|
| [BK-01](assessments/bacaankita-phase-1/findings/BK-01-superb-form-nonce.md) | Low | Superb Addons anonymous form nonce disclosure |

Kontrol anon yang aman (401 / blocked): Rank Math, AMP, LiteSpeed, Superb submissions, wp-abilities, MCP.

## Cara pakai

```bash
git clone https://github.com/Fedha99/FindingAndLearning.git
```

- **GitHub:** baca `README.md` dan folder `docs/`
- **Obsidian:** *Open folder as vault* → buka `assessments/bacaankita-phase-1/mindmap.canvas`

## Prinsip

1. Hanya assessment berizin  
2. Evidence benign; secret di-redact  
3. Hindari uji yang berisiko multi-tenant  
4. Finding harus reproducible (endpoint, impact, remediasi)

## Disclaimer

Penyalahgunaan materi ini di luar otorisasi adalah tanggung jawab pengguna. Pengujian tanpa izin adalah ilegal.

## License

All rights reserved kecuali dinyatakan lain. Fork untuk lab pribadi diperbolehkan dengan mempertahankan disclaimer.
