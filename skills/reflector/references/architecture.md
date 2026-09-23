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
| Read cost | Free | XRF burned per invocation |
| Access model | Public; TTL must be sponsored | Consumer contract must `track` assets |
| Read signature | `lastprice(asset)` | `lastprice(caller, asset)` |
| TTL | `extend_asset_ttl(sponsor, asset)` | `track(sponsor, consumer, assets, amount)` |

Both expose: `price`, `lastprice`, `prices`, `assets`, `decimals`, `resolution`, `history_retention_period`, `last_timestamp`, `version`, `admin`, `extend_asset_ttl`, `expires`.

## History and TTL

- Price data is written to contract storage with a **retention period** (`history_retention_period()`, often ~24h)
- Entries can be **archived** (Soroban TTL). Feeds stop returning data when expired
- Pulse: anyone can pay XRF to extend a public feed's TTL
- Consumers should call `expires(asset)` to check feed health

## Flare (subscriptions)

Separate from on-chain Pulse/Beam reads. Flare pushes **webhook notifications** when:

- Price moves beyond a threshold (in ‰), or
- Heartbeat interval elapses

Includes on-chain proof. See [flare-dao.md](flare-dao.md).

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

## Staleness

`lastprice` / `lastPrice` returns `None` / `undefined` when the record is missing or considered stale by the contract. Consumer logic must:

1. Handle absent quotes (revert or skip action)
2. Compare `timestamp` to `env.ledger().timestamp()` (Rust) or current ledger time (off-chain)
3. Define a max age (e.g. `resolution * 2`) for safety-critical ops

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
