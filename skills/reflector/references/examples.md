# DeFi integration patterns

Patterns from [Reflector docs examples](https://reflector.network/docs/examples). Official snippets omit staleness checks and safe math — apply the hard rules from SKILL.md.

## Shared prerequisites

```rust
// Pseudotype — use ReflectorPulseClient from your copied trait
let oracle = ReflectorPulseClient::new(&e, &reflector_contract_id);
let decimals = oracle.decimals();
let resolution = oracle.resolution();
```

Before any safety-critical action:

1. `lastprice` / `prices` returned `Some`
2. `timestamp` within `resolution * N` of ledger time
3. Arithmetic uses checked ops and correct `10^decimals` scaling

---

## Forced position liquidation

**Use case:** Lending/borrowing — liquidate undercollateralized positions.

**Docs:** https://reflector.network/docs/examples/forced-liquidation

```rust
pub fn check_liquidation(
    e: Env,
    oracle: Address,
    collateral_asset: ReflectorAsset,
    debt_value: i128,
    collateral_amount: i128,
    liquidation_threshold_bps: i128, // e.g. 8000 = 80% LTV
) -> bool {
    let client = ReflectorPulseClient::new(&e, &oracle);
    let quote = client.lastprice(&collateral_asset);
    let Some(price_data) = quote else {
        return false; // no price — do not liquidate
    };

    let now = e.ledger().timestamp();
    if now.saturating_sub(price_data.timestamp) > client.resolution() as u64 * 2 {
        return false; // stale — do not liquidate
    }

    let decimals = client.decimals();
    let scale = 10i128.pow(decimals);
    let collateral_value = collateral_amount
        .checked_mul(price_data.price)
        .and_then(|v| v.checked_div(scale))
        .unwrap_or(0);

    // Liquidate if collateral value < required threshold
    let required = debt_value
        .checked_mul(liquidation_threshold_bps)
        .and_then(|v| v.checked_div(10_000))
        .unwrap_or(i128::MAX);

    collateral_value < required
}
```

**Key points:**

- Never liquidate on missing or stale oracle data
- Collateral and debt must share a common unit (usually base asset of oracle)
- Consider oracle manipulation: use TWAP for large positions

---

## Algorithmic stablecoin peg maintenance

**Use case:** Mint/burn stablecoin when market price diverges from peg.

**Docs:** https://reflector.network/docs/examples/algo-stablecoin

Official pattern averages recent records (consumer-side TWAP):

```rust
pub fn maintain_peg(
    e: Env,
    oracle: Address,
    reference_ticker: Symbol,
    current_market_price: i128,
    peg_threshold_bps: i128, // e.g. 10 = 0.1%
) -> PegAction {
    let client = ReflectorPulseClient::new(&e, &oracle);
    let coin = ReflectorAsset::Other(reference_ticker);

    let recent = client.prices(&coin, &5);
    let Some(records) = recent else {
        return PegAction::NoOp;
    };
    if records.is_empty() {
        return PegAction::NoOp;
    }

    let mut sum: i128 = 0;
    for record in records.iter() {
        sum = sum.checked_add(record.price).unwrap_or(return PegAction::NoOp);
    }
    let reference_price = sum / (records.len() as i128);

    let threshold = reference_price
        .checked_mul(peg_threshold_bps)
        .and_then(|v| v.checked_div(10_000))
        .unwrap_or(0);

    if current_market_price > reference_price + threshold {
        PegAction::MintAndSell
    } else if current_market_price < reference_price - threshold {
        PegAction::BuyAndBurn
    } else {
        PegAction::NoOp
    }
}

pub enum PegAction {
    MintAndSell,
    BuyAndBurn,
    NoOp,
}
```

**Key points:**

- TWAP smooths single-tick manipulation; tune `records` count and threshold
- `current_market_price` must come from the same decimals/base as oracle
- Add cooldown periods to prevent oscillation

---

## Portfolio rebalancing

**Use case:** Adjust on-chain portfolio weights toward equal (or target) allocation.

**Docs:** https://reflector.network/docs/examples/portfolio-rebalancing

```rust
pub struct PortfolioPosition {
    pub asset: ReflectorAsset,
    pub amount: i128, // token units (7 decimals for typical Stellar tokens)
}

pub fn compute_rebalance_trades(
    e: Env,
    oracle: Address,
    portfolio: soroban_sdk::Vec<PortfolioPosition>,
) -> soroban_sdk::Vec<RebalanceTrade> {
    let client = ReflectorPulseClient::new(&e, &oracle);
    let decimals = client.decimals();
    let scale = 10i128.pow(decimals);
    let n = portfolio.len();
    if n == 0 {
        return soroban_sdk::Vec::new(&e);
    }

    let mut values: soroban_sdk::Vec<i128> = soroban_sdk::Vec::new(&e);
    let mut total: i128 = 0;

    for i in 0..n {
        let pos = portfolio.get(i).unwrap();
        let quote = client.lastprice(&pos.asset);
        let Some(price_data) = quote else {
            continue; // skip unpriced assets
        };
        let value = pos.amount
            .checked_mul(price_data.price)
            .and_then(|v| v.checked_div(scale))
            .unwrap_or(0);
        values.push_back(value);
        total = total.checked_add(value).unwrap_or(total);
    }

    let target = total / (n as i128);
    let mut trades = soroban_sdk::Vec::new(&e);

    for i in 0..values.len() {
        let value = values.get(i).unwrap();
        if value > target {
            trades.push_back(RebalanceTrade::Sell { index: i, excess: value - target });
        } else if value < target {
            trades.push_back(RebalanceTrade::Buy { index: i, deficit: target - value });
        }
    }
    trades
}

pub enum RebalanceTrade {
    Sell { index: u32, excess: i128 },
    Buy { index: u32, deficit: i128 },
}
```

**Key points:**

- Normalize all positions to base-asset value via oracle
- Token `amount` precision (often 7) differs from oracle `decimals` (often 14)
- Execute trades on-chain separately — this pattern only computes deltas
- Rebalance on schedule, not every block, to save fees

---

## Choosing a pattern

| Pattern | Oracle method | Manipulation resistance |
|---------|---------------|-------------------------|
| Liquidation | `lastprice` | Add staleness gate; consider TWAP for large positions |
| Peg maintenance | `prices(n)` TWAP | Threshold + cooldown |
| Rebalancing | `lastprice` per asset | Batch on interval; skip missing feeds |
