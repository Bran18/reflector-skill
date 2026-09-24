# Rust consumer contracts

Integrate Reflector from a Soroban contract by copying the official `#[contractclient]` trait from [reflector-contract](https://github.com/reflector-network/reflector-contract#usage) or the [docs interface](https://reflector.network/docs/interface) into your project.

## Setup

1. Add `reflector.rs` (docs name) or `reflector_pulse.rs` with the trait + `Asset`, `PriceData`, `Error` types
2. Import the generated client — docs use **`ReflectorClient`**; the contract repo uses **`ReflectorPulseClient`**. Same interface, different `name` in `#[contractclient(name = "...")]`. Pick one name and stay consistent.
3. Pass the oracle contract address at runtime or as a constant (verify on [deployments.md](deployments.md))

### Public Pulse trait (from docs — save as `reflector.rs`)

```rust
#[soroban_sdk::contractclient(name = "ReflectorClient")]
pub trait Contract {
    fn base() -> Asset;
    fn assets() -> Vec<Asset>;
    fn decimals() -> u32;
    fn price(asset: Asset, timestamp: u64) -> Option<PriceData>;
    fn lastprice(asset: Asset) -> Option<PriceData>;
    fn prices(asset: Asset, records: u32) -> Option<Vec<PriceData>>;
    fn resolution() -> u32;
    fn history_retention_period() -> Option<u64>;
    fn last_timestamp() -> u64;
    fn version() -> u32;
    fn extend_asset_ttl(sponsor: Address, asset: Asset);
    fn expires(asset: Asset) -> Option<u64>;
}
```

Plus `Asset`, `PriceData`, and `Error` enums from the same docs page. Unused methods can be removed from the trait.

## Pulse — read latest price

```rust
use soroban_sdk::{contract, contractimpl, Address, Env, Symbol};

use crate::reflector::{Asset as ReflectorAsset, ReflectorClient};

#[contract]
pub struct MyContract;

#[contractimpl]
impl MyContract {
    pub fn get_btc_price(e: Env) -> Option<i128> {
        // Mainnet CEX/DEX oracle — see deployments.md for testnet ID
        let oracle = Address::from_str(
            &e,
            "CAFJZQWSED6YAWZU3GWRTOCNPPCGBN32L7QV43XX5LZLFTK6JLN34DLN",
        );
        let client = ReflectorClient::new(&e, &oracle);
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

## Per-feed asset encoding (public Pulse)

Asset key style depends on **which oracle** you call, not just mainnet vs testnet. See [deployments.md](deployments.md) for all contract IDs.

Use the SAC **contract ID** (`C…`) on DEX feeds, never the classic issuer `G…` address. Match what `assets()` returns.

### DEX feed — `Asset::Stellar(C…)` (SAC address)

```rust
// Mainnet: Stellar Pubnet DEX — XLM
let oracle = Address::from_str(&e, "CALI2BYU2JE6WVRUFYTS6MSBNEHGJ35P4AVCZYF3B6QOE3QKOB2PLE6M");
let client = ReflectorClient::new(&e, &oracle);
let xlm = ReflectorAsset::Stellar(Address::from_str(
    &e,
    "CAS3J7GYLGXMF6TDJBBYYSE3HQ6BBSMLNUQ34T6TZMYMW2EVH34XOWMA",
));
let recent = client.lastprice(&xlm);

// Testnet: Stellar Testnet DEX — XLM on testnet (different oracle, different C-address)
let oracle = Address::from_str(&e, "CA2NWEPNC6BD5KELGJDVWWTXUE7ASDKTNQNL6DN3TGBVWFEWSVVGMUAF");
let xlm = ReflectorAsset::Stellar(Address::from_str(
    &e,
    "CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC",
));

// Testnet: Pubnet DEX feed (on testnet) — AQUA on pubnet
let oracle = Address::from_str(&e, "CAVLP5DH2GJPZMVO7IJY4CVOD5MWEFTJFVPD2YY2FQXOQHRGHK4D6HLP");
let aqua = ReflectorAsset::Stellar(Address::from_str(
    &e,
    "CAUIKL3IYGMERDRUN6YSCLWVAKIFG5Q4YJHUKM4S4NJZQIA3BAS6OJPK",
));
```

### CEX/DEX feed — `Asset::Other(Symbol)`

```rust
// Mainnet external CEX & DEX
let oracle = Address::from_str(&e, "CAFJZQWSED6YAWZU3GWRTOCNPPCGBN32L7QV43XX5LZLFTK6JLN34DLN");
let client = ReflectorClient::new(&e, &oracle);
let btc = ReflectorAsset::Other(Symbol::new(&e, "BTC"));
let recent = client.lastprice(&btc);

// Testnet external CEX & DEX
let oracle = Address::from_str(&e, "CCYOZJCOPG34LLQQ7N24YXBM7LL62R7ONMZ3G6WZAAYPB5OYKOMJRN63");
let btc = ReflectorAsset::Other(Symbol::new(&e, "BTC"));
```

### FX feed — `Asset::Other(Symbol)`

```rust
// Mainnet foreign exchange rates
let oracle = Address::from_str(&e, "CBKGPWGKSKZF52CFHMTRR23TBWTPMRDIYZ4O2P5VS65BMHYH4DXMCJZC");
let client = ReflectorClient::new(&e, &oracle);
let gbp = ReflectorAsset::Other(Symbol::new(&e, "GBP"));
let recent = client.lastprice(&gbp);

// Testnet foreign exchange rates
let oracle = Address::from_str(&e, "CCSSOHTBL3LEWUCBBEB5NJFC2OKFRC74OWEIJIZLRJBGAAU4VMU5NV4W");
let gbp = ReflectorAsset::Other(Symbol::new(&e, "GBP"));
```

CEX/DEX and FX use the same `Asset::Other(Symbol)` encoding on mainnet and testnet; only the oracle contract ID changes.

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
