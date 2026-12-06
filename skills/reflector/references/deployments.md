# Public oracle deployments

**Always verify live** before shipping. Contract IDs can change. Confirm on:

- https://reflector.network/pulse
- https://reflector.network/docs/interface
- https://developers.stellar.org/docs/data/oracles/oracle-providers

## Pulse oracles (SEP-40, free reads)

The public Pulse price queries use the same asset and price types. Rust examples use either `ReflectorClient` or `ReflectorPulseClient` as the generated client name. For sponsorship writes, check the [deployed interface](rust-consumer.md#setup).

### Mainnet (3 feeds)

| Feed | Contract ID | Example asset | Asset key |
|------|-------------|---------------|-----------|
| Stellar Pubnet DEX | `CALI2BYU2JE6WVRUFYTS6MSBNEHGJ35P4AVCZYF3B6QOE3QKOB2PLE6M` | XLM on pubnet | `Asset::Stellar("CAS3J7GYLGXMF6TDJBBYYSE3HQ6BBSMLNUQ34T6TZMYMW2EVH34XOWMA")` |
| External CEXs & DEXs | `CAFJZQWSED6YAWZU3GWRTOCNPPCGBN32L7QV43XX5LZLFTK6JLN34DLN` | BTC | `Asset::Other(Symbol::new(&e, "BTC"))` |
| Fiat exchange rates | `CBKGPWGKSKZF52CFHMTRR23TBWTPMRDIYZ4O2P5VS65BMHYH4DXMCJZC` | GBP | `Asset::Other(Symbol::new(&e, "GBP"))` |

Base assets: Pubnet DEX quotes in **USDC**; CEX/DEX and FX quote in **USD**. Call `base()` and `decimals()` on the oracle you use.

### Testnet (4 feeds)

Testnet has **one extra feed** not present on mainnet: prices for assets on **Stellar Testnet's own DEX**. The other three mirror mainnet data sources but use different contract IDs and asset keys.

| Feed | Contract ID | Example asset | Asset key |
|------|-------------|---------------|-----------|
| **Stellar Testnet DEX** | `CA2NWEPNC6BD5KELGJDVWWTXUE7ASDKTNQNL6DN3TGBVWFEWSVVGMUAF` | XLM on testnet | `Asset::Stellar("CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC")` |
| Stellar Pubnet DEX (on testnet) | `CAVLP5DH2GJPZMVO7IJY4CVOD5MWEFTJFVPD2YY2FQXOQHRGHK4D6HLP` | AQUA on pubnet | `Asset::Stellar("CAUIKL3IYGMERDRUN6YSCLWVAKIFG5Q4YJHUKM4S4NJZQIA3BAS6OJPK")` |
| External CEXs & DEXs | `CCYOZJCOPG34LLQQ7N24YXBM7LL62R7ONMZ3G6WZAAYPB5OYKOMJRN63` | BTC | `Asset::Other(Symbol::new(&e, "BTC"))` |
| Fiat exchange rates | `CCSSOHTBL3LEWUCBBEB5NJFC2OKFRC74OWEIJIZLRJBGAAU4VMU5NV4W` | GBP | `Asset::Other(Symbol::new(&e, "GBP"))` |

**Critical:** "Stellar Testnet DEX" and "Stellar Pubnet DEX" are different oracles with different SAC addresses for the same logical asset (e.g. XLM). Pick the feed that matches where your asset lives.

## Feed selection matrix

| You need prices for… | Network | Oracle feed | Asset encoding |
|----------------------|---------|-------------|----------------|
| Pubnet SAC tokens (XLM, AQUA, USDC, …) | Mainnet | Pubnet DEX | `Asset::Stellar(pubnet_sac_c_address)` |
| Pubnet SAC tokens while testing on testnet | Testnet | Pubnet DEX (on testnet) | `Asset::Stellar(pubnet_sac_c_address)` — **not** testnet SAC |
| Testnet-native SAC tokens | Testnet | Stellar Testnet DEX | `Asset::Stellar(testnet_sac_c_address)` |
| BTC, ETH, CEX symbols | Either | CEX/DEX | `Asset::Other(ticker_symbol)` |
| FX (GBP, EUR, CHF, …) | Either | Fiat FX | `Asset::Other(currency_symbol)` |

Always call `assets()` on the chosen oracle and match the exact `Asset` variant and value. Never assume a human ticker works on a DEX feed.

## XRF token (mainnet)

Utility/fee token for Beam, Flare, Pulse TTL extension, DAO:

`CBLLEW7HD2RWATVSMLAGWM4G3WCHSHDJ25ALP4DI6LULV5TU35N2CIZA`

## Beam

Beam instances are deployed per use-case. There is no single public Beam address — pick the contract for your subscription or deploy your own. `BeamClient` **requires** `contractId`.

Example from JS client docs (testnet):

`CAJ6ZBULX6AZA43GAO7EZ53ETTDGHS4LDHOZA6IQUQJ4XB4EYBJYGUUC`

## Flare and DAO

`FlareClient` and `DaoClient` default to their single mainnet deployment — `contractId` is optional. Confirm addresses in `@reflector/contract-client` source if needed.

## Network passphrases

| Network | Passphrase |
|---------|------------|
| Mainnet | `Public Global Stellar Network ; September 2015` |
| Testnet | `Test SDF Network ; September 2015` |

Use `@stellar/stellar-sdk` `Networks.PUBLIC` / `Networks.TESTNET` in JS.

## Switching testnet → mainnet

Update **all three** — the interface is identical but values differ:

1. `contractId` — each feed has a different mainnet address (see tables above)
2. `networkPassphrase` / RPC URL — `Networks.TESTNET` → `Networks.PUBLIC`
3. Asset keys — DEX feeds use network-specific SAC `C…` addresses; CEX/FX tickers are usually the same `Symbol` but confirm via `assets()`

Consumer contract logic (`lastprice`, `decimals`, staleness checks) stays the same. Only constants change.

## Common mistakes

| Mistake | Result |
|---------|--------|
| Use Pubnet DEX oracle with testnet SAC address | `lastprice` returns `None` (`AssetMissing`) |
| Use `Asset::Other("XLM")` on a DEX feed | Missing price — DEX feeds key by `C…` address |
| Use CEX/DEX oracle for on-chain Stellar asset | Wrong feed or missing asset |
| Hardcode mainnet contract ID while deploying to testnet | Simulation fails or reads wrong network |
