# CAIN-42 service — swarm-orchestrator

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Swarm Orchestrator - turns a customer-drawn node/edge graph into real

**Status:** prototype service · **tests:** 2 test files, `19 passed in 3.02s` on this host.

## API

| Method | Path |
|---|---|
| GET | `/health` |
| GET | `/health/ready` |
| GET | `/metrics` |
| POST | `/swarms/compile` |
| POST | `/swarms` |
| GET | `/swarms/{swarm_id}` |
| PUT | `/swarms/{swarm_id}` |
| DELETE | `/swarms/{swarm_id}` |

## What is verified

- The service's own test suite passes: `python3 -m pytest -q` → `19 passed in 3.02s` (recorded in `VERIFICATION.json`).
- The API list above is read from the source at build time.

## What is not

- The source is withheld (FIRME AI CORPORATION IP), so a third party cannot re-run these tests from this repository.
- This is **not** a third-party audit, not a production SLA, not SOC 2 and not a certification.
- No customer deployment is claimed.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
