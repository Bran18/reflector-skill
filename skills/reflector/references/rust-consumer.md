# Rust consumer contracts

## Setup

Select the feed in [deployments.md](deployments.md). Inspect the interface for its contract ID and network before generating bindings or copying a trait.

```sh
stellar contract info interface --network "$NETWORK" --contract-id "$ORACLE_ID" --output rust
```

Use the matching `Asset` enum and `PriceData` struct from that spec. The client name is local to the consumer. The snippets below use `ReflectorClient` for Pulse.

### Pulse consumer trait

The website's example omits the amount and return value for `extend_asset_ttl`. The mainnet external CEX/DEX Pulse contract takes `(sponsor, asset, amount)` and returns the new expiration in Unix seconds. A read-only consumer can omit sponsorship methods from its trait. [Website example](https://reflector.network/docs/interface) · [Pulse implementation](https://github.com/reflector-network/reflector-contract/blob/master/pulse-contract/src/lib.rs#L120)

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
    fn estimate_retention_cost(period: u64) -> (Address, i128);
    fn extend_asset_ttl(sponsor: Address, asset: Asset, amount: i128) -> u64;
    fn expires(asset: Asset) -> Option<u64>;
}
```

The estimate returns the fee token address and the amount needed for the requested extension in seconds. Use the target contract’s error definitions when decoding failures.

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

        // Validate staleness before using in critical logic
        let max_age = client.resolution() as u64 * 2;
        let now = e.ledger().timestamp();
        if quote.price <= 0 || now.checked_sub(quote.timestamp)? > max_age {
            return None;
        }

        Some(quote.price) // scaled by 10^client.decimals()
    }
}
```

## Pulse price history

Use `price(asset, timestamp)` for a given time or `prices(asset, records)` for a recent window (request up to 20). Validate the returned timestamps, spacing and window coverage before averaging. The [peg example](examples.md#algorithmic-stablecoin-peg-maintenance) checks five consecutive observations.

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

## Beam prepaid access

A sponsor calls `track(sponsor, consumer, assets, amount)` to burn XRF and buy access time. Beam splits the payment across the selected assets and returns one expiration timestamp per asset, in seconds. Renew by calling `track` again. For a sponsoring contract, authorize the fee-token burn during this purchase. [Beam sponsorship and authorization example](https://github.com/reflector-network/reflector-contract#reflectorbeam-contract)

```rust
// Inside the consumer contract. The sponsor has already tracked this address.
let consumer = e.current_contract_address();
let quote = beam_client.lastprice(&consumer, &asset)?;
```

The three price queries authenticate the caller and check access to the requested asset. Reading the oracle's base asset requires caller authorization but is exempt from tracking. Use `tracked_until(consumer, assets)` to inspect access, and `fee_config()` to discover the fee token and daily rate. Feed metadata such as `decimals()` takes no caller. [Beam interface](https://github.com/reflector-network/reflector-contract/blob/master/beam-contract/src/lib.rs) · [Access rules](https://github.com/reflector-network/reflector-contract/blob/master/beam-contract/src/access.rs)

## Valuation

A raw token balance has its own decimal scale. Multiplying by the oracle price and dividing by the token's scale gives value in the oracle's base currency at the oracle's precision. For example, two whole tokens priced at 1.50 USD each give 3.00 USD at that precision. Use checked powers, multiplication, and division. See [DeFi integration patterns](examples.md) for comparisons and rounding.

## Testing

- Mock the oracle client in unit tests with `soroban-sdk` testutils
- Integration: deploy against testnet Pulse IDs from [deployments.md](deployments.md)
- Simulate staleness by passing old timestamps in mocks

## Do not

- `.unwrap()` on `lastprice` in production paths
- Hardcode `decimals` without verifying once per oracle instance
- Use issuer G-addresses where the oracle expects SAC C-addresses
- Mix mainnet contract IDs on testnet
