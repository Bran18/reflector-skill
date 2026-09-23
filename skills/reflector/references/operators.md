# Node operators (pointers)

This skill targets **builders** consuming Reflector feeds. Running a cluster node is out of scope — use these pointers when the user explicitly asks about operations.

## When to escalate here

- Deploying or joining a Reflector node cluster
- Configuring price data sources for nodes
- Admin dashboard for cluster management
- Database connector for Stellar Core trade data

## Repositories

| Repo | Purpose |
|------|---------|
| [reflector-node](https://github.com/reflector-network/reflector-node) | Node server: fetch prices, P2P consensus, publish updates |
| [reflector-db-connector](https://github.com/reflector-network/reflector-db-connector) | Stellar Core database connector for on-chain trade data |
| [admin-dashboard](https://github.com/reflector-network/admin-dashboard) | Web UI for node operators |
| [reflector-contract](https://github.com/reflector-network/reflector-contract) | Oracle smart contracts (Pulse, Beam) |

## Node quick facts

- **Docker image:** `reflectornet/reflector-node:latest`
- **Default WebSocket port:** 30347
- **Config file:** `app.config.json` in node home directory
- **Admin UI:** https://node-admin.reflector.network
- **Prerequisites:** Deploy oracle contract; multisig admin with node keys (>50% threshold)

### Minimal config shape

```json
{
  "secret": "S…",
  "port": 30347,
  "dataSources": {
    "pubnet": {
      "name": "pubnet",
      "type": "db",
      "sorobanRpc": ["https://soroban-rpc.example/"]
    }
  }
}
```

- `secret`: unique node key (one per cluster member)
- Joining existing cluster: get shared params from other operators; override only `secret` and data sources

### Docker run (example)

```bash
docker run -d --network host \
  -p 30347:30347 \
  -v "$REFLECTOR_WORKDIR:/reflector-node/app/home" \
  --name=reflector-node \
  reflectornet/reflector-node:latest
```

## Security

- **Never** commit node secret keys or `app.config.json` with secrets to git
- **Never** embed operator credentials in Agent Skills or example repos
- Node keys are co-signers on the oracle multisig — treat as critical infrastructure

## Builder vs operator

| Role | Start here |
|------|------------|
| Dapp / contract developer | [SKILL.md](../SKILL.md) → [js-client.md](js-client.md) or [rust-consumer.md](rust-consumer.md) |
| Node operator | [reflector-node README](https://github.com/reflector-network/reflector-node) + [admin guide](https://github.com/reflector-network/reflector-node/blob/master/docs/admin/guide/index.md) |
| DAO member | [flare-dao.md](flare-dao.md) |
