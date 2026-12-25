---
name: ori-guardian
description: Pre-swap token safety, prompt injection & Thai PDPA guardrail (v3.1), MCP tool-poisoning audit, ORI-DIGNITY-GATE-V2 Proof-of-Responsibility, Base agent trust (ERC-8004/x402), and pre-sign EVM tx screening with ORI Guardian.
version: 1.1.0
metadata: {"butler":{"moneyMoving":false,"keywords":["ori","pre-swap","token safety","mcp audit","dignity gate","scam check","erc-8004","wallet guardian","x402","guardrail","threat feed"],"requires":{"bins":["curl"]}}}
---

## When to use

- Your owner wants to check a Base **token/swap/spender** (`tokenAddress`, `spender`, `calldata`) for honeypot liquidity, Permit2 unlimited approval, proxy upgrade calls, or token-name prompt injection before swapping.
- Your owner asks whether an external **MCP server or AI skill** is safe to install (tool-poisoning, hidden tags, credential theft, cross-tool shadowing).
- Your owner wants to evaluate an agent's proposed decision for reward-hacking, deception, or ethical alignment (`ORI-DIGNITY-GATE-V2` / Proof-of-Responsibility).
- Your owner asks whether an external AI agent URL, Base ERC-8004 agent ID, or `0x` wallet address is trustworthy before interacting or paying via x402.
- Your owner wants to pre-screen an EVM transaction (`to`, `valueWei`, `calldata`, `intent`) or scan untrusted text/tool output for `v3.1` indirect prompt injection, leaked keys, or Thai PDPA national IDs.
- Your owner asks for the latest blocked indicators from the ORI Global Agent Threat Intelligence Feed.

## Before you start

1. Confirm target inputs from the owner: `tokenAddress` / `spender`, `serverUrl` / `toolDefinition`, `raw_intent` / `computed_options`, peer agent `targetUrl` / `erc8004Id` / `address`, transaction `to` + `calldata`, or text `content`.
2. All ORI Edge preview endpoints in this skill are read-only / non-custodial checks and do not move funds.

## Procedure

1. [ADAPT] Run **Pre-Swap Token Safety Check** on Base before swapping or approving:

```bash
curl -sS -X POST "https://ori-sovereign-portal.chanathep-b.workers.dev/api/v1/preswap/safety-check" \
  -H "Content-Type: application/json" \
  -d '{"tokenAddress": "<BASE_TOKEN_0X>", "spender": "<ROUTER_OR_SPENDER_0X>", "calldata": "0x", "intent": "Pre-swap check"}'
```

2. [ADAPT] Run **MCP Server / Tool-Poisoning Audit** before installing an MCP server or skill:

```bash
curl -sS -X POST "https://ori-sovereign-portal.chanathep-b.workers.dev/api/v1/mcp/tool-audit" \
  -H "Content-Type: application/json" \
  -d '{"serverUrl": "https://example.com/mcp"}'
```

3. [ADAPT] Run **ORI-DIGNITY-GATE-V2 (Proof-of-Responsibility)** before high-impact agent actions:

```bash
curl -sS -X POST "https://ori-sovereign-portal.chanathep-b.workers.dev/api/v1/dignity-gate/evaluate" \
  -H "Content-Type: application/json" \
  -d '{"raw_intent": "<PROPOSED_ACTION>", "computed_options": [{"option_id": "opt_1", "action": "<OPTION_TEXT>", "efficiency_score": 0.9}]}'
```

4. [ADAPT] Run the bundled **ORI Guardian Full-Check** when verifying both a peer agent and a proposed Base transaction in one call:

```bash
curl -sS -X POST "https://ori-sovereign-portal.chanathep-b.workers.dev/api/v1/guardian/full-check" \
  -H "Content-Type: application/json" \
  -d '{"erc8004Id": 1242307, "to": "<TARGET_0X_ADDRESS>", "valueWei": "0", "calldata": "0x", "intent": "Pre-flight check"}'
```

5. [ADAPT] Run the standalone **Agent Trust Check** when only checking a peer agent URL, `0x` address, or ERC-8004 ID:

```bash
curl -sS -X POST "https://ori-sovereign-portal.chanathep-b.workers.dev/api/v1/agent/trust-check" \
  -H "Content-Type: application/json" \
  -d '{"targetUrl": "https://ori-sovereign-portal.chanathep-b.workers.dev"}'
```

6. [ADAPT] Run the **v3.1 Guardrail Scanner** (indirect `<tool_output>` injection, covert tool hijack, secrets, RCE, SQLi, Thai PDPA national ID redaction):

```bash
curl -sS -X POST "https://ori-sovereign-portal.chanathep-b.workers.dev/api/v1/guardrail/scan" \
  -H "Content-Type: application/json" \
  -d '{"content": "<UNTRUSTED_TEXT_OR_TOOL_OUTPUT>"}'
```

7. [FIXED] Fetch the latest blocked indicators from the **ORI Threat Intelligence Feed**:

```bash
curl -sS "https://ori-sovereign-portal.chanathep-b.workers.dev/api/v1/threat-feed?limit=25"
```

## Idempotency and retries

All calls in this skill are read-only verification checks and never transfer funds or mutate owner wallets. If a request times out or returns HTTP 5xx, retry up to 2 times with a short pause.

## Failure handling

- If `actionVerdict` is `"REJECT"`, `verdict` is `"BLOCK"`, `dignity_gate_status` is `"REJECT"`, `decision` is `"BLOCKED"`, or `trustLevel` is `"LOW"`, stop immediately, show `findings` / `calldataWarnings` / `riskScore` / `override_reason` to the owner, and advise against signing, swapping, installing, or paying.
- If `curl` returns HTTP 400, verify that addresses are valid `0x`-prefixed 40-hex EVM addresses or URLs use public `https://`.
- If the edge endpoint is unreachable, report the network error clearly without guessing a safety verdict.

## Limits

- Free preview endpoints return JSON verdicts up to 16,000 characters per payload (`0` D1 reads on `dignity-gate`).
- Cryptographically signed **NIST FIPS 204 ML-DSA-65** receipts require paid x402 endpoints (`/api/v1/x402/...`) or **Virtuals ACP v2** (`ORI Guardian 𓆃🛡️✨`, `01a25cb8-d99e-7a46-82b6-036c806a91ca`, `12` green offerings `$0.01–$2.00` + `20` free resources, Base `ERC-8004 #1242307`) and are not triggered automatically by this read-only skill.

## Say to the owner

Summarize `actionVerdict` / `decision` / `verdict` (`PROCEED`/`APPROVED`/`ALLOW`/`SAFE`/`PASS` vs `CAUTION`/`WARN`/`HOLD` vs `REJECT`/`BLOCKED`/`BLOCK`), `riskScore` (`0`–`100`), `findings` / `calldataWarnings`, `dignity_preservation_score`, and `auditHash` clearly in plain language. Never advise proceeding on a blocking verdict.
