---
name: reflector
description: >-
  Guides integration with Reflector Network, the Stellar price oracle (Pulse,
  Beam, Flare, DAO, XRF). Use when building or reviewing Stellar contracts or
  dapps that need price feeds, lastprice/lastPrice, SEP-40, @reflector/contract-client,
  PulseClient/BeamClient, Flare webhooks, or when the user mentions reflector.network.
user-invocable: true
argument-hint: "[reflector task]"
---

# Reflector Network

Procedural guidance for integrating [Reflector](https://reflector.network) — decentralized price oracles on Stellar. Reflector nodes agree off-chain and write into SEP-40-compatible oracle contracts; consumer contracts and dapps **read** that on-chain state.

Read this file first, then open **only** the reference that matches the task.

## When to use this skill

- Choosing or calling a Reflector price feed (Pulse, Beam)
- Writing a Soroban consumer contract that reads `lastprice` / `prices`
- Using `@reflector/contract-client` from Node.js, Next.js, or scripts
- Flare price subscriptions (webhooks) or DAO/XRF governance
- Reviewing DeFi logic that depends on oracle quotes (liquidation, peg, rebalancing)

## Related skills

- Soroban contract development → Stellar `smart-contracts` skill
- Frontend wallet + contract invocation → Stellar `dapp` skill
- RPC / Horizon reads → Stellar `data` skill

## Pick the product

| Product | Use when | Cost |
|---------|----------|------|
| **Pulse** | Public 5-minute feeds; free on-chain reads | Someone must sponsor feed TTL (`extend_asset_ttl`) |
| **Beam** | Faster, flexible feeds; consumer contract prepays | XRF burned per read via `track` + `caller` |
| **Flare** | Off-chain alerts when price moves or on heartbeat | XRF subscription balance |
| **DAO** | Cluster governance, operator rewards | Not needed for normal feed consumption |

Both Pulse and Beam implement [SEP-40](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0040.md). Interface details differ slightly (Beam adds `caller` on reads).

## Hard rules

1. **Never invent contract IDs.** Use [references/deployments.md](references/deployments.md), then confirm on [reflector.network/pulse](https://reflector.network/pulse) or Stellar oracle-providers docs. IDs can change.
2. **Match network and data source.** Mainnet vs testnet; Stellar DEX vs external CEX/DEX vs fiat FX. Wrong oracle → missing or wrong asset.
3. **Encode assets correctly.** `Asset::Stellar(Address)` for on-chain SAC/classic assets; `Asset::Other(Symbol)` for external tickers (`BTC`, `CHF`). Pubnet DEX Pulse often keys feeds by **contract address**, not human ticker — call `assets()` and match precisely.
4. **Treat missing prices as failure.** `None` / `undefined` from `lastprice` / `lastPrice` means no usable quote (missing or stale). Do not proceed with `.unwrap()` in production paths.
5. **Check staleness.** Compare `PriceData.timestamp` to ledger time. Default resolution is **300 seconds** (5 minutes). Reject quotes older than your protocol's threshold before liquidation, mint, or burn.
6. **Use `decimals()`.** Prices are `i128` integers: `actual = price / 10^decimals`. Live Pulse feeds often use **14** decimals — do not assume 7. Use checked math; watch i128 overflow.
7. **JS reads simulate.** `PulseClient` / `BeamClient` read methods call Soroban RPC `simulateTransaction`. Provide `rpcUrl`, `contractId`, `publicKey`. Signing is only required for writes (`extendAssetTtl`, `track`, Flare, DAO).
8. **Prefer official clients.** `@reflector/contract-client` for JS; copy `#[contractclient]` traits from [reflector-contract](https://github.com/reflector-network/reflector-contract) for Rust — do not hand-roll mismatched interfaces.

## Routing

| Task | Reference |
|------|-----------|
| How Reflector works, price encoding, Pulse vs Beam | [references/architecture.md](references/architecture.md) |
| Public oracle addresses (mainnet / testnet) | [references/deployments.md](references/deployments.md) |
| Rust consumer contract integration | [references/rust-consumer.md](references/rust-consumer.md) |
| TypeScript / JavaScript client | [references/js-client.md](references/js-client.md) |
| Flare webhooks, DAO ballots, XRF | [references/flare-dao.md](references/flare-dao.md) |
| Liquidation, algo-stablecoin TWAP, portfolio rebalancing | [references/examples.md](references/examples.md) |
| Running a cluster node (pointers only) | [references/operators.md](references/operators.md) |

## Quick start

### Rust (Pulse consumer)

```rust
let client = ReflectorPulseClient::new(&e, &oracle_address);
let asset = ReflectorAsset::Other(Symbol::new(&e, "BTC"));
let quote = client.lastprice(&asset);
// Validate: quote.is_some(), timestamp fresh, then use quote.unwrap().price with client.decimals()
```

### TypeScript (read-only Pulse)

```typescript
import { PulseClient } from "@reflector/contract-client";

const client = new PulseClient({
  publicKey: process.env.REFLECTOR_PUBLIC_KEY!,
  rpcUrl: process.env.REFLECTOR_RPC_URL!,
  contractId: process.env.REFLECTOR_PULSE_CONTRACT_ID!,
});

const decimals = await client.decimals();
const data = await client.lastPrice("BTC"); // undefined if stale/missing
```

See [references/js-client.md](references/js-client.md) for env setup and [reflector-market-board](https://github.com/Bran18/reflector-market-board) for a working Next.js demo.

## Canonical links

- Docs: https://reflector.network/docs
- How it works: https://reflector.network/docs/how-it-works
- Interface: https://reflector.network/docs/interface
- Examples: https://reflector.network/docs/examples
- Contract repo: https://github.com/reflector-network/reflector-contract
- JS client: https://github.com/reflector-network/contract-client-js
- Node repo: https://github.com/reflector-network/reflector-node
