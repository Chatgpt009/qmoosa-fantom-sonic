# Sonic (Fantom) — QMoosa PQC Project Collection (`qmoosa-fantom-sonic`)

- **GitHub Owner:** [Chatgpt009](https://github.com/Chatgpt009)
- **Primary Blockchain:** **Sonic (Fantom)** (`fantom-sonic`)
- **Ecosystem / VM:** EVM L1 · `EVM`
- **Primary Wallets:** Rabby / MetaMask
- **PQC Migration Note:** High-throughput settlement target
- **Total Unique Projects in this Repo:** **2,500** (theologian: 2500)
- **GitHub Pages URL (after enabling Pages):** https://chatgpt009.github.io/qmoosa-fantom-sonic/

> Part of the **40-Blockchain × 2,500-Project = 100,000 PQC Projects** collection under [Chatgpt009](https://github.com/Chatgpt009).
> Uses a clean 1-repo-per-blockchain structure instead of 100,000 separate repos so GitHub rate limits are respected.

## Included Components
- `registry/tokens.json` — All **2,500** unique projects whose primary blockchain is **Sonic (Fantom)**
- `registry/blockchains.json` — Full 40-blockchain catalog metadata
- `lean-proofs/TokenomicsInvariants.lean` — Formally verified invariants (Lean 4.37.1)
- `rattle-contracts/` — Rattle (`.rt`) + AnTT (`.antt`) research-preview contract scaffolds (unverified until run with Rattle toolchain on Linux x86-64)
- `crypto-inventory/` — 4-Category 5W1H Cryptographic Inventory + CycloneDX 1.6 CBOM + SAST scanner
- `web/` — Zero-build GitHub Pages explorer (standalone)

## Sample Projects (First 15 of 2,500)

| ID | Symbol | Project Name | Category | Conway Rule | PQC Standards |
| -- | ------ | ------------ | -------- | ----------- | ------------- |
| 14 | `MAI` | Maimonides Prime | `theologian` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 54 | `CAL` | Calvin Prime | `theologian` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 94 | `TUL` | Tulsidas Prime | `theologian` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 134 | `MERT` | Merton Prime | `theologian` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 174 | `HXQH` | Nagarjuna Alpha | `theologian` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 214 | `ALFA` | Al-Farabi Alpha | `theologian` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 254 | `GERS` | Gersonides Alpha | `theologian` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 294 | `DIJB` | Augustine Beta | `theologian` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 334 | `KLXZ` | Origen Beta | `theologian` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 374 | `RPMX` | Vasubandhu Beta | `theologian` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 414 | `YTBV` | Al-Ghazali Gamma | `theologian` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 454 | `FWQT` | Laozi Gamma | `theologian` | `B3678/S34678` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 494 | `NAFR` | Kabir Gamma | `theologian` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 534 | `UDUP` | Eckhart Gamma | `theologian` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 574 | `BHJN` | Ramanuja Delta | `theologian` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |

## Local Verification

```powershell
lean lean-proofs/TokenomicsInvariants.lean
python crypto-inventory/scan_cbom.py
python -m http.server 8080 --directory web
```
