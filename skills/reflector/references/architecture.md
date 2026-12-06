# Reflector architecture

## What Reflector is

Reflector is a **decentralized price oracle** for Stellar. It combines:

1. **Oracle smart contracts** (Pulse, Beam) — on-chain storage and SEP-40 consumer interface
2. **Reflector nodes** — fetch, normalize, aggregate prices; reach consensus; submit updates
3. **DAO** — governs the cluster; XRF is the utility/fee token

Consumer contracts and dapps **never** talk to nodes directly for price reads. They invoke the oracle contract, which already holds data written by the node quorum.

## Consensus

- Oracle contract admin is a **multisig** with all node public keys as co-signers and **>50% threshold**
- Each node independently computes prices with deterministic algorithms
- Nodes sign update transactions and share via WebSocket
- If a node quotes a different price, its tx hash won't match the majority and won't land on-chain
- Stellar's ledger security provides fault tolerance without a separate chain

## Data sources

| Source type | How nodes fetch |
|-------------|-----------------|
| Stellar on-chain assets | Trades from Stellar Classic DEX, liquidity pools, Soroban protocols via RPC |
| External assets | CEX/DEX APIs, forex venues, aggregators — nodes must agree on external data |

## Price encoding

- All feeds in one oracle share a **base asset** (`base()`) and **decimals** (`decimals()`)
- Stored price: `i128` where last N digits are fractional → `actual = price / 10^decimals`
- Live Pulse oracles commonly use **14** decimals
- Timestamps normalized: `floor(unix_now() / resolution) * resolution`
- Default **resolution**: 300 seconds (5 minutes)

## Pulse vs Beam

| | Pulse | Beam |
|---|-------|------|
| Update interval | 5 minutes (uniform) | Configurable, faster |
| Oracle charge for a price read | Free | Covered during the prepaid access period |
| Access model | Public | `track` burns the sponsor's XRF for the consumer's selected assets |
| Read signature | `lastprice(asset)` | `lastprice(caller, asset)` |
| Sponsorship | `extend_asset_ttl(sponsor, asset, amount)` on the current contract | `track(sponsor, consumer, assets, amount)` |

Both expose price queries, feed metadata, `fee_config()`, and `expires(asset)`. Beam also exposes `tracked_until(consumer, assets)` for the consumer's per-asset access expirations.

## History and TTL

- Published historical prices are immutable while retained. Older records in Soroban temporary storage can be evicted. Query `history_retention_period()` for the guaranteed history window, typically about 24 hours. [How Reflector works](https://reflector.network/docs/how-it-works)
- `expires(asset)` describes the asset feed's sponsorship expiration. Extending it funds continued publication. Use the returned quote's timestamp to judge freshness and the history window to plan lookbacks.

## Flare (subscriptions)

Separate from on-chain Pulse/Beam reads. Flare pushes **webhook notifications** when:

- Price moves beyond a threshold (in ‰), or
- Heartbeat interval elapses

Nodes sign each delivered update, which includes a batch root. See [Flare webhook verification](flare-dao.md#webhook-verification).

## Asset type

```rust
pub enum Asset {
    Stellar(Address), // SAC or classic-derived contract address
    Other(Symbol),    // External ticker: BTC, CHF, etc.
}
```

JS equivalent via `buildAsset()`:

```typescript
buildAsset("BTC")       // { tag: "Other", values: ["BTC"] }
buildAsset("CBLL…CIZA") // { tag: "Stellar", values: ["CBLL…CIZA"] }
```

**Pubnet DEX Pulse** keys most Stellar assets by **contract address**, not ticker. Always call `assets()` and match the exact `Asset` the oracle stores.

## Consumer safeguards

- A returned quote can be stale. Use its asset-specific timestamp, in seconds. Accept a positive price only when `timestamp <= ledger_time` and its age fits the operation's maximum. A fresh contract-wide `last_timestamp()` can coexist with an old quote for one asset.
- For liquidation, minting, or other critical decisions, consider independent oracle providers and define how the protocol responds to disagreement or an outage.
- Choose an averaging window appropriate to the market. For thinly traded assets, check the timestamp coverage. A sharp deviation from a stablecoin's peg can warrant pausing the action.
- If the protocol may change providers or aggregation rules, a proxy oracle can expose a stable interface to its consumers. [Reflector developer best practices](https://reflector.network/docs)

## Diagram

```
External APIs / Stellar DEX
         │
    Reflector nodes (P2P consensus)
         │
    Oracle contract (Pulse / Beam)
         │
    Consumer contract / dapp (simulate or invoke)
```
