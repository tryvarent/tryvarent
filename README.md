<div align="center">
  <a href="https://tryvarent.tech"><img src="assets/varent-banner.jpg" alt="Varent — Evidence Before Intelligence. Visit tryvarent.tech" width="100%" /></a>
  <p>Read-only on-chain evidence infrastructure for autonomous systems and AI agents.</p>
  <p><strong>Contract address</strong><br/><code>0x462a98450181ce2b9928573c5e5c8afe78153c30</code></p>
  <p><a href="https://tryvarent.tech">tryvarent.tech</a> · <a href="https://x.com/TryVarent">X / @TryVarent</a> · <a href="https://github.com/tryvarent/veritas">Core repository</a> · <a href="https://github.com/tryvarent/veritas/blob/main/docs/ARCHITECTURE.md">Architecture</a></p>
</div>

---

## Our thesis

An intelligent system is only as reliable as the evidence it receives. A transaction hash alone does not establish whether a transaction succeeded, which block contains it, or whether separate providers agree on the reported outcome.

Varent builds an evidence layer between public blockchain infrastructure and applications that need to interpret on-chain events. Rather than asking a language model to infer transaction status, our first engine, **Veritas**, retrieves and cross-checks transaction data, returns structured observations, and makes uncertainty explicit.

We design for reproducibility, precision, and transparent failure modes.

## Infrastructure

| Component | Description | Source |
|:---|:---|:---|
| Veritas Core | Python evidence verifier with native Hermes plugin and MCP server | [veritas](https://github.com/tryvarent/veritas) |
| Veritas SDK | Typed Robinhood Chain adapter for JavaScript and TypeScript | [veritas-sdk](https://github.com/tryvarent/veritas-sdk) |
| Evidence Spec | Report schema, content-digest validation and semantic consistency checks | [evidence-spec](https://github.com/tryvarent/evidence-spec) |
| Agent Examples | Executable MCP client, native command builder and conservative report consumer | [agent-examples](https://github.com/tryvarent/agent-examples) |
| Varent Console | Public React/TypeScript website and read-only transaction verification interface | [tryvarent.github.io](https://github.com/tryvarent/tryvarent.github.io) |

## Architecture

```mermaid
flowchart TD
    H[Hermes Agent] --> P[Native plugin / direct slash command]
    M[MCP client] --> S[MCP stdio server]
    P --> V[Veritas Python verifier]
    S --> V
    B[Browser or Node application] --> T[Veritas TypeScript SDK]
    V --> R[Read-only public RPC endpoints]
    T --> R
    R --> O[Provider observations]
    O --> E[Deterministic evidence report]
    E --> C[Schema and consistency validation]
    C --> A[Application or agent presentation]
```

### Observation pipeline

1. Validate the transaction hash and requested chain.
2. Query the configured RPC providers independently.
3. Check chain identity, receipt and transaction identity, reported block membership, sender, recipient and requested native value.
4. Compare the observations and distinguish disagreement, pending state, unavailable providers and missing evidence.
5. Construct a deterministic report with exact integer wei values, explicit limitations and a SHA-256 content identifier.

The identifier detects report-content changes; it does not establish the truth or authenticity of a provider's claims.

## Network coverage

| Network | Chain ID | Python core | TypeScript SDK / console |
|:---|---:|:---:|:---:|
| Robinhood Chain | 4663 | Supported | Supported |
| Ethereum | 1 | Supported | — |
| Base | 8453 | Supported | — |
| HyperEVM | 999 | Supported | — |

Robinhood is our first focus. The native engine includes configurations for all four networks; the public browser console and current SDK focus on Robinhood mainnet. Provider availability varies.

## Evidence contract

Reports separate observed data from conclusions. Each observation carries a provider label and its state. A selected receipt status, block and native value are included only when the report's evidence permits it.

| Verdict | Interpretation |
|:---|:---|
| `provider_agreement` | At least two matching observed receipts, without contradictory pending evidence. |
| `provider_disagreement` | Observations conflict; definitive value and status are withheld. |
| `single_provider_only` | Only one receipt is available. |
| `pending_observed` | At least one provider reports a pending transaction and no receipt was observed. |
| `not_observed` | All configured observations found no receipt or pending transaction. |
| `insufficient_evidence` | Available observations do not support a conclusion. |

### Historical verification example

The following is a recorded Robinhood mainnet test result, not a live price, balance, or claim of finality.

```json
{
  "chain_id": 4663,
  "verdict": "provider_agreement",
  "observed_receipts": 2,
  "total_providers": 2,
  "receipt_status": "success",
  "transaction_value_wei": "49322582864000",
  "block_number": 140679486,
  "finality": "not_evaluated"
}
```

[Full recorded report](https://github.com/tryvarent/veritas/blob/main/verification/live-robinhood.json) · [Report schema and validator](https://github.com/tryvarent/evidence-spec)

## Developer quickstart

### Native Hermes integration

Install the plugin into your active Hermes profile and enable it. A working Hermes installation is required.

```bash
git clone https://github.com/tryvarent/veritas.git ~/.hermes/plugins/onchain-evidence
hermes plugins doctor onchain-evidence
hermes plugins enable onchain-evidence
```

The direct command returns the evidence summary without relying on a model to rewrite its exact numeric values:

```text
/txevidence 0x5ecd1bf04295e885f9b18b8dbaf8050dfc7cad6a81f62d5a56d1b4cf6759dfa4 robinhood
```

### MCP integration

The existing Veritas MCP server is available inside the core repository. Use the documented stdio configuration or the runnable [MCP client example](https://github.com/tryvarent/agent-examples). Always specify the desired chain.

### TypeScript SDK

```bash
git clone https://github.com/tryvarent/veritas-sdk.git
cd veritas-sdk
npm ci
npm test
npm run build
npm run verify -- 0x5ecd1bf04295e885f9b18b8dbaf8050dfc7cad6a81f62d5a56d1b4cf6759dfa4
```

The SDK is available from source and is not yet published on npm. Browser applications require HTTPS or localhost, and the public RPC endpoints must permit the request.

## Engineering and verification

| Check | Recorded results |
|:---|:---:|
| [Native engine](https://github.com/tryvarent/veritas/actions) | 26 tests |
| [Website adapter](https://github.com/tryvarent/tryvarent.github.io/actions) | 10 tests |
| [SDK](https://github.com/tryvarent/veritas-sdk/actions) | 10 tests |
| [Report validator](https://github.com/tryvarent/evidence-spec/actions) | 9 tests |
| [Agent examples](https://github.com/tryvarent/agent-examples/actions) | 6 tests |

The project has recorded successful live Robinhood observations and direct Hermes integration verification. The website console also returned matching observations from both configured providers during a public-browser test. A later MCP client attempt successfully recovered a report but had no available RPC receipts; it is documented as insufficient evidence rather than a live verification success.

GitHub Actions run automated checks for each code repository. Test coverage does not imply uninterrupted network availability or an independent security audit.

## Design principles

- **Evidence first** — query real observations before interpreting them.
- **Deterministic outputs** — preserve exact native value and explicit state.
- **Read-only by design** — no wallet secrets, signatures or transaction submission.
- **Transparent uncertainty** — report disagreement and provider failures instead of hiding them.
- **Composable interfaces** — native plugin, MCP, SDK and structured report contract.

## Development direction

- Improve interoperability and independent report validation.
- Strengthen live-provider regression tests across supported chains.
- Prepare reusable SDK distribution and standalone MCP packaging.
- Expand developer documentation and integration examples.

These are development directions, not claims of already released functionality.

## Boundaries

Varent is not a language model, blockchain, bridge, wallet, or trading system. Matching RPC observations are corroboration, not cryptographic inclusion or finality proof. A successful receipt does not establish token delivery, bridge settlement, or the reason for a failed transaction. Public RPC providers may share underlying infrastructure.

Varent is an independent technical project, unaffiliated with Robinhood or Nous Research.

---

<div align="center">
  <strong>Evidence Before Intelligence.</strong>
  <p><a href="https://tryvarent.tech">tryvarent.tech</a> · <a href="https://x.com/TryVarent">@TryVarent</a></p>
</div>
