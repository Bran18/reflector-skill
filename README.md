# Reflector Agent Skill

Agent Skill for integrating with [Reflector Network](https://reflector.network) — the decentralized price oracle for Stellar.

Teaches coding agents how to consume Pulse and Beam oracles, use `@reflector/contract-client`, handle SEP-40 price feeds safely, and apply official DeFi integration patterns.

## Install

```bash
npx skills add <github-owner>/reflector-skill
```

Browse skills at [skills.sh](https://skills.sh/).

## What it covers

| Topic | File |
|-------|------|
| Architecture, Pulse vs Beam, price encoding | `skills/reflector/references/architecture.md` |
| Public oracle contract addresses | `skills/reflector/references/deployments.md` |
| Rust consumer contracts | `skills/reflector/references/rust-consumer.md` |
| JavaScript / TypeScript client | `skills/reflector/references/js-client.md` |
| Flare subscriptions and DAO governance | `skills/reflector/references/flare-dao.md` |
| DeFi example patterns | `skills/reflector/references/examples.md` |
| Node operators (pointers) | `skills/reflector/references/operators.md` |

## When to use

Load this skill when building or reviewing Stellar contracts or dapps that need price feeds from Reflector — `lastprice`, `lastPrice`, SEP-40, `@reflector/contract-client`, `PulseClient`, `BeamClient`, Flare webhooks, or XRF fees.

## Reference app

Read-only Pulse demo: [reflector-market-board](https://github.com/Bran18/reflector-market-board)

## Official resources

- Docs: https://reflector.network/docs
- Contract: https://github.com/reflector-network/reflector-contract
- JS client: https://github.com/reflector-network/contract-client-js
- SEP-40: https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0040.md
- Stellar oracle providers: https://developers.stellar.org/docs/data/oracles/oracle-providers

## License

MIT
