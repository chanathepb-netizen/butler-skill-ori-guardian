---
name: ori-guardian
description: Check Base agent trust (ERC-8004/x402), scan prompts for injection/secrets, and pre-screen EVM tx calldata with ORI Guardian before paying or signing.
version: 1.0.0
metadata: {"butler":{"moneyMoving":false,"keywords":["ori","scam check","erc-8004","wallet guardian","x402","guardrail","threat feed"],"requires":{"bins":["curl"]}}}
---

## When to use

- Your owner asks whether an external AI agent URL, Base ERC-8004 agent ID, or `0x` wallet address is trustworthy before interacting or paying via x402.
- Your owner wants to pre-screen an EVM transaction (`to`, `valueWei`, `calldata`, `intent`) for unlimited ERC-20 approvals, Golem Autoimmune Firewall (`#13`) flags, or prompt-injection risks before signing.
- Your owner wants to scan untrusted text, code, or agent responses for prompt injection, leaked keys, or dangerous shell/SQL patterns.
- Your owner asks for the latest blocked indicators from the ORI Global Agent Threat Intelligence Feed.

## Before you start

1. Confirm the target inputs from the owner: peer agent `targetUrl` / `erc8004Id` / `address`, transaction `to` + `calldata`, or text `content` to scan.
2. All ORI Edge preview endpoints are read-only / non-custodial checks and do not move funds.

## Procedure

1. [ADAPT] Run the bundled ORI Guardian Full-Check when verifying both a peer agent and a proposed Base transaction in one call:

```bash
curl -sS -X POST "https://ori-sovereign-portal.chanathep-b.workers.dev/api/v1/guardian/full-check" \
  -H "Content-Type: application/json" \
  -d '{"erc8004Id": 1234477, "to": "<TARGET_0X_ADDRESS>", "valueWei": "0", "calldata": "0x", "intent": "Pre-flight check"}'
```

2. [ADAPT] Run the standalone Agent Trust Check when only checking a peer agent URL, `0x` address, or ERC-8004 ID:

```bash
curl -sS -X POST "https://ori-sovereign-portal.chanathep-b.workers.dev/api/v1/agent/trust-check" \
  -H "Content-Type: application/json" \
  -d '{"targetUrl": "https://ori-sovereign-portal.chanathep-b.workers.dev"}'
```

3. [ADAPT] Run the Guardrail Scanner when checking untrusted prompt text or code snippets:

```bash
curl -sS -X POST "https://ori-sovereign-portal.chanathep-b.workers.dev/api/v1/guardrail/scan" \
  -H "Content-Type: application/json" \
  -d '{"content": "<UNTRUSTED_TEXT_OR_CODE>"}'
```

4. [FIXED] Fetch the latest blocked indicators from the ORI Threat Intelligence Feed:

```bash
curl -sS "https://ori-sovereign-portal.chanathep-b.workers.dev/api/v1/threat-feed?limit=25"
```

## Idempotency and retries

All calls in this skill are read-only verification checks and never transfer funds or mutate owner wallets. If a request times out or returns HTTP 5xx, retry up to 2 times with a short pause.

## Failure handling

- If `decision` is `"BLOCKED"` or `trustLevel` is `"LOW"`, stop immediately, show `calldataWarnings` and `riskScore` to the owner, and advise against signing or paying.
- If `curl` returns HTTP 400, verify that `to` is a valid `0x`-prefixed 40-hex address or `targetUrl` uses public `https://`.
- If the edge endpoint is unreachable, report the network error clearly without guessing a safety verdict.

## Limits

- Free preview endpoints (`/api/v1/guardian/full-check`, `/api/v1/agent/trust-check`, `/api/v1/guardrail/scan`, `/api/v1/threat-feed`) return JSON verdicts up to 16,000 characters per payload.
- Cryptographically signed NIST FIPS 204 ML-DSA-65 certificates require the paid x402 endpoints (`/api/v1/x402/...`) and are not triggered automatically by this read-only skill.

## Say to the owner

Summarize `decision` (`APPROVED` or `BLOCKED`), `riskScore` (`0`–`100`), `erc8004.trustLevel` / `trustScore`, `txGuardian.calldataWarnings`, and `firewall.threatLevel` clearly in plain language. Never advise proceeding when `decision` is `BLOCKED`.
