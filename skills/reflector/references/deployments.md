# Public oracle deployments

**Always verify live** before shipping. Contract IDs can change. Confirm on:

- https://reflector.network/pulse
- https://developers.stellar.org/docs/data/oracles/oracle-providers

## Pulse oracles (SEP-40, free reads)

### Mainnet

| Data source | Contract ID |
|-------------|-------------|
| Stellar Mainnet DEX | `CALI2BYU2JE6WVRUFYTS6MSBNEHGJ35P4AVCZYF3B6QOE3QKOB2PLE6M` |
| External CEXs & DEXs | `CAFJZQWSED6YAWZU3GWRTOCNPPCGBN32L7QV43XX5LZLFTK6JLN34DLN` |
| Fiat exchange rates | `CBKGPWGKSKZF52CFHMTRR23TBWTPMRDIYZ4O2P5VS65BMHYH4DXMCJZC` |

### Testnet

| Data source | Contract ID |
|-------------|-------------|
| Stellar Mainnet DEX | `CAVLP5DH2GJPZMVO7IJY4CVOD5MWEFTJFVPD2YY2FQXOQHRGHK4D6HLP` |
| External CEXs & DEXs | `CCYOZJCOPG34LLQQ7N24YXBM7LL62R7ONMZ3G6WZAAYPB5OYKOMJRN63` |
| Fiat exchange rates | `CCSSOHTBL3LEWUCBBEB5NJFC2OKFRC74OWEIJIZLRJBGAAU4VMU5NV4W` |

## Choosing an oracle

| Asset type | Oracle |
|------------|--------|
| Stellar-native (XLM, USDC, AQUA, SAC tokens on Pubnet) | DEX Pulse |
| BTC, ETH, major CEX symbols | CEX/DEX Pulse |
| FX pairs (EUR, CHF, etc.) | Fiat FX Pulse |

Call `assets()` on the chosen contract before hardcoding asset keys. Pubnet DEX feeds use `Asset::Stellar(C…)` addresses; CEX feeds often use `Asset::Other(Symbol)`.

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

Update only:

1. `contractId` (matching data source)
2. `networkPassphrase` / RPC URL
3. Asset keys (re-check `assets()` — addresses differ)

Consumer contract logic stays the same.
