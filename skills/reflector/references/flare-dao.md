# Flare subscriptions and DAO governance

Load this file only when the task involves off-chain price alerts (Flare) or cluster governance (DAO). Normal feed consumption uses Pulse or Beam — see [architecture.md](architecture.md).

## Flare — price subscriptions

Flare nodes send signed webhook POST notifications when a subscribed price pair moves beyond a threshold or its heartbeat interval elapses.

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
import { getAvailableReflectorTickers } from "@reflector/contract-client";

await getAvailableReflectorTickers("pubnet");    // live Stellar markets
await getAvailableReflectorTickers("exchanges"); // external markets
```

Import the helper directly from the package. [SDK implementation](https://github.com/reflector-network/contract-client-js/blob/master/src/flare/flare-tickers.js)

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
    "events": ["<base64 event hash>"],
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

`events` contains the ordered event hashes for the batch. The batch shares one `root`. The event timestamp is in **milliseconds**. Keep both prices as integer strings until the signature has been verified.

### Webhook verification

1. Match `update.contract` and `update.event.subscription` to the expected contract and subscription. Check that `verifier` belongs to the trusted Reflector cluster for that deployment.
2. Use the node's serialization of the **entire received `update` object**, including `contract`, `events`, `event`, and `root`. The signed bytes are UTF-8 encoded `JSON.stringify(sortObjectKeys(update))`, using Reflector's `sortObjectKeys` from `@reflector/reflector-shared`. Verify the base64-decoded signature with the verifier's Stellar public key. [Official sender](https://github.com/reflector-network/reflector-node/blob/5ba2358604018461bd6e572ec0ad8969c247b0eb/src/domain/runners/subscriptions-runner.js#L195) · [Reference verifier](https://github.com/reflector-network/reflector-node/blob/5ba2358604018461bd6e572ec0ad8969c247b0eb/tests/e2e/lib/subscription.js#L80)
3. Deduplicate verified deliveries per event. For example, persist a unique key consisting of the contract ID and the hash of the canonical event. Multiple nodes can deliver the same event, and different subscriptions can share a batch root. Parse `price` and `prevPrice` with `BigInt` and apply `decimals` before acting. [Event hashing and batching](https://github.com/reflector-network/reflector-node/blob/5ba2358604018461bd6e572ec0ad8969c247b0eb/src/domain/subscriptions/subscriptions-processor.js#L51)

Use an HTTPS endpoint and acknowledge delivery once the verified event is durably queued.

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

XRF funds Beam access purchases, Flare subscription balances, Pulse feed extensions, and DAO ballot deposits.
