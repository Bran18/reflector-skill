---
name: reflector
description: >-
  Guides integration with Reflector, the Stellar price oracle (Pulse,
  Beam, Flare, DAO, XRF). Use when building or reviewing Stellar contracts or
  dapps that need price feeds, lastprice/lastPrice, SEP-40, @reflector/contract-client,
  PulseClient/BeamClient, Flare webhooks, or when the user mentions reflector.network.
user-invocable: true
argument-hint: "[reflector task]"
---

# Reflector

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
| **Beam** | Faster feeds with time-limited access per consumer and asset | A sponsor prepays XRF via `track`. Price reads authenticate the caller. |
| **Flare** | Off-chain alerts when price moves or on heartbeat | XRF subscription balance |
| **DAO** | Cluster governance, operator rewards | Not needed for normal feed consumption |

Pulse implements the SEP-40 price queries. Beam adds a `caller` argument to `price`, `lastprice`, and `prices`. [SEP-40](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0040.md)

## Hard rules

1. **Never invent contract IDs.** Use [references/deployments.md](references/deployments.md), then confirm on [reflector.network/pulse](https://reflector.network/pulse) or Stellar oracle-providers docs. IDs can change.
2. **Match network, feed type, and data source.** Public Pulse has **four testnet feeds** (including Stellar Testnet DEX) but only **three mainnet feeds**. Pick: Pubnet DEX, Testnet DEX, CEX/DEX, or FX — each has a different contract ID. Wrong oracle → `None` / `AssetMissing`.
3. **Encode assets per feed type.** DEX feeds (Pubnet or Testnet) use `Asset::Stellar(C…)` SAC addresses. CEX/DEX and FX feeds use `Asset::Other(Symbol)` e.g. `BTC`, `GBP`. Pubnet AQUA on the testnet Pubnet-DEX oracle uses a **pubnet** `C…` address, not a testnet one. Always call `assets()` and match exactly.
4. **Handle missing quotes.** If `lastprice` / `lastPrice` returns `None` / `undefined`, skip the price-dependent action or propagate an error.
5. **Validate returned quotes.** Require a positive price and a timestamp within the protocol's freshness window at the current ledger time. Pulse's default resolution is **300 seconds**. See the [developer safeguards](references/architecture.md#consumer-safeguards) for critical operations.
6. **Use `decimals()`.** Prices are `i128` integers: `actual = price / 10^decimals`. Live Pulse feeds often use **14** decimals — do not assume 7. Use checked math; watch i128 overflow.
7. **JS reads simulate.** `PulseClient` / `BeamClient` read methods call Soroban RPC `simulateTransaction`. Provide `rpcUrl`, `contractId`, `publicKey`. Signing is only required for writes (`extendAssetTtl`, `track`, Flare, DAO).
8. **Match the client to the deployment.** Use `@reflector/contract-client` for JS or a Soroban `#[contractclient]` trait for Rust. Check the deployed contract spec when selecting write signatures, especially for Pulse sponsorship.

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
let client = ReflectorClient::new(&e, &oracle_address);
// CEX/DEX feed: Asset::Other(Symbol). DEX feed: Asset::Stellar(sac_c_address).
let asset = ReflectorAsset::Other(Symbol::new(&e, "BTC"));
// Inside a function returning Option. Here the protocol accepts two feed intervals.
let quote = client.lastprice(&asset)?;
let age = e.ledger().timestamp().checked_sub(quote.timestamp)?;
if quote.price <= 0 || age > u64::from(client.resolution()) * 2 {
    return None;
}
Some((quote.price, client.decimals()))
```

Feed matrix and per-network asset keys: [references/deployments.md](references/deployments.md).

### TypeScript (read-only Pulse)

```typescript
import { PulseClient } from "@reflector/contract-client";

const client = new PulseClient({
  publicKey: process.env.REFLECTOR_PUBLIC_KEY!,
  rpcUrl: process.env.REFLECTOR_RPC_URL!,
  contractId: process.env.REFLECTOR_PULSE_CONTRACT_ID!,
});

const decimals = await client.decimals();
const data = await client.lastPrice("BTC"); // Check presence and timestamp before use.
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
