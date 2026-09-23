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
// undefined if stale/missing — handle explicitly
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
| `lastPrice(asset[, caller])` | Latest price; `undefined` if stale |
| `price(asset, timestamp[, caller])` | Price at timestamp (seconds) |
| `prices(asset, records[, caller])` | Last N records (max 20) |
| `base()` | Base asset |
| `decimals()` | Price decimal places |
| `resolution()` | Feed interval (seconds) |
| `assets()` | All quoted assets |
| `lastTimestamp()` | Last update (seconds) |
| `historyRetentionPeriod()` | Retention (seconds) |
| `expires(asset)` | Feed expiration (seconds) |

Beam: every read needs `caller` (defaults to `publicKey`). Requires `signTransaction` for writes and tracked access.

Pulse-specific: `estimateRetentionCost(period)`, `extendAssetTtl(sponsor, asset, amount)` (write).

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
  publicKey: consumerContractAdmin, // or invoking account
  rpcUrl,
  contractId: BEAM_ORACLE_ID,
  signTransaction,
});

// Consumer contract must be tracked on the Beam oracle first
await beam.track(sponsor, consumerAddress, ["BTC"], amount);
const price = await beam.lastPrice("BTC", consumerAddress);
```

See [flare-dao.md](flare-dao.md) for Flare and DAO clients.
