# DeFi integration patterns

These three consumer-side examples use the [Pulse client](rust-consumer.md#setup). Each function returns `None` when inputs or arithmetic prevent a decision. The caller should skip the dependent action in that case. [Official examples](https://reflector.network/docs/examples)

## Shared price checks

Use a protocol-defined maximum age in seconds. Keep the oracle address, accepted assets, token precisions, and thresholds in trusted protocol configuration. Get balances, debt, and ledger time from the protocol when invoking these helpers.

```rust
use crate::reflector::{Asset as ReflectorAsset, ReflectorClient};
use soroban_sdk::{contracttype, Env, Vec};

fn fresh_price(
    client: &ReflectorClient,
    asset: &ReflectorAsset,
    now: u64,
    max_age: u64,
) -> Option<i128> {
    let quote = client.lastprice(asset)?;
    let age = now.checked_sub(quote.timestamp)?;
    (quote.price > 0 && age <= max_age).then_some(quote.price)
}
```

## Forced position liquidation

This example uses a **maximum loan-to-value ratio**, in basis points. A position breaches the limit when debt exceeds collateral value multiplied by that ratio. Equality is in bounds for this example. With collateral worth 100 and an 80% limit, debt of 90 triggers liquidation and debt of 80 does not. [Reflector liquidation example](https://reflector.network/docs/examples/forced-liquidation)

Supply the debt value in the oracle's base currency, scaled by `10^client.decimals()`. If the debt is denominated in another asset, first value it using a fresh quote and its token precision. The comparison below preserves the collateral's fractional value until after the decision.

```rust
fn check_liquidation(
    client: &ReflectorClient,
    collateral: &ReflectorAsset,
    collateral_amount: i128,        // smallest collateral token units
    collateral_decimals: u32,       // token decimals
    debt_value: i128,               // base currency at oracle precision
    max_ltv_bps: u32,
    now: u64,
    max_age: u64,
) -> Option<bool> {
    if collateral_amount < 0 || debt_value < 0 || !(1..=10_000).contains(&max_ltv_bps) {
        return None;
    }
    let price = fresh_price(client, collateral, now, max_age)?;
    let token_scale = 10_i128.checked_pow(collateral_decimals)?;
    let debt_side = debt_value.checked_mul(token_scale)?.checked_mul(10_000)?;
    let limit_side = collateral_amount.checked_mul(price)?.checked_mul(i128::from(max_ltv_bps))?;
    Some(debt_side > limit_side)
}
```

Choose an intermediate width that supports the protocol's maximum balances and prices. This example stops on `i128` overflow.

## Algorithmic stablecoin peg maintenance

The example averages five consecutive, equally spaced prices for the reference asset. Read the market price separately and validate its source, freshness, base currency, and oracle precision before calling. A 10-basis-point threshold allows a 0.1% move in either direction. [Reflector stablecoin example](https://reflector.network/docs/examples/algo-stablecoin)

```rust
#[derive(Debug, PartialEq)]
enum PegAction {
    MintAndSell,
    BuyAndBurn,
    NoOp,
}

fn maintain_peg(
    client: &ReflectorClient,
    reference: &ReflectorAsset,
    market_price: i128,
    threshold_bps: u32,
    now: u64,
    max_age: u64,
) -> Option<PegAction> {
    const COUNT: u32 = 5;
    let interval = u64::from(client.resolution());
    if interval == 0 || market_price <= 0 || threshold_bps > 10_000 {
        return None;
    }
    let history = client.prices(reference, &COUNT)?;
    let latest = history.first()?.timestamp;
    if now.checked_sub(latest)? > max_age {
        return None;
    }
    let mut sum = 0_i128;
    for offset in 0..COUNT {
        let record = history.get(offset)?;
        let expected = latest.checked_sub(u64::from(offset) * interval)?;
        if record.price <= 0 || record.timestamp != expected {
            return None;
        }
        sum = sum.checked_add(record.price)?;
    }

    // Compare against the exact mean without rounding it to a whole price unit.
    let market_sum = market_price.checked_mul(i128::from(COUNT))?;
    let deviation = market_sum.checked_sub(sum)?.checked_mul(10_000)?;
    let band = sum.checked_mul(i128::from(threshold_bps))?;
    Some(if deviation > band {
        PegAction::MintAndSell
    } else if deviation < -band {
        PegAction::BuyAndBurn
    } else {
        PegAction::NoOp
    })
}
```

## Portfolio rebalancing

Compute one signed base-value adjustment per original position, in input order. Positive means buy, negative means sell, and zero means hold. If any position lacks a usable quote, return `None` for the whole plan. This example targets equal weights. [Reflector portfolio example](https://reflector.network/docs/examples/portfolio-rebalancing)

```rust
#[contracttype]
#[derive(Clone)]
pub struct PortfolioPosition {
    pub asset: ReflectorAsset,
    pub amount: i128,
    pub token_decimals: u32,
}

fn compute_rebalance_trades(
    e: &Env,
    client: &ReflectorClient,
    portfolio: &Vec<PortfolioPosition>,
    max_age: u64,
) -> Option<Vec<i128>> {
    let now = e.ledger().timestamp();
    let mut values = Vec::new(e);
    let mut total = 0_i128;
    for position in portfolio.iter() {
        if position.amount < 0 {
            return None;
        }
        let price = fresh_price(client, &position.asset, now, max_age)?;
        let token_scale = 10_i128.checked_pow(position.token_decimals)?;
        let value = position.amount.checked_mul(price)? / token_scale;
        values.push_back(value);
        total = total.checked_add(value)?;
    }

    let mut deltas = Vec::new(e);
    let count = i128::from(values.len());
    if count == 0 {
        return Some(deltas);
    }
    let target = total / count;
    let remainder = total % count;
    for (index, value) in values.iter().enumerate() {
        // Distribute the remaining smallest base units so the deltas sum to zero.
        let extra = i128::from((index as i128) < remainder);
        deltas.push_back(target + extra - value);
    }
    Some(deltas)
}
```

Each value is rounded down to the oracle's precision after adjusting for that token's decimals. Convert the resulting base-value deltas into token quantities and apply the protocol's execution limits before submitting trades.
