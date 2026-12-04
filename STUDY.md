# e474-vbi-value-of-information-2026-11-29

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Verification is budgeted; not every claim deserves a re-run.

| | |
|---|---|
| OMEGA seal | OMEGA-000000839 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T22:23:13Z |
| Merkle root | `63551e303e0191d0bf4db20e49cf8596de9736409bab171ec499814e537170f6` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **VALUE_OF_INFORMATION_GATE_SUPPORTED** |
| Files | 22 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e474-vbi-value-of-information-2026-11-29/`.

## Contents

- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `VBI_ACCEPTANCE_REGISTRY.json`
- `VBI_DEVIATIONS.json`
- `VBI_EXTERNAL_REVIEW_STATUS.json`
- `VBI_FINAL_REPORT.md`
- `VBI_LIMITATIONS.md`
- `VBI_MANIFEST.json`
- `VBI_MEMORY.json`
- `VBI_NEXT_PLAN.md`
- `VBI_OMEGA_SEAL.json`
- `VBI_PREREGISTRATION.json`
- `VBI_PREREGISTRATION_FREEZE.json`
- `VBI_PUBKEY.pem`
- `VBI_PUBLIC_SUMMARY.md`
- `VBI_RUN_REPORT.json`
- `VBI_SIGNED_BODY.json`
- `VBI_TAMPER_RESULTS.json`
- `VBI_VERIFICATION_RESULTS.json`
- `verify_vbi_offline.py`
