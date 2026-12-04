# e291-correlated-anchors-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000246 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T15:20:06Z |
| Merkle root | `96a24abf1bb5456efa782754af4d9a018cdbfb95f3190f683684ce826fae63a8` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 17 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e291-correlated-anchors-2026-11-25/`.

## Contents

- `E291_ACCEPTANCE_REGISTRY.json`
- `E291_EXTERNAL_REVIEW_STATUS.json`
- `E291_FINAL_REPORT.md`
- `E291_MANIFEST.json`
- `E291_OMEGA_SEAL.json`
- `E291_PREREGISTRATION.json`
- `E291_PREREGISTRATION_FREEZE.json`
- `E291_PUBLIC_SUMMARY.md`
- `E291_ROWS.jsonl`
- `E291_RUN_REPORT.json`
- `E291_SALT_COMMITMENT.json`
- `E291_SALT_REVEALED.json`
- `E291_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `verify_e291_offline.py`
