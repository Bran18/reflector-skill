# Rust consumer contracts

Integrate Reflector from a Soroban contract by copying the official `#[contractclient]` trait from [reflector-contract](https://github.com/reflector-network/reflector-contract#usage) into your project.

## Setup

1. Add `reflector_pulse.rs` or `reflector_beam.rs` with the trait + `Asset`, `PriceData`, `Error` types
2. Import the generated client: `ReflectorPulseClient` or `ReflectorBeamClient`
3. Pass the oracle contract address at runtime or as a constant (verify on [deployments.md](deployments.md))

## Pulse — read latest price

```rust
use soroban_sdk::{contract, contractimpl, Address, Env, Symbol};

use crate::reflector_pulse::{
    Asset as ReflectorAsset, ReflectorPulseClient,
};

#[contract]
pub struct MyContract;

#[contractimpl]
impl MyContract {
    pub fn get_btc_price(e: Env, oracle: Address) -> Option<i128> {
        let client = ReflectorPulseClient::new(&e, &oracle);
        let asset = ReflectorAsset::Other(Symbol::new(&e, "BTC"));

        let quote = client.lastprice(&asset)?;
        let decimals = client.decimals();

        // Validate staleness before using in critical logic
        let max_age = client.resolution() as u64 * 2;
        let now = e.ledger().timestamp();
        if now.saturating_sub(quote.timestamp) > max_age {
            return None;
        }

        Some(quote.price) // divide by 10^decimals for human amount
    }
}
```

## Pulse — historical / TWAP

```rust
let records = client.prices(&asset, &5); // up to 20 records
if let Some(recent) = records {
    let mut sum: i128 = 0;
    for r in recent.iter() {
        sum += r.price;
    }
    let twap = sum / (recent.len() as i128);
}
```

## Pulse — Stellar on-chain asset

```rust
let usdc_sac = Address::from_str(
    &e,
    "GA5ZSEJYB37JRC5AVCIA5MOP4RHTM335X2KGX3IHOJAPP5RE34K4KZVN", // use actual SAC C… address
);
let asset = ReflectorAsset::Stellar(usdc_sac);
```

For Pubnet DEX Pulse, resolve the SAC contract ID (not issuer G-address) and match what `assets()` returns.

## Beam — reads require caller + XRF auth

Beam `lastprice` takes `caller: Address` (the consuming contract). XRF is burned from the caller's authorized balance.

```rust
use soroban_sdk::{
    auth::{ContractContext, InvokerContractAuthEntry, SubContractInvocation},
    symbol_short, Address, Env, Vec,
};

// Before invoking Beam read methods:
fn authorize_beam_spend(
    e: &Env,
    beam: &ReflectorBeamClient,
    xrf: Address, // XRF SAC from deployments.md
    periods: u32,
) {
    let cost = beam.estimate_cost(&periods);
    let invocation = InvokerContractAuthEntry::Contract(SubContractInvocation {
        context: ContractContext {
            contract: xrf,
            fn_name: symbol_short!("burn"),
            args: Vec::from_array(
                e,
                [
                    e.current_contract_address().to_val(),
                    cost.into_val(e),
                ],
            ),
        },
        sub_invocations: Vec::new(e),
    });
    e.authorize_as_current_contract(Vec::from_array(e, [invocation]));
}

// Then (pass XRF address from deployments.md):
authorize_beam_spend(&e, &beam_client, xrf_address, 1);
let quote = beam_client.lastprice(
    &e.current_contract_address(),
    &asset,
);
```

Consumer must have active `track` subscription on the Beam oracle for the asset. Check `tracked_until(consumer, assets)`.

## Safe math

```rust
// Convert token amount to base value — check overflow
let value = asset_amount
    .checked_mul(quote.price)?
    .checked_div(10i128.pow(decimals))?;
```

Never use unchecked arithmetic for collateral, liquidation, or mint amounts.

## Interface summary (Pulse)

| Method | Returns |
|--------|---------|
| `base()` | Base `Asset` |
| `assets()` | `Vec<Asset>` |
| `decimals()` | `u32` |
| `lastprice(asset)` | `Option<PriceData>` |
| `price(asset, timestamp)` | `Option<PriceData>` |
| `prices(asset, records)` | `Option<Vec<PriceData>>` |
| `resolution()` | `u32` (seconds) |
| `history_retention_period()` | `Option<u64>` |
| `last_timestamp()` | `u64` |
| `expires(asset)` | `Option<u64>` |
| `extend_asset_ttl(sponsor, asset)` | extends feed (write) |

Beam adds `caller` to read methods and `estimate_cost(periods)`.

## Testing

- Mock the oracle client in unit tests with `soroban-sdk` testutils
- Integration: deploy against testnet Pulse IDs from [deployments.md](deployments.md)
- Simulate staleness by passing old timestamps in mocks

## Do not

- `.unwrap()` on `lastprice` in production paths
- Hardcode `decimals` without verifying once per oracle instance
- Use issuer G-addresses where the oracle expects SAC C-addresses
- Mix mainnet contract IDs on testnet
