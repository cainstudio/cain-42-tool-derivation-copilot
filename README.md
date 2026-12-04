# CAIN-42 service — derivation-copilot

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Derivation assistant that keeps a checkable chain from premises to a result.

**Status:** prototype service · **tests:** 1 test files, `============================== 16 passed in 2.42s ==============================` on this host.

## API

| Method | Path |
|---|---|
| GET | `/health` |
| POST | `/v1/derivation/check/derivative` |
| POST | `/v1/derivation/check/integral` |
| POST | `/v1/derivation/check/algebraic` |
| POST | `/v1/derivation/suggest` |
| GET | `/v1/derivation/history/{user_id}` |
| GET | `/metrics` |

## What is verified

- The service's own test suite passes: `python3 -m pytest -q` → `============================== 16 passed in 2.42s ==============================` (recorded in `VERIFICATION.json`).
- The API list above is read from the source at build time.

## What is not

- The source is withheld (FIRME AI CORPORATION IP), so a third party cannot re-run these tests from this repository.
- This is **not** a third-party audit, not a production SLA, not SOC 2 and not a certification.
- No customer deployment is claimed.

## Related sealed evidence

- `e397r-per-replica-proofs-2026-11-26` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `e399r-cross-host-proof-2026-11-26` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `e455m-derivational-repair-2026-11-27` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `ksr3-proofloop-falsework-keystone-rsi-2026-12-01` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
