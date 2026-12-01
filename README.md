# MeetingSeal

**Local-first meeting minutes, decisions, attendees, and action-item evidence sealer for field operators and GCs.**

Offline. Deterministic. Pay once. Compatible with QuantumGuard CONTRACT-v1 and the Operator Pages suite.

## Why MeetingSeal?

Field teams lose money and time when clients later dispute what was decided in a meeting, who attended, or what actions were assigned.  
MeetingSeal captures a structured meeting record (attendees, agenda, decisions, action items, notes, optional media hashes) and seals it into a client-verifiable QuantumGuard evidence bundle.

- No SaaS. No subscription. Runs completely offline after key setup.
- Clients (or their auditors) verify the pack with the free QuantumGuard verifier (`qg verify`).
- Deterministic: same inputs → same sealed pack.
- Pairs with DailySeal, ChangeOrderSeal, and the rest of the suite.

## Quick Start

```bash
# Recommended for real Ed25519 signatures
pip install cryptography

python3 src/meetingseal.py --demo
python3 src/meetingseal.py --json samples/meeting-001.json --out sealed-meeting.json
```

Verify the output with the QuantumGuard CLI (from the quantumguard repo):

```bash
qg verify sealed-meeting.json
```

Expected verdict: **PASS**.

## What you can sell

| SKU       | Price | Includes                                      |
|-----------|-------|-----------------------------------------------|
| Operator  | $49   | CLI + sample templates + key setup guide + 1-year email support |
| Command   | $149  | + batch mode + HTML logger + reseller rights for client packs |
| Agency    | $399  | + white-label + multi-site key management + design partner onboarding |

Purchase / access: danpennic@gmail.com  
Or use the Operator Pages Stripe checkout flow.

Source remains free under Apache-2.0 OR MIT. Commercial Operator Pack sold separately.

## Stack Fit

- Python CLI (same family as DailySeal, FieldSeal, and other Seals)
- Emits QuantumGuard CONTRACT-v1 bundles (Ed25519, deterministic canonical JSON)
- Local key storage (PEM)
- Designed to drop into the Operator Pages field stack

## License

Apache-2.0 OR MIT
