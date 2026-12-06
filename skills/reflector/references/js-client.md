# JavaScript / TypeScript client

Package: [`@reflector/contract-client`](https://github.com/reflector-network/contract-client-js)

```bash
npm install @reflector/contract-client @stellar/stellar-sdk
```

Peer: `@stellar/stellar-sdk` >= 17.

## Clients

| Class | Purpose | `contractId` |
|-------|---------|--------------|
| `PulseClient` | Public 5-min oracles, free reads | **Required** |
| `BeamClient` | Prepaid faster oracles | **Required** |
| `FlareClient` | Price subscriptions / webhooks | Optional (defaults to mainnet) |
| `DaoClient` | Governance ballots | Optional (defaults to mainnet) |

## Pulse — read-only (no signing)

Reads simulate via Soroban RPC. No wallet signature needed.

```typescript
import { PulseClient } from "@reflector/contract-client";
import { Networks } from "@stellar/stellar-sdk";

const client = new PulseClient({
  publicKey: process.env.REFLECTOR_PUBLIC_KEY!, // source on simulated tx
  rpcUrl: process.env.REFLECTOR_RPC_URL!,
  contractId: process.env.REFLECTOR_PULSE_CONTRACT_ID!,
  networkPassphrase:
    process.env.REFLECTOR_NETWORK_PASSPHRASE ?? Networks.PUBLIC,
});

const [decimals, base, assets, resolution, lastTs] = await Promise.all([
  client.decimals(),
  client.base(),
  client.assets(),
  client.resolution(),
  client.lastTimestamp(),
]);

const data = await client.lastPrice("BTC");
// Handle undefined, then compare data.timestamp (bigint seconds) with ledger time.
```

### Environment variables

```env
REFLECTOR_PUBLIC_KEY=G…          # any valid account; not signed for reads
REFLECTOR_RPC_URL=https://…      # Soroban RPC for target network
REFLECTOR_PULSE_CONTRACT_ID=C…   # from deployments.md
REFLECTOR_NETWORK_PASSPHRASE=Public Global Stellar Network ; September 2015
```

### Reference implementation

[reflector-market-board](https://github.com/Bran18/reflector-market-board) — Next.js Server Components calling `PulseClient.lastPrice()` with asset registry matching.

## Assets

```typescript
import { buildAsset } from "@reflector/contract-client";

buildAsset("BTC");        // { tag: "Other", values: ["BTC"] }
buildAsset("CBLL…CIZA");  // { tag: "Stellar", values: ["CBLL…CIZA"] }
```

Methods accepting assets also take plain strings — valid C-address → Stellar, else → Other.

**Pubnet DEX Pulse:** match `assets()` entries by contract address, not display ticker. See `findOracleAsset()` pattern in reflector-market-board `lib/reflector/assets.ts`.

## Price formatting

Prices are `bigint`. Do not use `Number(price)` for 14-decimal values.

```typescript
function formatPrice(value: bigint, decimals: number): string {
  const scale = BigInt(10) ** BigInt(decimals);
  const whole = value / scale;
  const fraction = value % scale;
  const fracStr = decimals === 0
    ? ""
    : `.${fraction.toString().padStart(decimals, "0").replace(/0+$/, "")}`;
  return `${whole}${fracStr}`;
}
```

## Read API (Pulse / Beam)

| Method | Description |
|--------|-------------|
| `lastPrice(asset[, caller])` | Latest available quote or `undefined`. Check the returned timestamp. |
| `price(asset, timestamp[, caller])` | Price at timestamp (seconds) |
| `prices(asset, records[, caller])` | Last N records (max 20) |
| `base()` | Base asset |
| `decimals()` | Price decimal places |
| `resolution()` | Feed interval (seconds) |
| `assets()` | All quoted assets |
| `lastTimestamp()` | Last update (seconds) |
| `historyRetentionPeriod()` | Retention (seconds) |
| `expires(asset)` | Feed expiration (seconds) |
| `feeConfig()` | Fee token address and daily rate when configured |

On Beam, the optional `caller` applies to the three price queries and defaults to `publicKey`. Metadata reads use the same arguments as Pulse.

### Pulse sponsorship

`estimateRetentionCost(period)` takes seconds as a `bigint` and returns a `[feeToken, amount]` tuple. On a client configured for writes, pass the estimated amount in the fee token's smallest units. The result is the asset's new expiration in Unix seconds. Match the client to the [deployment's contract spec](rust-consumer.md#setup). [Official SDK types](https://github.com/reflector-network/contract-client-js/blob/master/src/index.d.ts)

```typescript
const [feeToken, amount] = await pulse.estimateRetentionCost(86_400n);
if (feeToken !== expectedFeeToken || amount > sponsorBudget) {
  throw new Error("Pulse sponsorship quote exceeds budget or uses an unexpected token");
}
const expiresAt = await pulse.extendAssetTtl(sponsor, asset, amount);
```

## Writes

Provide `signTransaction`:

```typescript
const client = new PulseClient({
  publicKey,
  rpcUrl,
  contractId,
  signTransaction: async (xdr) => {
    const signed = await wallet.signTransaction(xdr);
    return { signedTxXdr: signed };
  },
});
```

## Timestamps

Public API (`lastTimestamp`, `PriceData.timestamp`, `expires`, etc.) uses **seconds**.

Internal node/admin methods use milliseconds — do not mix them in consumer code.

## Errors

Simulation failures throw:

```
Error('Contract simulation error: #<code>')
```

with `error.events` attached. Map contract errors (e.g. `AssetMissing = 2`) from the Rust `Error` enum.

## Server vs client components

- **Server-side reads** (Next.js RSC, scripts): ideal for Pulse — no wallet in browser
- **Browser writes** (extend TTL, Beam track): need Freighter / Wallets Kit via `signTransaction`

Mark server-only modules (`import "server-only"`) when env vars must not leak to the client bundle.

## Beam quick pattern

```typescript
import { BeamClient } from "@reflector/contract-client";

const beam = new BeamClient({
  publicKey: sponsor, // signs the purchase
  rpcUrl,
  contractId: BEAM_ORACLE_ID,
  signTransaction,
});

// Purchase access for this consumer. The sponsor pays once for this period.
const expirations = await beam.track(sponsor, consumerAddress, ["BTC"], amount);
const access = await beam.trackedUntil(consumerAddress, ["BTC"]);
const price = await beam.lastPrice("BTC", consumerAddress);
```

Each expiration corresponds to the asset at the same index. `trackedUntil` returns `0n` for an untracked non-base asset. On-chain price reads require the caller's authorization and active access for that asset. [Beam contract](https://github.com/reflector-network/reflector-contract/blob/master/beam-contract/src/lib.rs)

See [flare-dao.md](flare-dao.md) for Flare and DAO clients.
