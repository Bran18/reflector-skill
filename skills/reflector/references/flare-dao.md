# Flare subscriptions and DAO governance

Load this file only when the task involves off-chain price alerts (Flare) or cluster governance (DAO). Normal feed consumption uses Pulse or Beam — see [architecture.md](architecture.md).

## Flare — price subscriptions

Flare sends **webhook POST notifications** when a subscribed price pair moves beyond a threshold or on a heartbeat interval. Includes on-chain proof.

```typescript
import { FlareClient } from "@reflector/contract-client";

const flare = new FlareClient({ publicKey, rpcUrl, signTransaction });

const sub = await flare.createSubscription({
  base: { source: "pubnet", asset: "USDC" },
  quote: { source: "exchanges", asset: "BTC" },
  threshold: 10,           // price move in ‰ (1–10,000)
  heartbeat: 60,           // minutes (5–240)
  webhook: "https://example.com/reflector-hook",
  initialBalance: 500_0000000n, // XRF to burn (7-decimal Stellar precision)
});
```

### Limits

- `threshold`: 1–10,000 ‰
- `heartbeat`: 5–240 minutes
- Webhook URL is **encrypted** with Reflector's public key before storage — `FlareSubscription.webhook` always reads `[encrypted]`

### Available tickers

```typescript
await flare.getAvailableReflectorTickers("pubnet");    // live Stellar markets
await flare.getAvailableReflectorTickers("exchanges"); // external markets
```

### Subscription lifecycle

| Method | Purpose |
|--------|---------|
| `createSubscription(params)` | Create; returns `FlareSubscription` |
| `getSubscription(id)` | Fetch by ID |
| `deposit(id, amount, from)` | Top up balance |
| `cancel(id)` | Cancel; reimburse owner |
| `getRetentionFee(id)` | Daily retention for subscription |
| `getFee()` | Base daily fee |
| `getToken()` | XRF contract address |

### Webhook payload

```json
{
  "update": {
    "contract": "C…",
    "events": 1,
    "event": {
      "subscription": "34",
      "base": { "source": "pubnet", "asset": "USDC" },
      "quote": { "source": "exchanges", "asset": "BTC" },
      "decimals": 14,
      "price": "7960130373203550023",
      "prevPrice": "7960130373203550023",
      "timestamp": 1788576000000
    },
    "root": "…"
  },
  "signature": "…",
  "verifier": "…"
}
```

- `price` / `prevPrice`: integers scaled by `10^decimals`
- `signature`: produced by `verifier` node key over `root` — verify before trusting
- `timestamp` in event: **milliseconds**

### Webhook handler checklist

1. Verify signature against Reflector verifier key
2. Parse prices with `decimals` (bigint, not float)
3. Idempotency — nodes may retry; dedupe by `root` or event hash
4. HTTPS endpoint only; respond quickly (async processing)

### Encryption helpers

```typescript
import {
  encrypt,
  decrypt,
  generateRSAKeyPair,
  importRSAKey,
} from "@reflector/contract-client/encryption";
```

AES-GCM per message; RSA-OAEP wraps the AES key (first 256 bytes of ciphertext).

---

## DAO — cluster governance

`DaoClient` manages ballots and XRF distribution for cluster operators.

```typescript
import {
  BallotCategory,
  BallotStatus,
  DaoClient,
} from "@reflector/contract-client";

const dao = new DaoClient({ publicKey, rpcUrl, signTransaction });

const id = await dao.createBallot({
  category: BallotCategory.AddNode,
  title: "Add node operated by Example Inc",
  description: "https://example.com/proposal",
  initiator: publicKey,
});

const ballot = await dao.fetchBallot(id);
if (ballot.status === BallotStatus.Draft) {
  // voting open
}
```

### Ballot categories

| Enum | Value |
|------|-------|
| `AddNode` | 0 |
| `AddPriceFeed` | 1 |
| `AddAsset` | 2 |
| `General` | 3 |

### Ballot statuses

| Enum | Value |
|------|-------|
| `Draft` | 0 |
| `Accepted` | 1 |
| `Rejected` | 2 |
| `Retracted` | 3 |

### Voting and rewards

| Method | Purpose |
|--------|---------|
| `createBallot(params)` | Propose (requires deposit) |
| `fetchBallot(id)` | Read ballot |
| `vote(id, accepted)` | Record outcome (quorum majority) |
| `retractBallot(id)` | Creator retracts; refund deposit |
| `available(claimant)` | Tokens available to claim |
| `claim(claimant, to, amount)` | Claim operator rewards |

### Setting deposits

Contract expects a `Map` keyed by category:

```typescript
await dao.setDeposit(
  new Map([
    [BallotCategory.AddNode, 10000000000n],
    [BallotCategory.AddPriceFeed, 10000000000n],
    [BallotCategory.AddAsset, 5000000000n],
    [BallotCategory.General, 1000000000n],
  ]),
);
```

## XRF token

Mainnet SAC address: see [deployments.md](deployments.md) (verify live).

Used for: Beam read fees, Flare subscriptions, Pulse TTL extension, DAO ballot deposits. Spent XRF is burned.
